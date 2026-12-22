<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,100:003B5C&height=180&text=Thiago%20Motta&fontSize=55&fontColor=FFFFFF&fontAlignY=40&desc=BLUE%20TEAM%20%7C%20SECURITY%20OPERATIONS&descSize=18&descAlignY=70&descColor=00D9FF" alt="Thiago Motta - Blue Team and Security Operations"/>

<br>
<br>

![Blue Team](https://img.shields.io/badge/Blue_Team-0078D4?style=for-the-badge&logoColor=white)
![SOC](https://img.shields.io/badge/SOC-0D1117?style=for-the-badge)
![SIEM](https://img.shields.io/badge/SIEM-005A8B?style=for-the-badge)
![Detection](https://img.shields.io/badge/Threat_Detection-0D1117?style=for-the-badge)

</div>

## 👨‍💻 `whoami`

```bash
$ whoami
Thiago Motta

$ location
São Paulo, Brazil

$ focus
Blue Team | SOC | Defensive Cybersecurity

$ objective
Entry-level SOC Analyst
```

I'm transitioning into cybersecurity after two years as a
front-end development intern at Brazil's National Institute
for Space Research (INPE).

My current focus is developing practical skills in security
monitoring, log analysis, threat detection and incident
investigation through hands-on cybersecurity labs.

This GitHub profile is where I document my technical projects,
detection rules, configurations and investigation findings.

---

## 🎓 `education`

**Systems Analysis and Development**

Fatec Cruzeiro — São Paulo, Brazil

- Academic coursework completed.
- Two years of internship experience at INPE.

---

## 🛡️ `featured_projects`

### [SOC Homelab — Wazuh](https://github.com/ThiagoMotta9/soc-homelab-wazuh)

![Status](https://img.shields.io/badge/Status-In_Progress-00A86B?style=flat-square)
![Category](https://img.shields.io/badge/Category-Blue_Team-0078D4?style=flat-square)

A hands-on Security Operations Center lab designed to
develop practical experience in security monitoring,
event correlation and alert investigation.

**Implemented capabilities**

- Centralized security monitoring with Wazuh.
- Windows endpoint monitoring.
- Sysmon telemetry collection.
- Windows Security Event Log analysis.
- Custom detection monitors and alert triggers.
- Detection validation and technical documentation.

**Technology stack**

`Wazuh` `OpenSearch` `Sysmon` `Windows 11`
`Ubuntu Server` `VirtualBox` `PowerShell`

[Explore repository →](https://github.com/ThiagoMotta9/soc-homelab-wazuh)

---

## 🔎 `detection_cases`

| ID | Detection | Status |
|:---|:---|:---|
| SOC-HL-001 | [Multiple Failed Logons](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/README.md) | 🟢 Validated |

<details>
<summary><b>SOC-HL-001 — Detection overview</b></summary>

<br>

| Parameter | Value |
|---|---|
| Data source | Windows Security Logs |
| Event ID | 4625 |
| SIEM | Wazuh |
| Detection engine | OpenSearch Alerting |
| Threshold | 3 or more failures |
| Time window | 30 minutes |
| Grouping | Endpoint, account and source IP |

Validated the detection using two separate test accounts,
confirming that authentication failures were correctly
grouped and identified independently.

[Detection configuration](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/configurations/monitor.json) ·
[Validation results](https://github.com/ThiagoMotta9/soc-homelab-wazuh/blob/main/cases/01-deteccao-multiplas-falhas-autenticacao/README.md#8-validation-and-results)

</details>

---

## 🧰 `toolkit`

### Security Monitoring & SIEM

![Wazuh](https://img.shields.io/badge/Wazuh-005EA8?style=for-the-badge)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=for-the-badge)

### Operating Systems & Virtualization

![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)

### Scripting & Development

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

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
