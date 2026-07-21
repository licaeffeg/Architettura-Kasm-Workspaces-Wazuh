## 21. Architettura email

Wazuh non autentica direttamente verso Gmail.

Pipeline:

```text
Wazuh Manager
  ↓ SMTP localhost
Postfix
  ↓ STARTTLS + SASL
smtp.gmail.com:587
  ↓
Casella destinataria
```

---

## 22. Password per l’app Google

Prerequisiti:

- account Google con verifica in due passaggi;
- password per l’app creata per Postfix/Wazuh;
- password per l’app conservata fuori dal wiki.

Non usare la password ordinaria dell’account Google.

---

## 23. Installazione Postfix

Sulla VM Wazuh:

```bash
sudo dnf install -y \
  postfix \
  cyrus-sasl \
  cyrus-sasl-plain \
  ca-certificates
```

Abilitazione:

```bash
sudo systemctl enable --now postfix
```

Verifica:

```bash
sudo systemctl --no-pager --full status postfix
```

Pacchetti:

```bash
rpm -q postfix cyrus-sasl cyrus-sasl-plain ca-certificates
```

---

## 24. Configurazione relay Gmail

Individuazione CA bundle:

```bash
CA_FILE=""

if [ -r /etc/pki/tls/certs/ca-bundle.crt ]; then
  CA_FILE="/etc/pki/tls/certs/ca-bundle.crt"
elif [ -r /etc/ssl/certs/ca-bundle.crt ]; then
  CA_FILE="/etc/ssl/certs/ca-bundle.crt"
else
  echo "ERRORE: bundle CA non trovato"
  exit 1
fi
```

Configurazione:

```bash
sudo postconf -e 'relayhost = [smtp.gmail.com]:587'
sudo postconf -e 'smtp_sasl_auth_enable = yes'
sudo postconf -e 'smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd'
sudo postconf -e 'smtp_sasl_security_options = noanonymous'
sudo postconf -e 'smtp_sasl_tls_security_options = noanonymous'
sudo postconf -e 'smtp_tls_security_level = encrypt'
sudo postconf -e "smtp_tls_CAfile = $CA_FILE"
```

---

## 25. Credenziali SASL

Inserimento interattivo:

```bash
read -rp "Indirizzo Gmail mittente: " GMAIL_USER
read -rsp "Password per l'app Google: " GMAIL_APP_PASS
echo

GMAIL_APP_PASS="${GMAIL_APP_PASS// /}"

printf '[smtp.gmail.com]:587 %s:%s\n' \
  "$GMAIL_USER" "$GMAIL_APP_PASS" |
  sudo tee /etc/postfix/sasl_passwd >/dev/null

unset GMAIL_APP_PASS
```

Generazione database:

```bash
sudo postmap /etc/postfix/sasl_passwd
```

Permessi:

```bash
sudo chown root:root \
  /etc/postfix/sasl_passwd \
  /etc/postfix/sasl_passwd.db

sudo chmod 0600 \
  /etc/postfix/sasl_passwd \
  /etc/postfix/sasl_passwd.db
```

> [!CAUTION]
> Non eseguire `cat /etc/postfix/sasl_passwd` durante sessioni registrate o condivise.

---

## 26. Verifica Postfix

```bash
sudo postconf -n |
grep -E '^(relayhost|smtp_sasl|smtp_tls)'
```

Valori attesi:

```text
relayhost = [smtp.gmail.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
```

Controllo:

```bash
sudo postfix check
sudo systemctl restart postfix
sudo systemctl --no-pager --full status postfix
```

---

## 27. Test invio Postfix

```bash
read -rp "Indirizzo Gmail mittente configurato: " TEST_FROM
read -rp "Indirizzo email destinatario del test: " TEST_TO
```

Invio:

```bash
printf 'From: %s\nTo: %s\nSubject: Test Wazuh Postfix\n\nInvio di prova dalla VM Wazuh tramite relay Gmail.\n' \
  "$TEST_FROM" "$TEST_TO" |
sudo /usr/sbin/sendmail -v -f "$TEST_FROM" "$TEST_TO"
```

Coda:

```bash
sudo postqueue -p
```

Risultato atteso:

```text
Mail queue is empty
```

Log:

```bash
sudo journalctl -u postfix --since "5 minutes ago" --no-pager
```

Oppure:

```bash
sudo tail -n 100 /var/log/maillog
```

Consegna corretta:

```text
status=sent
```

---

## 28. Configurazione email Wazuh

Nel blocco `<global>` di:

```text
/var/ossec/etc/ossec.conf
```

configurare:

```xml
<email_notification>yes</email_notification>
<email_to><EMAIL_DESTINATARIO></email_to>
<smtp_server>localhost</smtp_server>
<email_from><EMAIL_MITTENTE></email_from>
<email_maxperhour>50</email_maxperhour>
<email_idsname>Wazuh-Kasm</email_idsname>
```

Non creare un secondo blocco `<global>`.

### 28.1 Regole con email

Le regole configurate con:

```xml
<options>alert_by_email</options>
```

sono:

```text
100101
100103
100104
```

Verifica:

```bash
sudo grep -n -B4 -A4 '<options>alert_by_email</options>' \
  /var/ossec/etc/rules/kasm_rules.xml
```

---