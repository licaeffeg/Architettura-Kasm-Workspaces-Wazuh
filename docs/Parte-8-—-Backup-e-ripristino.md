## 34. Backup configurazioni Wazuh

Backup `ossec.conf`:

```bash
sudo cp /var/ossec/etc/ossec.conf \
  "/var/ossec/etc/ossec.conf.backup-$(date +%Y%m%d-%H%M%S)"
```

Backup regole:

```bash
sudo mkdir -p /root/wazuh-rule-backups

sudo cp /var/ossec/etc/rules/kasm_rules.xml \
  "/root/wazuh-rule-backups/kasm_rules.xml-$(date +%Y%m%d-%H%M%S)"
```

### 34.1 File da includere nei backup

```text
/var/ossec/etc/ossec.conf
/var/ossec/etc/rules/kasm_rules.xml
/var/ossec/etc/local_internal_options.conf
/etc/postfix/main.cf
/etc/postfix/sasl_passwd
/etc/postfix/sasl_passwd.db
/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml
```

> [!WARNING]
> I file SASL contengono credenziali. Devono essere cifrati nel backup e mai caricati su GitHub.

---