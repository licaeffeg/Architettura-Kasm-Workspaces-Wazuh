## 4. Componenti infrastrutturali

### 4.1 Host

- Sistema operativo host: Windows 11.
- Hypervisor: VMware Workstation.
- VM Kasm: Linux.
- VM Wazuh: appliance OVA separata.
- Le due VM comunicano sulla rete privata VMware/LAN.

### 4.2 Catena NAT HTTPS

Kasm ascolta in HTTPS sulla porta `443` all'interno della VM. La pubblicazione esterna è realizzata con due traduzioni consecutive:

```text
Internet
  ↓
https://<IP_PUBBLICO>:8443
  ↓
Iliadbox: TCP 8443 → <IP_HOST_VMWARE>:8443
  ↓
VMware Workstation NAT: host TCP 8443 → <IP_KASM_VM>:443
  ↓
Kasm NGINX HTTPS sulla porta 443
```

La catena completa è quindi:

```text
<IP_PUBBLICO>:8443
    → <IP_HOST_VMWARE>:8443
    → <IP_KASM_VM>:443
```

Il client esterno utilizza:

```text
https://<IP_PUBBLICO>:8443
```

Kasm continua invece a ricevere il traffico sulla propria porta HTTPS standard:

```text
https://<IP_KASM_VM>:443
```

---

## 4.3 Configurazione NAT su VMware Workstation

La regola va configurata nell'editor della rete virtuale VMware, sulla rete NAT utilizzata dalla VM Kasm, normalmente `VMnet8`.

Percorso indicativo:

```text
VMware Workstation
→ Edit
→ Virtual Network Editor
→ VMnet8
→ NAT Settings
→ Port Forwarding
```

Regola:

| Campo VMware NAT | Valore |
|---|---|
| Protocollo | TCP |
| Porta host | `8443` |
| IP macchina virtuale | `<IP_KASM_VM>` |
| Porta macchina virtuale | `443` |
| Descrizione | `Kasm HTTPS` |

Risultato:

```text
<IP_HOST_VMWARE>:8443 → <IP_KASM_VM>:443
```

### Verifica dall'host Windows

Da PowerShell:

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8443
```

Oppure:

```powershell
curl.exe -kI https://127.0.0.1:8443
```

La VM deve avere un IP stabile sulla rete NAT VMware; in caso contrario la regola potrebbe puntare a un indirizzo non più assegnato.

---

## 4.4 Configurazione port forwarding sulla Iliadbox

La Iliadbox deve inoltrare la porta HTTPS pubblica `8443` verso la porta `8443` dell'host Windows che esegue VMware Workstation.

Regola:

| Campo Iliadbox | Valore |
|---|---|
| Protocollo | TCP |
| IP destinazione | `<IP_HOST_VMWARE>` |
| Porta esterna iniziale | `8443` |
| Porta esterna finale | `8443` |
| Porta interna | `8443` |

Risultato:

```text
<IP_PUBBLICO>:8443 → <IP_HOST_VMWARE>:8443
```

L'host Windows deve avere un indirizzo LAN stabile o una prenotazione DHCP.

> [!IMPORTANT]
> Il router non inoltra direttamente verso l'IP privato della VM Kasm quando la VM usa la rete NAT di VMware. La Iliadbox inoltra prima verso l'host Windows; VMware effettua poi la seconda traduzione verso la VM.

### Verifica da una rete esterna

Usare uno smartphone in rete mobile o un'altra connessione Internet:

```text
https://<IP_PUBBLICO>:8443
```

Non eseguire il test dalla stessa LAN se il router non supporta NAT loopback/hairpin NAT.

> [!NOTE]
> Se la Iliadbox o il profilo IPv4 assegnato impongono un intervallo differente di porte pubbliche, sostituire `8443` sul solo lato Internet con una porta consentita e mantenerne la traduzione verso `<IP_HOST_VMWARE>:8443`.

---

## 5. Configurazione rete VMware

La VM Kasm deve:

- avere un IP privato stabile;
- essere raggiungibile dalla Iliadbox;
- comunicare con la VM Wazuh;
- mantenere l’IP reale del client nei log Kasm;
- non avere accesso diretto a reti aziendali o risorse sensibili.

### 5.1 Parametri da verificare

```text
IP VM Kasm:       <IP_KASM_VM>
Gateway:          <GATEWAY_LAN>
DNS:              <DNS_CONFIGURATO>
IP Wazuh Manager: <IP_WAZUH_MANAGER>
```

Comandi di verifica sulla VM Kasm:

```bash
ip address
ip route
resolvectl status 2>/dev/null || cat /etc/resolv.conf
ping -c 4 <IP_WAZUH_MANAGER>
```

### 5.2 Verifica porte Kasm

```bash
sudo ss -lntp
```

Individuare la porta HTTPS esposta da Kasm o dal proxy Docker.

Verifica locale:

```bash
curl -kI https://127.0.0.1:<PORTA_KASM_INTERNA>
```

Verifica dalla LAN:

```bash
curl -kI https://<IP_KASM_VM>:<PORTA_KASM_INTERNA>
```

Verifica da rete esterna:

```text
https://<IP_PUBBLICO>:<PORTA_PUBBLICA_KASM>
```

---

## 6. Considerazioni firewall

### 6.1 Regola Windows Defender Firewall sull’host VMware

Sull’host Windows 11 è stata configurata una regola firewall in ingresso sulla porta TCP `8443`.

La porta `8443` dell’host Windows viene utilizzata dal servizio NAT di VMware Workstation e inoltrata verso la porta HTTPS `443` della VM Kasm:

```text
Host Windows 11:8443
  ↓ VMware NAT
