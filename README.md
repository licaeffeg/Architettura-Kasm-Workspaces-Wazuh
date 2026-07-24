# Architettura Kasm Workspaces + Wazuh

## 1. Scopo

Questa documentazione descrive l’architettura realizzata per:

- pubblicare un’istanza Kasm Workspaces su Internet;
- raccogliere centralmente i log Kasm tramite Wazuh;
- rilevare accessi, autenticazioni e tentativi di brute force;
- inviare notifiche email tramite Gmail e Postfix;
- usare l’ambiente come honeypot osservativa, senza bloccare automaticamente bot e attaccanti;
- mantenere separati i sistemi di produzione dall’ambiente esposto.

La documentazione è organizzata in moduli indipendenti, in modo da poter essere copiata in una GitHub Wiki o suddivisa successivamente in più pagine.

> [!WARNING]
> Non inserire in questo repository password, password per le app Google, token, chiavi private, IP pubblici reali, domini riservati o credenziali Kasm/Wazuh.

---

## 2. Variabili dell’ambiente


| Variabile | Descrizione | Esempio |
|---|---|---|
| `<IP_PUBBLICO>` | IP pubblico della connessione Internet | `203.0.113.10` |
| `<PORTA_PUBBLICA_KASM>` | Porta TCP esposta dalla Iliadbox | `> 57344` |
| `<IP_HOST_VMWARE>` | IP LAN dell'host Windows 11 che esegue VMware Workstation | `192.168.1.40` |
| `<IP_KASM_VM>` | IP privato della VM Kasm sulla rete NAT VMware | `192.168.220.128` |
| `<PORTA_HOST_VMWARE>` | Porta HTTPS esposta dall'host e inoltrata da VMware | `8443` |
| `<PORTA_KASM_INTERNA>` | Porta HTTPS del reverse proxy Kasm nella VM | `443` |
| `<IP_WAZUH_MANAGER>` | IP privato della VM Wazuh | `192.168.1.60` |
| `<NOME_AGENT_KASM>` | Nome agente Wazuh | `kasm-server` |
| `<EMAIL_MITTENTE>` | Account Gmail usato da Postfix | `nome.cognome@gmail.com` |
| `<EMAIL_DESTINATARIO>` | Casella che riceve gli alert | `soc@example.org` |

---

## 3. Topologia logica

```mermaid
flowchart LR
    Internet[Internet / Bot / Attaccanti]
    Router[Iliadbox<br/>Port forwarding TCP]
    Host[Host Windows 11<br/>VMware Workstation]
    Kasm[Kasm Workspaces VM<br/>Docker + NGINX + API]
    Agent[Wazuh Agent<br/>kasm-server]
    Manager[Wazuh Manager OVA]
    Dashboard[Wazuh Dashboard]
    Postfix[Postfix locale]
    Gmail[smtp.gmail.com:587]
    Mailbox[Casella destinataria]

    Internet -->|HTTPS TCP 8443| Router
    Router -->|NAT 8443 verso IP_HOST_VMWARE:8443| Host
    Host -->|VMware NAT 8443 verso IP_KASM_VM:443| Kasm
    Kasm --> Agent
    Agent -->|Eventi e log JSON| Manager
    Manager --> Dashboard
    Manager --> Postfix
    Postfix -->|STARTTLS + SASL| Gmail
    Gmail --> Mailbox
```

---
