## 35. Controllo giornaliero

- [ ] VM Kasm attiva.
- [ ] VM Wazuh attiva.
- [ ] Wazuh agent `kasm-server` in stato Active.
- [ ] Log Kasm aggiornati.
- [ ] Alert presenti nella dashboard.
- [ ] Coda Postfix vuota.
- [ ] Nessun errore ripetuto in `ossec.log`.
- [ ] Spazio disco sufficiente.

Comandi:

```bash
df -h
```

```bash
sudo /var/ossec/bin/agent_control -l
```

```bash
sudo postqueue -p
```

```bash
sudo tail -n 100 /var/ossec/logs/ossec.log
```

---

## 36. Controllo dopo modifica regole

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo /var/ossec/bin/wazuh-maild -t
sudo systemctl restart wazuh-manager
sudo systemctl --no-pager --full status wazuh-manager
```

---

## 37. Controllo dopo modifica Postfix

```bash
sudo postfix check
sudo systemctl restart postfix
sudo systemctl --no-pager --full status postfix
sudo postqueue -p
```

---