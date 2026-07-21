## 19. Configurazione `run_as`

Nel file:

```text
/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml
```

la modalità è stata riportata a:

```yaml
run_as: true
```

Prima della riattivazione sono state create le opportune associazioni di ruolo lato Server API per consentire agli utenti amministrativi di operare con il ruolo:

```text
administrator
```

### 19.1 Problema risolto

Errore osservato:

```text
agent:create permission denied
```

Soluzione:

- creare la corretta role mapping;
- associare gli utenti amministrativi;
- verificare che entrambi gli account possano utilizzare dashboard e API;
- riattivare `run_as: true`.

---

## 20. Ricerca salvata Threat Hunting

Nome ricerca:

```text
Kasm - Accessi Internet
```

Query:

```text
rule.id:(100100 OR 100101 OR 100102 OR 100103 OR 100104)
```

Filtro agente:

```text
agent.name:kasm-server
```

Questa vista permette di consultare:

- apertura pagina di login;
- tentativi falliti;
- brute force;
- autenticazioni riuscite;
- username identificato.

---