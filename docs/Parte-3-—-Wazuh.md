## 9. Deploy della VM Wazuh

Wazuh è stato installato tramite appliance OVA in una VM separata.

### 9.1 Accessi iniziali

- Console VM: utente `wazuh-user`.
- Dashboard: utente amministrativo Wazuh.
- Le password iniziali sono state cambiate.

> [!WARNING]
> Non riportare nel wiki le password reali o le credenziali iniziali ancora valide.

### 9.2 Verifica servizi

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

---

## 10. Installazione agente Wazuh su Kasm

L’agente installato sulla VM Kasm è registrato con nome:

```text
kasm-server
```

Il manager configurato è:

```text
<IP_WAZUH_MANAGER>
```

### 10.1 Verifica lato Kasm

```bash
sudo systemctl status wazuh-agent
```

```bash
sudo grep -n "<address>" /var/ossec/etc/ossec.conf
```

### 10.2 Verifica lato manager

```bash
sudo /var/ossec/bin/agent_control -l
```

Risultato atteso:

```text
kasm-server ... Active
```

---

## 11. Raccolta dei log Kasm

File da modificare sulla VM Kasm:

```text
/var/ossec/etc/ossec.conf
```

Aggiungere i seguenti blocchi:

```xml
<localfile>
  <location>/opt/kasm/current/log/nginx/access_json.log</location>
  <log_format>json</log_format>
  <only-future-events>yes</only-future-events>
  <label key="@source">kasm-nginx-access</label>
</localfile>

<localfile>
  <location>/opt/kasm/current/log/api_server_json.log</location>
  <log_format>json</log_format>
  <only-future-events>yes</only-future-events>
  <label key="@source">kasm-api-server</label>
</localfile>

<localfile>
  <location>/opt/kasm/current/log/manager_api_server_json.log</location>
  <log_format>json</log_format>
  <only-future-events>yes</only-future-events>
  <label key="@source">kasm-manager-api</label>
</localfile>

<localfile>
  <location>/opt/kasm/current/log/agent_json.log</location>
  <log_format>json</log_format>
  <only-future-events>yes</only-future-events>
  <label key="@source">kasm-agent</label>
</localfile>
```

### 11.1 Verifica configurazione agente

```bash
sudo /var/ossec/bin/wazuh-logcollector -t
```

Riavvio:

```bash
sudo systemctl restart wazuh-agent
```

Verifica:

```bash
sudo systemctl --no-pager --full status wazuh-agent
```

---

## 12. Aumento limite campi decoder JSON

Durante il troubleshooting sono comparsi errori storici:

```text
Too many fields for JSON decoder
```

Sul manager è stato impostato:

```text
analysisd.decoder_order_size=1024
```

File:

```text
/var/ossec/etc/local_internal_options.conf
```

Contenuto:

```text
analysisd.decoder_order_size=1024
```

Verifica:

```bash
sudo grep -n "decoder_order_size" /var/ossec/etc/local_internal_options.conf
```

Dopo la modifica:

```bash
sudo systemctl restart wazuh-manager
```

---

## 13. Log globale temporaneo per troubleshooting

Per verificare la ricezione dei log è stato temporaneamente abilitato:

```xml
<logall_json>yes</logall_json>
```

Terminato il troubleshooting, la configurazione è stata ripristinata:

```xml
<logall>no</logall>
<logall_json>no</logall_json>
```

Questa configurazione evita la crescita non necessaria degli archivi completi.

---

## 14. Configurazione alert globale

Nel file:

```text
/var/ossec/etc/ossec.conf
```

la sezione alert è configurata come segue:

```xml
<alerts>
  <log_alert_level>3</log_alert_level>
  <email_alert_level>16</email_alert_level>
</alerts>
```

Significato:

- gli alert di livello almeno `3` sono indicizzati;
- le email globali automatiche sono limitate agli alert di livello `16`;
- le regole Kasm selezionate usano `alert_by_email`.

---