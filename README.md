<div align="center">

<img src="./banner.png" width="100%" alt="Thiago Motta — Blue Team | Security Operations"/>

<br>
<br>

![Blue Team](https://img.shields.io/badge/Blue_Team-0078D4?style=for-the-badge)
![SOC](https://img.shields.io/badge/SOC-0D1117?style=for-the-badge)
![SIEM](https://img.shields.io/badge/SIEM-005A8B?style=for-the-badge)
![SOAR](https://img.shields.io/badge/SOAR-086555?style=for-the-badge)
![Detection](https://img.shields.io/badge/Threat_Detection-0D1117?style=for-the-badge)

<br>

[About Me](#about-me) •
[Certifications](#certifications) •
[Projects](#projects) •
[Case Studies](#cases) •
[Toolkit](#-toolkit) •
[Training](#training) •
[Learning](#-currently_learning)

</div>

---

<a name="about-me"></a>

## 👨‍💻 `whoami`

```yaml
name: Thiago Motta
location: São Paulo, Brazil
focus: Blue Team & Security Operations
career_goal: SOC Analyst | Tier 1
```

I'm transitioning into cybersecurity after two years as a
front-end development intern at Brazil's National Institute
for Space Research (INPE).

I'm looking for my first **Tier 1 SOC analyst** role. In my [SOC homelab](#projects), I investigated Windows and Linux events, tested detection rules and analyzed packet captures across **five case studies**.

[Read my analyst report](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/report.md) · [Browse all five cases](#cases) · [Investigate a file change](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/03-file-integrity-monitoring/README.md) · [Explore a monitoring gap](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/documentation/wazuh-ingestion-incident/README.md)

## 🎓 `education`

**Systems Analysis and Development**  
Fatec Cruzeiro — São Paulo, Brazil

- Academic coursework completed.

---

<a name="certifications"></a>

## 🏆 `certifications`

<div align="center">

<a href="https://learn.microsoft.com/api/credentials/share/pt-br/THIAGODEOLIVEIRAMOTTA-9095/2683A2892F052010?sharingId=E096D240480C8E56">
  <img src="https://learn.microsoft.com/media/learn/certification/badges/microsoft-certified-fundamentals-badge.svg" width="130" alt="Microsoft Certified: Azure Fundamentals"/>
</a>

<br>

**Microsoft Certified: Azure Fundamentals**

`AZ-900`

Issued by Microsoft • April 2026

[Verify Credential ↗](https://learn.microsoft.com/api/credentials/share/pt-br/THIAGODEOLIVEIRAMOTTA-9095/2683A2892F052010?sharingId=E096D240480C8E56)

</div>

---

<a name="projects"></a>

## 🛡️ `featured_projects`

### [SOC Homelab — Wazuh](https://github.com/ThiagoMotta9/soc-homelab-wazuh)

![Status](https://img.shields.io/badge/Case_studies-5_published-00A86B?style=flat-square)
![Category](https://img.shields.io/badge/Category-Blue_Team-0078D4?style=flat-square)

I run Wazuh on Ubuntu Server in VirtualBox and monitor two endpoints, **Windows 11** and **Linux Mint**. I use OpenSearch to investigate events and test alerts against controlled activity.

I connected Wazuh to **Shuffle Cloud and Slack**. A scheduled lab monitor sent a synthetic alert through the workflow. I also replayed historical Windows data to verify how the parser handled IPv6.

**[See the workflow and delivery evidence](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/documentation/shuffle-slack/README.md)** · **[Explore the lab architecture](https://github.com/ThiagoMotta9/soc-homelab-wazuh)** · [Kali Linux test VM on QEMU/KVM](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/documentation/kali-linux/README.md)

<a name="cases"></a>

## 🔎 `case_studies`

| Case | Investigation | Findings |
| --- | --- | --- |
| SOC-HL-005 | [Network traffic analysis](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/05-network-traffic-analysis/README.md) | I analyzed 188 frames across three captures, identified DNS refusals and reconstructed an HTTP exchange from the TCP handshake through connection closure. |
| SOC-HL-004 | [Linux privilege investigation](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/04-linux-privilege-investigation/README.md) | I correlated failed sudo attempts with subsequent root execution by host and account. All eight logic tests passed, and synthetic events triggered one alert. |
| SOC-HL-003 | [File integrity and attribution](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/03-file-integrity-monitoring/README.md) | Wazuh Who-data identified the acting account, executable and process ID for all three operations on a test file. I correlated the PowerShell process with Sysmon. |
| SOC-HL-002 | [Encoded PowerShell](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/02-suspicious-powershell/README.md) | The filter matched the encoded test and excluded the conventional command. I traced a separate alert to an authorized test and documented a command-line indexing gap. |
| SOC-HL-001 | [Multiple failed logons](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/README.md) | I confirmed that the monitor grouped failures by endpoint, account and source IP. Three failures in 30 minutes triggered an alert. |

<details>
<summary><b>Investigations beyond the alert rules</b></summary>

- **[Linux authentication](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/documentation/linux-endpoint/README.md)** — I separated one failed `sudo` authentication from two AppArmor denials by comparing the event sources.
- **[Missing Wazuh events](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/documentation/wazuh-ingestion-incident/README.md)** — Both agents appeared active while recent events were missing. I compared indexed timestamps, found repeated HTTP 503 errors in the manager logs and checked recovery on both endpoints.

</details>

<details>
<summary><b>SOC-HL-001 — Monitor configuration and validation</b></summary>

I reviewed Windows Security event `4625` and tested the OpenSearch monitor with two accounts. In one 30-minute window, one account had two findings and the other had three. Only the second met the threshold.

[Detection configuration](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/configurations/monitor.json) · [Validation results](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/README.md#8-validation-and-results)

</details>

---

## 🧰 `toolkit`

### Security Monitoring & SIEM

![Wazuh](https://img.shields.io/badge/Wazuh-005EA8?style=for-the-badge)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=for-the-badge)

**Endpoint telemetry** · Windows Security logs, Wazuh file integrity monitoring, Linux system journal, PAM and AppArmor

### Alert automation

**Shuffle Cloud · Slack · JSON · Mustache** — I grouped failures by endpoint, account and IP, routed alerts by severity and added investigation steps to each message.

### Network Traffic Analysis

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![TShark](https://img.shields.io/badge/TShark-005A8B?style=for-the-badge)

I captured and filtered ICMP, ARP, DNS and TCP/HTTP traffic on an isolated libvirt network, followed TCP streams and verified PCAPNG files against a SHA-256 manifest.

### Operating Systems & Virtualization

![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![QEMU/KVM](https://img.shields.io/badge/QEMU%2FKVM-005A8B?style=for-the-badge)

### Scripting & Development

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

<a name="training"></a>

## 📖 `training`

<div align="center">

### Cisco Networking Academy

<a href="https://www.credly.com/badges/4f7460e4-bb32-406f-9117-72adcb7a4539/public_url">
  <img src="https://images.credly.com/size/340x340/images/af8c6b4e-fc31-47c4-8dcb-eb7a2065dc5b/I2CS__1_.png" width="115" alt="Introduction to Cybersecurity" title="Introduction to Cybersecurity"/>
</a>
&nbsp;&nbsp;
<a href="https://www.credly.com/badges/9244d493-f0c4-46ea-8b26-bf60b9ddea1b/public_url">
  <img src="https://images.credly.com/size/340x340/images/5bdd6a39-3e03-4444-9510-ecff80c9ce79/image.png" width="115" alt="Networking Basics" title="Networking Basics"/>
</a>
&nbsp;&nbsp;
<a href="https://www.credly.com/badges/3438c53e-51fc-4d9f-85d8-79708323e1fe/public_url">
  <img src="https://images.credly.com/size/340x340/images/88316fe8-5651-4e61-a6be-5be1558f049e/image.png" width="115" alt="Networking Devices and Initial Configuration" title="Networking Devices and Initial Configuration"/>
</a>
&nbsp;&nbsp;
<a href="https://www.credly.com/badges/e9a1ed02-4aa1-49df-b1d7-eb85ec6f8dde/public_url">
  <img src="https://images.credly.com/size/340x340/images/49c099bd-8542-4f48-8c03-f21799dcaf51/image.png" width="115" alt="Network Addressing and Basic Troubleshooting" title="Network Addressing and Basic Troubleshooting"/>
</a>

<br>
<br>

*Click any badge to verify the credential on Credly.*

</div>

---

## 📚 `currently_learning`

```yaml
security_operations:
  - Alert triage
  - Incident investigation
  - Security event correlation

defensive_security:
  - Detection engineering fundamentals
  - Endpoint monitoring
  - Network traffic analysis

professional_goals:
  - CompTIA Security+
  - First SOC Analyst position
```

---

<div align="center">

**MONITOR  •  DETECT  •  INVESTIGATE  •  DOCUMENT**

</div>