VM Kasm:443
```

La catena completa per l’accesso remoto è:

```text
Internet:<PORTA_PUBBLICA>
  ↓
Iliadbox: <PORTA_PUBBLICA> → <IP_HOST_VMWARE>:8443
  ↓
Windows Defender Firewall
  ↓
VMware NAT: 8443 → <IP_KASM_VM>:443
  ↓
Kasm HTTPS
```
---

#### Accesso remoto con attraversamento confini

Consente il traffico TCP remoto diretto alla porta locale `8443` e abilita l’attraversamento confini, necessario nella configurazione utilizzata per ricevere il traffico inoltrato dalla Iliadbox.

| Proprietà | Valore |
|---|---|
| Direzione | In ingresso |
| Protocollo | TCP |
| Porta locale | `8443` |
| Indirizzo remoto | Qualsiasi oppure intervallo configurato |
| Azione | Consenti |
| Profilo | `<PROFILO_FIREWALL>` |
| Attraversamento confini | Consenti |
| Stato | Abilitata |

Comando PowerShell equivalente:

```powershell
New-NetFirewallRule `
  -DisplayName "Kasm HTTPS 8443 - Accesso remoto" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 8443 `
  -Action Allow `
  -Profile <PROFILO_FIREWALL> `
  -EdgeTraversalPolicy Allow
```

Questa è la regola rilevante per la pubblicazione Internet di Kasm:

```text
Client Internet
  ↓
<IP_PUBBLICO>:<PORTA_PUBBLICA>
  ↓
Iliadbox
  ↓
<IP_HOST_VMWARE>:8443
  ↓
Windows Defender Firewall
  ↓
VMware NAT
  ↓
<IP_KASM_VM>:443
```

Senza una regola firewall che consenta il traffico remoto in ingresso sulla porta `8443`, Windows Defender Firewall bloccherebbe le connessioni inoltrate dalla Iliadbox prima che possano raggiungere il NAT di VMware.

> [!IMPORTANT]
> La porta pubblica configurata sulla Iliadbox può essere diversa da `8443`.
>
> Esempio:
>
> ```text
> Internet:xx443
>   → Iliadbox
>   → Host Windows:8443
>   → VMware NAT
>   → VM Kasm:443
> ```

---

#### Verifica delle regole

Elenco delle regole relative a Kasm:

```powershell
Get-NetFirewallRule |
Where-Object {
  $_.DisplayName -like "*Kasm*" -or
  $_.DisplayName -like "*8443*"
} |
Format-Table DisplayName, Enabled, Direction, Action, Profile
```

Verifica della porta configurata:

```powershell
Get-NetFirewallRule `
  -DisplayName "Kasm HTTPS 8443 - Accesso remoto" |
Get-NetFirewallPortFilter
```

Verifica degli indirizzi remoti:

```powershell
Get-NetFirewallRule `
  -DisplayName "Kasm HTTPS 8443 - Accesso remoto" |
Get-NetFirewallAddressFilter
```

Verifica dell’attraversamento confini:

```powershell
Get-NetFirewallRule `
  -DisplayName "Kasm HTTPS 8443 - Accesso remoto" |
Select-Object DisplayName, Enabled, Profile, EdgeTraversalPolicy
```

Risultato atteso:

```text
EdgeTraversalPolicy : Allow
```

Test locale sull’host Windows:

```powershell
Test-NetConnection `
  -ComputerName 127.0.0.1 `
  -Port 8443
```

Test dalla rete LAN:

```powershell
Test-NetConnection `
  -ComputerName <IP_HOST_VMWARE> `
  -Port 8443
```

Test da Internet:

```text
https://<IP_PUBBLICO>:<PORTA_PUBBLICA>
```

Il test Internet deve essere eseguito da una rete esterna, ad esempio tramite uno smartphone connesso alla rete mobile.

---

### 6.2 Principi di esposizione e isolamento della honeypot

L’obiettivo dell’ambiente è osservare l’attività di bot e attaccanti senza interromperla automaticamente.

Non sono stati implementati:

- Fail2ban;
- Wazuh Active Response;
- blocchi automatici degli indirizzi IP;
- rate limiting orientato all’esclusione;
- geoblocking;
- regole automatiche di contenimento.

Le regole Windows Defender Firewall descritte nella sezione precedente non hanno lo scopo di bloccare gli attaccanti in base al loro comportamento. Servono a consentire esclusivamente il percorso di rete necessario alla pubblicazione di Kasm:

```text
Iliadbox
  → Host Windows:8443
  → VMware NAT
  → VM Kasm:443
```

Rimane comunque necessario isolare la honeypot dai sistemi reali.

Requisiti architetturali minimi:

- nessuna credenziale reale nella VM Kasm;
- nessuna condivisione Windows o storage aziendale montato;
- nessuna route verso reti produttive;
- nessun account amministrativo riutilizzato;
- nessun token reale nelle workspace;
- nessuna relazione di trust con sistemi aziendali;
- snapshot periodici delle VM;
- log centralizzati e conservati fuori dalla VM Kasm;
- rete VMware dedicata o adeguatamente segmentata;
- accesso amministrativo distinto dal traffico osservato;
- possibilità di ripristinare rapidamente l’ambiente a uno stato noto.

---