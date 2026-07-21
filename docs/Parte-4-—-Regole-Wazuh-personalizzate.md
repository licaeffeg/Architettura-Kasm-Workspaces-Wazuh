## 15. File regole

File:

```text
/var/ossec/etc/rules/kasm_rules.xml
```

Configurazione completa:

```xml
<group name="kasm,authentication,">

  <!-- Singolo tentativo di autenticazione con utente non valido -->
  <rule id="100100" level="7">
    <decoded_as>json</decoded_as>

    <field name="@source" type="pcre2">^kasm-api-server$</field>
    <field name="path_info" type="pcre2">^/authenticate$</field>
    <field name="levelname" type="pcre2">^WARNING$</field>
    <field name="message" type="pcre2">^Authentication attempt invalid user:</field>

    <description>Kasm: login fallito con utente non valido dall'IP $(request_ip)</description>

    <group>authentication_failed,invalid_login,</group>
  </rule>

  <!-- Cinque login falliti dallo stesso IP entro cinque minuti -->
  <rule id="100101" level="12" frequency="5" timeframe="300">
    <if_matched_sid>100100</if_matched_sid>
    <same_field>request_ip</same_field>

    <options>alert_by_email</options>

    <description>Kasm: possibile brute force, 5 login falliti dallo stesso IP $(request_ip)</description>

    <mitre>
      <id>T1110</id>
    </mitre>

    <group>authentication_failures,brute_force,</group>
  </rule>

  <!-- Autenticazione Kasm completata con successo -->
  <rule id="100102" level="6">
    <decoded_as>json</decoded_as>

    <field name="@source" type="pcre2">^kasm-nginx-access$</field>
    <field name="request_method" type="pcre2">^POST$</field>
    <field name="uri" type="pcre2">^/api/authenticate$</field>
    <field name="http_status" type="pcre2">^200$</field>

    <description>Kasm: autenticazione riuscita dall'IP $(realip_remote_addr)</description>

    <group>authentication_success,valid_login,</group>
  </rule>

  <!-- Identificazione dello username dopo autenticazione riuscita -->
  <rule id="100103" level="6">
    <decoded_as>json</decoded_as>

    <field name="@source" type="pcre2">^kasm-api-server$</field>
    <field name="path_info" type="pcre2">^/get_user_auth_settings$</field>
    <field name="levelname" type="pcre2">^DEBUG$</field>
    <field name="message" type="pcre2">^Successfully authenticated request \(get_user_auth_settings\) for user</field>

    <options>alert_by_email</options>

    <description>Kasm: utente autenticato dall'IP $(request_ip) - $(message)</description>

    <group>authentication_success,valid_login,user_identified,</group>
  </rule>

  <!-- Apertura della pagina pubblica di accesso Kasm -->
  <rule id="100104" level="4">
    <decoded_as>json</decoded_as>

    <field name="@source" type="pcre2">^kasm-nginx-access$</field>
    <field name="request_method" type="pcre2">^GET$</field>
    <field name="uri" type="pcre2">^/index\.html$</field>
    <field name="http_status" type="pcre2">^(200|304)$</field>

    <options>alert_by_email</options>

    <description>Kasm: pagina di accesso aperta dall'IP $(realip_remote_addr)</description>

    <group>web_access,login_page_access,kasm_public_access,</group>
  </rule>

</group>
```

---

## 16. Significato delle regole

| Rule ID | Evento | Livello | Email |
|---|---|---:|---|
| `100100` | login fallito con utente non valido | 7 | No |
| `100101` | 5 login falliti dallo stesso IP in 300 secondi | 12 | Sì |
| `100102` | POST di autenticazione con risposta 200 | 6 | No |
| `100103` | username identificato dopo login riuscito | 6 | Sì |
| `100104` | apertura pagina pubblica `/index.html` | 4 | Sì |

### 16.1 Limite della regola `100104`

La regola `100104` non è una prova di attacco. Indica soltanto che un client ha richiesto la pagina pubblica di login.

Un attaccante può evitare questo evento:

- chiamando direttamente `/api/authenticate`;
- riutilizzando una pagina già caricata;
- inviando più POST dopo un solo GET;
- contattando endpoint diversi.

Per questo motivo la telemetria principale deve essere basata anche sui log API.

---

## 17. Validazione regole

Verifica sintassi:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

Verifica email:

```bash
sudo /var/ossec/bin/wazuh-maild -t
```

Riavvio manager:

```bash
sudo systemctl restart wazuh-manager
```

Verifica:

```bash
sudo systemctl --no-pager --full status wazuh-manager
```

Verifica processo mail:

```bash
sudo pgrep -a wazuh-maild
```

---

## 18. Test con `wazuh-logtest`

Avvio:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Incollare un evento JSON reale prelevato dai log Kasm.

Il test deve mostrare:

- decoder JSON;
- campi estratti;
- rule ID corrispondente;
- descrizione dell’alert.

---