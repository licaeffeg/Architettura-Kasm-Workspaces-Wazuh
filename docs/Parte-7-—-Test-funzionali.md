## 29. Matrice di test

| Test | Azione | Regola attesa | Email |
|---|---|---|---|
| Apertura pagina | GET `/index.html` | `100104` | Sì |
| Login errato singolo | utente inesistente | `100100` | No |
| Brute force | 5 errori stesso IP in 300 s | `100101` | Sì |
| Login valido | POST `/api/authenticate` 200 | `100102` | No |
| Username identificato | `get_user_auth_settings` | `100103` | Sì |

---

## 30. Verifica alert nei file Wazuh

Ultimo evento `100104`:

```bash
sudo grep '"id":"100104"' /var/ossec/logs/alerts/alerts.json | tail -n 1
```

Ultimo evento `100103`:

```bash
sudo grep '"id":"100103"' /var/ossec/logs/alerts/alerts.json | tail -n 1
```

Ultimo evento `100101`:

```bash
sudo grep '"id":"100101"' /var/ossec/logs/alerts/alerts.json | tail -n 1
```

---