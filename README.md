![COLOR SET UP IN LAYER CONTROL TO MAP TTPs OF APT41](https://github.com/user-attachments/assets/2e90a378-69ad-4676-94d3-788a17e61f9b)# APT Threat Hunting in the Healthcare Sector

**Author:** Ibrahim Fayomi
**Type:** Threat Intelligence and Threat Hunting
**Sector Focus:** Healthcare / Public Health
**Framework:** MITRE ATT&CK Enterprise
**Tools Used:** MITRE ATT&CK Navigator, HIPAA Journal, SOCRadar

---

## Objective

This project conducts a structured threat hunt targeting Advanced Persistent Threat (APT) groups known to actively operate against healthcare organizations. The goal is to identify their Tactics, Techniques, and Procedures (TTPs), map them to the MITRE ATT&CK framework, compare behavior across groups, and produce actionable intelligence for defenders.

The project follows a real-world threat hunting methodology and is designed to demonstrate analyst-level thinking for SOC, threat intelligence, and detection engineering roles.

---

## Scope

**Sector:** Healthcare and Public Health (HPH)
**Threat Actors:** State-sponsored Chinese APT groups with confirmed healthcare targeting
**Framework:** MITRE ATT&CK Enterprise Matrix
**Focus:** Espionage, intellectual property theft, medical data exfiltration

---

## APT Groups Analyzed

| APT Group | Aliases | Primary Objective |
|-----------|---------|-------------------|
| APT41 | BARIUM, Winnti, Double Dragon, WICKED PANDA | IP theft, espionage, financial crime |
| APT10 | Menupass, Stone Panda, Cloud Hopper, Cicada | Cyberespionage, military/intelligence data |
| APT18 | Wekby, Dynamite Panda, Scandium | Patient data theft, pharmaceutical IP |
| APT22 | Barista, Group 46, Suckfly | Biomedical/pharma targeting, web shell deployment |

All four groups are assessed as Chinese state-sponsored and have demonstrated confirmed or suspected activity against U.S. and international healthcare organizations.

---

## Methodology

The project follows a seven-step threat hunting workflow:

```
1. Overview of Threat Hunting
2. Understanding the MITRE ATT&CK Framework
3. Research APTs specific to the healthcare sector
4. Identify and highlight TTPs per APT group
5. Map APTs to TTPs using MITRE ATT&CK Navigator
6. Compare APT groups
7. Document findings professionally
```

### Step 1: Threat Hunting Overview

Threat hunting is a proactive security practice. Instead of waiting for alerts, a threat hunter forms a hypothesis based on threat intelligence and then searches for evidence of attacker behavior in an environment. This project follows the hypothesis-driven hunting model using APT intelligence as the foundation.

### Step 2: MITRE ATT&CK Framework

MITRE ATT&CK is a globally accessible knowledge base of adversary tactics and techniques based on real-world observations. The Enterprise matrix was used in this project. Each TTP is tagged with a unique identifier (e.g., T1059 for Command and Scripting Interpreter). Navigator layers were used to visualize which techniques each APT group uses.

### Step 3: Sector-Specific APT Research

Open-source intelligence was gathered using the HIPAA Journal, SOCRadar, and the Health Sector Cybersecurity Coordination Center (HC3) advisory. These sources confirmed which APT groups actively target healthcare organizations and for what purpose.

### Step 4: TTP Identification

For each APT group, specific techniques were extracted from MITRE ATT&CK group profiles. These include:

- Initial access vectors (spear phishing, web shell deployment, exploiting public-facing applications)
- Execution methods (PowerShell, scripting engines)
- Persistence mechanisms (registry run keys, scheduled tasks)
- Credential access (credential dumping, Kerberoasting)
- Lateral movement (pass-the-hash, WMI)
- Collection and exfiltration behavior

### Step 5: MITRE Navigator Mapping

A new layer was created in MITRE ATT&CK Navigator for each APT group. Each group's techniques were highlighted and color-coded. This produced a visual map of the attack surface associated with each actor and enabled side-by-side comparison.

### Step 6: Comparative Analysis

The final Navigator view overlaid all four APT groups to identify shared techniques and unique behaviors. Overlapping techniques represent the highest-priority detection use cases for healthcare defenders.

### Step 7: Documentation

Findings were documented in a professional threat hunting report with all evidence, screenshots, and MITRE mappings included.

---

## Key Findings

### APT41
- Active since 2007 with an extensive malware arsenal including a customized Cobalt Strike build.
- Exploits known CVEs aggressively, often within hours of public disclosure (ProxyLogon, Log4J).
- Establishes persistent long-term access to exfiltrate medical IP and conduct digital extortion.
- Uses tools including Acunetix, Nmap, JexBoss, and Sqlmap alongside custom implants.

### APT10
- Specializes in supply chain compromise via Managed Service Providers (MSPs).
- Uses spear phishing for initial access and lives off the land after entry, using tools already present in the victim environment.
- Targets military and intelligence data with implications for healthcare research institutions.
- Associated with the Cloud Hopper campaign targeting MSPs globally.

### APT18
- Responsible for the 2014 breach of a U.S. healthcare provider, stealing data on 4.5 million patients.
- Exploited the OpenSSL Heartbleed vulnerability (CVE-2014-0160) to gain initial network access.
- Develops its own zero-day exploits and adapts those of others.
- Uses Gh0st RAT, PoisonIvy, pisloader, and HTTPBrowser for post-exploitation.

### APT22
- Targets public-facing web servers to identify vulnerabilities and deploy web shells.
- Focuses specifically on biomedical and pharmaceutical organizations.
- Uses a complex malware suite: PISCES, SOGU, FLATNOTE, ANGRYBELL, BASELESS, SEAWOLF, LOGJAM.
- Less publicly documented than the other three groups but confirmed active in healthcare.

### Cross-Group Findings
- All four groups share common initial access patterns (exploitation of public-facing applications, spear phishing).
- Credential access and lateral movement are consistent across all actors.
- Healthcare was chosen because of the high value of medical IP, patient records (PII + PHI), and pharmaceutical research data.
- Detection priority should focus on process execution anomalies, encoded command-line usage, web shell deployment, and abnormal outbound traffic patterns.

---

## Tools and Resources

| Tool / Resource | Purpose |
|----------------|---------|
| MITRE ATT&CK Navigator | TTP mapping and layer visualization |
| HIPAA Journal (hipaajournal.com) | Healthcare sector APT intelligence |
| SOCRadar | Threat intelligence and contextual enrichment |
| HC3 Security Advisories | Healthcare-specific APT threat profiles |

---

## Screenshots

All screenshots are documented in order of the workflow in the full project report.

### Threat Intelligence Research Phase

| Screenshot | Description |
|------------|-------------|
| USING GOOGLE TO RESEARCH APTS FOR HEALTHSECTOR | Initial OSINT search for healthcare-targeting APT groups |
| ![USING HIPPA JOURNAL FROM GOOGLE SEARCH TO RESEARCH APT IN HEALTH SECTORS_0](https://github.com/user-attachments/assets/b1b10554-4526-44fd-a0d3-cebc6e613bbe)
 | HIPAA Journal article confirming HC3 advisory on Chinese APTs |
| ![USING HIPPA JOURNAL FROM GOOGLE SEARCH TO RESEARCH APT IN HEALTH SECTORS_1](https://github.com/user-attachments/assets/4d99235c-1e8a-49b9-838e-e8dca18c13cc)
 | Detailed APT descriptions from HIPAA Journal source |
| ![USING HIPPA JOURNAL FROM GOOGLE SEARCH TO RESEARCH APT IN HEALTH SECTORS_2](https://github.com/user-attachments/assets/f95ecf19-8296-4c3f-8ba0-fda0f4cf63d5)
 | APT10, APT18, APT22 details from the same source |

### MITRE Navigator Layer Creation

| Screenshot | Description |
|------------|-------------|
| ![CREATING NEW LAYER ON MITRE_ATTACK_SITE](https://github.com/user-attachments/assets/f91ed12e-2fad-4512-b686-6c32f429a787)
 | Navigating to ATT&CK Navigator to begin layer creation |
| ![CREATING ENTERPRISE LAYER](https://github.com/user-attachments/assets/751883cf-4998-4af3-82a1-6add9b16a693)
 | Selecting the Enterprise matrix layer type |
| ![LAYER 1 CREATED](https://github.com/user-attachments/assets/87750863-64bc-4d63-9677-2352816556b5)
 | Confirmation that the first layer was successfully created |
| ![CONFIGURING THE LAYER SETTINGS AND INPUTTING THE APT NAME](https://github.com/user-attachments/assets/3454b91a-2ac7-469d-b683-86298b461c6e)
 | Renaming and configuring the layer for APT41 |
| ![NEW LAYER CREATED FOR APT10](https://github.com/user-attachments/assets/bae57c30-6984-4202-aafd-0073e88a4d73)
 | Dedicated layer created for APT10 |
| ![NEW LAYER CREATED FOR APT18](https://github.com/user-attachments/assets/29de70c5-6213-43bc-88bf-002251786f66)
 | Dedicated layer created for APT18 |
| ![NEW LAYER CREATED FOR APT22](https://github.com/user-attachments/assets/f28e2898-6d93-478d-aeba-7bc52253077c)
 | Dedicated layer created for APT22 |

### TTP Mapping Phase

| Screenshot | Description |
|------------|-------------|
| ![EXPANDING THE APTS SCANNIN TECHNIQUES](https://github.com/user-attachments/assets/d45af6cf-623e-428b-8200-241a3091beb6)
 | Expanding APT technique categories in Navigator |
| ![MAPPING APTS TTP APT41](https://github.com/user-attachments/assets/c74b2975-38a4-49f6-8e3e-f4f613990c6b)
 | APT41 TTPs highlighted in the Enterprise matrix |
| ![COLOR SET UP IN LAYER CONTROL TO MAP TTPs OF APT41](https://github.com/user-attachments/assets/c5abe67d-3efc-4288-abc7-e685ffe4d137)
 | Color configuration applied to APT41 layer |
| ![MAPPING APT TTP APT10](https://github.com/user-attachments/assets/b4b8b10b-72ba-44b4-8689-f6573d62470e)
 | APT10 TTPs highlighted in Navigator |
| ![MENUPASS HAS BEEN ASSOCIATED WITH APT10](https://github.com/user-attachments/assets/01d6b40c-be34-44ce-b679-ca4ad2bf8d20)
 | MITRE confirmation of the APT10/Menupass association |
| ![COLOR SET UP IN LAYER CONTROL TO MAP TTP OF APT10_MENUPASS](https://github.com/user-attachments/assets/37007e05-0131-4ca2-ae2a-baba0afec3f6)
 | Color configuration applied to APT10 layer |
| ![CONFIGURING APT18](https://github.com/user-attachments/assets/c67030d3-e9cc-42a1-ae54-8ef9c8db5b52)
 | APT18 group configuration in Navigator |
| ![COLOR SET FOR APT18](https://github.com/user-attachments/assets/c3727464-ebe6-4e15-b0b6-4b29b6719cbf)
 | Color configuration applied to APT18 layer |
| ![CONFIGURING APT22_SUCKFLY_GROUP46_BARRISTER](https://github.com/user-attachments/assets/41702d83-224d-44b9-9eb1-68406487e870)
 | APT22 group configuration in Navigator |
| ![COLOR SETUP FOR APT22_SUCKFLY](https://github.com/user-attachments/assets/add1bba6-81d4-4e67-a237-ec6be8f30b8a)
 | Color configuration applied to APT22 layer |

### Comparative Analysis

| Screenshot | Description |
|------------|-------------|
| ![COMPARING APT GROUPS](https://github.com/user-attachments/assets/7f8008ff-9a0b-490b-b0d7-c7e478aba9d3)
 | All four APT layers overlaid for technique comparison |

### APT Group Detail Views

| Screenshot | Description |
|------------|-------------|
| ![DETAILS ABOUT APT41](https://github.com/user-attachments/assets/f9ec126f-75cb-4cc3-bf4f-2e5aa1d794fb)
 | APT41 MITRE profile page |
| ![DETAILS ABOUT APT41_1](https://github.com/user-attachments/assets/39f5555d-6733-4168-bc50-ee73d3148b5b)
 | APT41 techniques continued |
| ![DETAILS ABOUT APT41_2](https://github.com/user-attachments/assets/7e3983ec-7df2-4958-b4d0-e0e224b6e541)
 | APT41 software and tools |
| ![DETAILS ABOUT APT41_3](https://github.com/user-attachments/assets/665a3f85-bb02-44da-a631-edcac13253f0)
 | APT41 full technique list |
| ![DETAILS ABOUT APT10_MENUPASS](https://github.com/user-attachments/assets/1b3978a8-8092-48e9-ad05-c6a4274021dd)
 | APT10 MITRE profile page |
| ![DETAILS ABOUT APT10_MENUPASS_1](https://github.com/user-attachments/assets/595e60c9-5806-463d-ac9d-00aef96fc034)
 | APT10 techniques continued |
| ![DETAILS ABOUT APT10_MENUPASS_2](https://github.com/user-attachments/assets/5eaa3783-bd65-4762-8349-c19abd9a17b8)
 | APT10 full technique list |
| ![DETAILS ABOUT APT18](https://github.com/user-attachments/assets/0e08105c-bef3-4608-8e73-f466974fcba4)
 | APT18 MITRE profile page |
| ![DETAILS ABOUT APT18_1](https://github.com/user-attachments/assets/ecf3ab7c-1cce-4ddb-b978-c6a04da70f53)
 | APT18 techniques continued |
| ![DETAILS ABOUT APT18_2](https://github.com/user-attachments/assets/7588a68a-3ba4-475c-9652-64d2f6eb05d5)
 | APT18 full technique list |
| ![DETAILS ABOUT APT22_SUCKFLY_GROUP46](https://github.com/user-attachments/assets/857a493f-95d5-421f-ad3a-596bb13c3a40)
 | APT22 MITRE profile page |

---

## MITRE ATT&CK TTP Summary

### APT41 Key Techniques

| Tactic | Technique | ID |
|--------|-----------|-----|
| Initial Access | Exploit Public-Facing Application | T1190 |
| Execution | Command and Scripting Interpreter: PowerShell | T1059.001 |
| Persistence | Boot or Logon Autostart Execution | T1547 |
| Privilege Escalation | Exploitation for Privilege Escalation | T1068 |
| Defense Evasion | Obfuscated Files or Information | T1027 |
| Credential Access | OS Credential Dumping | T1003 |
| Lateral Movement | Remote Services | T1021 |
| Exfiltration | Exfiltration Over C2 Channel | T1041 |

### APT10 Key Techniques

| Tactic | Technique | ID |
|--------|-----------|-----|
| Initial Access | Phishing: Spear Phishing Attachment | T1566.001 |
| Initial Access | Trusted Relationship (MSP Compromise) | T1199 |
| Execution | Command and Scripting Interpreter | T1059 |
| Defense Evasion | Living off the Land (LOLBins) | T1218 |
| Credential Access | Credential Dumping | T1003 |
| Collection | Data from Local System | T1005 |

### APT18 Key Techniques

| Tactic | Technique | ID |
|--------|-----------|-----|
| Initial Access | Exploit Public-Facing Application (Heartbleed) | T1190 |
| Execution | Remote Access Tools (Gh0st RAT) | T1219 |
| Persistence | Registry Run Keys | T1547.001 |
| Command and Control | Non-Standard Port | T1571 |
| Exfiltration | Automated Exfiltration | T1020 |

### APT22 Key Techniques

| Tactic | Technique | ID |
|--------|-----------|-----|
| Initial Access | Exploit Public-Facing Application | T1190 |
| Persistence | Server Software Component: Web Shell | T1505.003 |
| Command and Control | Web Protocols | T1071.001 |
| Collection | Data from Network Shared Drive | T1039 |
| Exfiltration | Exfiltration Over Web Service | T1567 |

---

## How to Replicate This Project

1. Go to [attack.mitre.org/groups](https://attack.mitre.org/groups/) and search for each APT group (APT41, APT10, APT18, APT22).
2. Open MITRE ATT&CK Navigator at [mitre-attack.github.io/attack-navigator](https://mitre-attack.github.io/attack-navigator/).
3. Create a new Enterprise layer for each APT group.
4. Name and configure each layer using the group name as the label.
5. In the search bar, enter the group name. Navigator will auto-highlight associated techniques.
6. Open Layer Controls and assign a unique color to each group.
7. Export or screenshot each layer.
8. Create a multi-layer view to compare techniques across groups.
9. Document your findings with the context of each group's healthcare targeting behavior.
10. Cross-reference with HC3 advisories at [hhs.gov/about/agencies/asa/ocio/hc3](https://www.hhs.gov/about/agencies/asa/ocio/hc3/index.html) for validation.

---

## Recommendations for Healthcare Defenders

- Patch public-facing applications immediately after CVE disclosure. APT41 is known to exploit within hours.
- Monitor for encoded PowerShell execution (base64 strings, `-enc` flags, unusual parent processes).
- Implement detection rules for web shell deployment on external-facing servers.
- Restrict and monitor MSP access. APT10 uses trusted third-party relationships as an entry point.
- Enable and monitor Windows Event ID 4688 and Sysmon Event ID 1 for anomalous process creation.
- Deploy EDR solutions capable of detecting living-off-the-land techniques and LOLBin abuse.
- Conduct regular threat hunts using MITRE ATT&CK Navigator layers as detection hypothesis sources.

---

## References

- [HIPAA Journal - HC3 Advisory on Chinese APT Groups](https://www.hipaajournal.com/)
- [MITRE ATT&CK - APT41](https://attack.mitre.org/groups/G0096/)
- [MITRE ATT&CK - APT10](https://attack.mitre.org/groups/G0045/)
- [MITRE ATT&CK - APT18](https://attack.mitre.org/groups/G0026/)
- [MITRE ATT&CK - APT22](https://attack.mitre.org/groups/G0022/)
- [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)
- [HC3 Healthcare Cybersecurity Advisories](https://www.hhs.gov/about/agencies/asa/ocio/hc3/index.html)

---

*This project was built as part of a cybersecurity mentorship program and is intended for portfolio and educational purposes.*
