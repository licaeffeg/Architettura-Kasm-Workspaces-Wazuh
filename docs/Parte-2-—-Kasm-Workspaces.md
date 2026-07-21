## 7. Installazione e struttura

L’istanza Kasm Workspaces è eseguita nella VM Linux tramite container Docker.

Componenti principali:

- proxy NGINX;
- API server;
- manager API;
- agent Kasm;
- servizi Docker correlati;
- workspace containerizzate.

## 8. Log Kasm utilizzati

I file raccolti da Wazuh sono:

```text
/opt/kasm/current/log/nginx/access_json.log
/opt/kasm/current/log/api_server_json.log
/opt/kasm/current/log/manager_api_server_json.log
/opt/kasm/current/log/agent_json.log
```

### 8.1 Significato

| File | Contenuto |
|---|---|
| `access_json.log` | richieste HTTP/HTTPS verso Kasm |
| `api_server_json.log` | autenticazioni, richieste API e messaggi applicativi |
| `manager_api_server_json.log` | eventi del manager API |
| `agent_json.log` | eventi dell’agent Kasm e gestione workspace |

### 8.2 Verifica aggiornamento log

```bash
sudo tail -f /opt/kasm/current/log/nginx/access_json.log
```

```bash
sudo tail -f /opt/kasm/current/log/api_server_json.log
```

Generare poi un accesso o un login di prova.

---