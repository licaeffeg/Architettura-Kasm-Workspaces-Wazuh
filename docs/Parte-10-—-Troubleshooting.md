## 38. Nessun alert Kasm

Verificare:

```bash
sudo systemctl status wazuh-agent
```

```bash
sudo tail -f /opt/kasm/current/log/api_server_json.log
```

```bash
sudo tail -n 100 /var/ossec/logs/ossec.log
```

Controllare che:

- i path siano corretti;
- `log_format` sia `json`;
- l’agente sia connesso;
- il file venga aggiornato;
- la regola corrisponda ai campi reali.

---

## 39. Alert presente ma email assente

Controllare:

```bash
sudo pgrep -a wazuh-maild
```

```bash
sudo postqueue -p
```

```bash
sudo journalctl -u postfix --since "10 minutes ago" --no-pager
```

```bash
sudo tail -n 100 /var/log/maillog
```

Possibili cause:

- `alert_by_email` assente;
- `wazuh-maild` non avviato;
- Postfix non attivo;
- credenziale Google revocata;
- password account Google cambiata;
- errore TLS;
- coda Postfix bloccata;
- limite `email_maxperhour` raggiunto.

---

## 40. Gmail rifiuta l’autenticazione

Verificare:

- 2FA attiva;
- password per l’app ancora valida;
- indirizzo Gmail completo;
- stessa chiave `[smtp.gmail.com]:587` in Postfix e `sasl_passwd`;
- nessuno spazio residuo nella password per l’app;
- database rigenerato con `postmap`;
- permessi `0600`.

Dopo una modifica:

```bash
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
```

---

## 41. Coda Postfix

Visualizzazione:

```bash
sudo postqueue -p
```

Forzare un nuovo tentativo:

```bash
sudo postqueue -f
```

Non cancellare la coda prima di aver letto il motivo dell’errore.

---