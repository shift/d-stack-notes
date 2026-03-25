# D-Stack Compliance Requirements

> Comprehensive inventory of compliance frameworks, regulations, and governance
> requirements that apply to the Deutschland Stack -- both those **explicitly
> named on the website** and those **applicable but not yet referenced**.
>
> Last reviewed against website and landscape data: March 2026

---

## 1. Binding Frameworks Named on the Website

These frameworks are stated on
[deutschland-stack.gov.de](https://deutschland-stack.gov.de/) using binding
language ("werden festgelegt", "einzuhalten", "verbindlich", "einzusetzen").

### 1.1 BSI IT-Grundschutz kompakt

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Wording** | *"Anforderungen gemäß BSI IT-Grundschutz kompakt"* |
| **Binding?** | Yes -- mandatory security baseline |
| **Applies to** | Technologies on the stack and their operators |

The website specifies "kompakt" -- the streamlined rapid-deployment variant of
IT-Grundschutz, not necessarily the full Grundschutz-Kompendium. This
distinction matters: Grundschutz kompakt is designed for smaller organisations
and faster adoption, while the full Kompendium (with its ~100 building blocks)
is a more comprehensive but heavier framework.

**Grundschutz-Kompendium building block layers and landscape coverage:**

| Baustein layer | Domain | Landscape coverage |
|---|---|---|
| **OPS** (Operations) | Patch management, vulnerability management, logging, monitoring, cloud usage | **None.** No SIEM, no vulnerability scanners, no patch management, no config management |
| **DER** (Detection & Reaction) | Intrusion detection, incident response, forensics, auditing | **None.** No IDS/IPS, no SOAR, no forensics tools |
| **SYS** (IT Systems) | Servers, clients, mobile devices, virtualisation, IoT devices | **Minimal.** Container orchestration exists but no OS hardening tools, no MDM, no hypervisors, no endpoint protection |
| **NET** (Networks) | Firewalls, VPN, WLAN management, network segmentation | **Partial.** Transport protocols listed (TLS, IPSec, QUIC) but no firewalls, no VPN solutions, no network monitoring |
| **CON** (Concepts) | Data backup, key management, secure deletion | **Partial.** Encryption algorithms listed but no backup tools, no key management (Vault), no DLP |
| **IND** (Industrial IT) | ICS/SCADA, OT security | **None.** Entirely absent |
| **INF** (Infrastructure) | Physical access control, data centre management | **None.** Entirely absent |
| **APP** (Applications) | Web application security, directory services, email security | **Partial.** Databases covered, but no WAF, no LDAP/directory services, no email security gateway |

### 1.2 BSI Technical Guidelines (Technische Richtlinien)

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Wording** | *"Einhaltung der technischen Richtlinien BSI"* |
| **Binding?** | Yes -- "Einhaltung" = compliance/adherence |
| **Applies to** | Technologies on the stack |

No specific TR numbers are cited. The most relevant Technical Guidelines for
this stack include:

| BSI TR | Subject | Landscape relevance |
|---|---|---|
| **TR-02102** | Cryptographic algorithms and key lengths | Directly relevant -- AES, RSA, SHA, ML-KEM are on the landscape. Compliance with TR-02102 governs which key sizes and modes are acceptable. |
| **TR-03116** | Cryptographic protocols (TLS, IPSec, S/MIME) | Directly relevant -- TLS and IPSec are on the landscape. Governs minimum TLS versions and cipher suites. |
| **TR-03107** | Electronic identities and trust services | Relevant to EUDI Wallet (listed as base service) and eIDAS integration. |
| **TR-03125** | Preservica / long-term preservation (TR-ESOR) | Relevant to document standards (ODF, PDF/UA named in Gesamtbild). |
| **TR-03183** | Cyber Resilience Requirements (SBOM) | Directly relevant -- SBOM is named in the Gesamtbild. TR-03183 provides BSI's SBOM guidance aligned with CRA. |
| **TR-03148** | Secure broadband router | Relevant to network layer (DNS, BGP, IPv6 on landscape). |

**Gap:** The landscape has the algorithms but no tooling to verify or enforce
compliance with TR specifications (no crypto configuration auditing, no TLS
scanner, no certificate management).

### 1.3 BSI C5 Catalogue

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Wording** | *"C5 Katalog für Cloud-Dienste"* |
| **Binding?** | Yes -- mandatory for cloud services |
| **Applies to** | Cloud service providers and operators within the stack |

The C5:2020 catalogue defines 17 control domains. Coverage against the
landscape:

| C5 domain | Status |
|---|---|
| **IDM** (Identity & Access Management) | **Gap.** Auth protocols exist (OAuth, OIDC) but no IAM platform (Keycloak, FreeIPA) or PAM |
| **CRY** (Cryptography & Key Management) | **Gap.** Algorithms exist but no Key Management Service (Vault, Barbican) or HSM integration |
| **COM** (Communication Security) | **Partial.** TLS, IPSec, QUIC listed |
| **PHY** (Physical Security) | **Gap.** Entirely absent |
| **OPS** (Operational Security) | **Gap.** No change management, capacity management, or operational monitoring |
| **LOG** (Logging & Monitoring) | **Gap.** No centralised logging, alerting, or monitoring |
| **SIM** (Security Incident Management) | **Gap.** No SIEM or incident response platform |
| **BCM** (Business Continuity Management) | **Gap.** No backup, disaster recovery, or failover |
| **AM** (Asset Management) | **Gap.** No CMDB or asset inventory |
| **HR** (Human Resources) | Out of scope for technology stack |
| **PSA** (Physical Security & Environment) | **Gap.** No data centre or physical security tooling |
| **PRD** (Procurement & Development) | **Partial.** CI/CD tools exist but no SAST/DAST scanners |
| **SP** (Security Policies) | **Gap.** No policy-as-code tools |
| **ORG** (Organisation of Information Security) | Governance matter, not technology |
| **DEV** (Cloud Development Security) | **Gap.** Container orchestration exists but no runtime security (Falco) or image scanning (Trivy) |
| **PI** (Portability & Interoperability) | **Gap.** No data migration or portability tooling |
| **SSO** (Compliance & Audit) | **Gap.** No audit or compliance tooling |

### 1.4 DVC / OpenStack / SCS Cloud Standards

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > Managed Services und Cloud |
| **Wording** | *"Standards aus Deutsche Verwaltungscloud (DVC), OpenStack und Sovereign Cloud Stack (SCS) einzuhalten sind"* |
| **Binding?** | Yes -- "einzuhalten" is the strongest compliance language on the website |
| **Applies to** | Cloud platform operators and providers |

**Gap:** Neither OpenStack nor SCS appear on the landscape. DVC is referenced
but not listed as a technology. The mandatory cloud standards have no
corresponding landscape entries.

### 1.5 EVB-IT Procurement Framework

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > Managed Services und Cloud |
| **Wording** | *"Grundlagen der Beschaffung genutzt (u.a. EVB-IT)"* |
| **Binding?** | Yes -- EVB-IT is legally binding for federal IT procurement by administrative regulation, regardless of the D-Stack |
| **Applies to** | Procurement processes (users of the stack) |

EVB-IT is not on the landscape. The website also states that EVB-IT should be
"dynamisiert" (made more dynamic), implying the current framework is considered
too rigid for cloud/agile procurement.

### 1.6 Cryptographic Standards

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Binding?** | Yes -- "werden festgelegt" (are established), "einzusetzen" (to be used) |
| **Applies to** | All technologies on the stack |

Specific mandates:

| Requirement | Standard | On landscape? |
|---|---|---|
| Symmetric encryption | **AES** | Yes |
| Asymmetric encryption | **RSA**, **ECIES** | Yes |
| Hashing | **SHA** | Yes |
| Post-quantum | **ML-KEM** | Yes |
| Authentication protocols | **OAuth 2.0**, **OIDC**, **JWT** -- "sind einzusetzen" | Yes |
| Multi-factor authentication | **OTP** -- "zu verwenden" according to security need | Yes |
| Crypto-agility | Key and algorithm rotation | **No tooling.** No key management, no rotation automation |
| Messaging security | **MLS** (Messaging Layer Security) | Yes |

**Gap:** Algorithms are listed but no tooling exists for key management,
certificate lifecycle, crypto configuration auditing, or enforcing
crypto-agility. HashiCorp Vault, cert-manager, or similar are absent.

### 1.7 SBOM Requirement

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > DevSecOps und APIs |
| **Binding?** | Yes -- stated as required for software component listing |
| **Applies to** | All software on the stack |

SPDX and CycloneDX are named as SBOM formats. Neither is on the landscape, and
no SBOM generation tooling (Syft, Trivy, CycloneDX CLI) is listed.

### 1.8 DevSecOps Security Mechanisms

| | |
|---|---|
| **Source** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > DevSecOps und APIs |
| **Binding?** | Yes -- "DevSecOps Only" is a declared architecture principle |
| **Applies to** | All development and operations |

The Gesamtbild requires:
- Scanning, testing, and analysis mechanisms
- Monitoring, logging, and observability mechanisms
- OWASP as a guiding framework (Handlungsleitfaden)

**Gap:** CI/CD tools exist (Jenkins, GitLab, GitHub Actions) but no SAST/DAST
scanners (SonarQube, Semgrep, OWASP ZAP), no monitoring/logging/observability
stack (Prometheus, Grafana, OpenTelemetry), and no runtime security tooling
(Falco, KubeArmor).

---

## 2. Referenced but Non-Binding Frameworks

These frameworks appear on the website with advisory language ("ggf.", "u.a.",
"Handlungsleitfaden") rather than binding mandates.

### 2.1 OWASP

| | |
|---|---|
| **Source** | Gesamtbild > DevSecOps und APIs |
| **Wording** | *"OWASP als Handlungsleitfaden"* |
| **Status** | Recommended practice guide, not mandatory standard |

OWASP is not on the landscape. No OWASP tooling is listed (ZAP, Dependency-Check,
ASVS, SAMM).

### 2.2 IEEE 2675

| | |
|---|---|
| **Source** | Gesamtbild > DevSecOps und APIs |
| **Wording** | *"(siehe ggf. auch IEEE 2675)"* |
| **Status** | Advisory -- "ggf." = if applicable |

IEEE 2675 is the standard for DevOps practices. Referenced in the context of
CI/CD, IaC, and PaC principles. Not on the landscape.

### 2.3 ITIL

| | |
|---|---|
| **Source** | Gesamtbild > Managed Services und Cloud |
| **Wording** | *"standardisierten Vertragsgrundlagen und Berichtsmechanismen ausgestattet werden (u.a. ITIL, SLAs, AGBs/GGBs)"* |
| **Status** | Referenced as an example framework -- "u.a." = among others |

ITIL is referenced for managed service contracts alongside SLAs and general
terms of business. Not on the landscape.

### 2.4 IBCS (International Business Communication Standards)

| | |
|---|---|
| **Source** | Gesamtbild > Echtzeitanalytik |
| **Wording** | *"Visualisierungs-, Navigations- und Suchfunktionen (u.a. Dashboard, IBCS)"* |
| **Status** | Referenced as a data visualisation standard |

### 2.5 Responsible AI Compliance

| | |
|---|---|
| **Source** | Gesamtbild > Agentische und Generative KI |
| **Wording** | *"Einhaltung der Compliance gegeben werden muss (im Sinne Responsible AI, u.a. Nachweise zu Quellen, Lizenzen, Verarbeitung)"* |
| **Status** | Binding requirement for AI providers ("muss...gegeben werden") but references no specific standard |

The Gesamtbild requires AI solutions to provide provenance, licensing, and
processing transparency. This aligns with the EU AI Act but the AI Act is
never named. No specific standard (e.g., ISO/IEC 42001 for AI management
systems) is referenced.

---

## 3. Political and Governance Mandates

These are the political decisions that mandate the D-Stack's existence and set
its governance parameters.

### 3.1 Coalition Agreement ("Verantwortung für Deutschland")

| | |
|---|---|
| **Type** | Political mandate |
| **Requirements** | Interoperable, European, sovereign technology stack; integration of AI, cloud services, base components; consideration of European providers |
| **Applies to** | The entire D-Stack initiative |

### 3.2 Föderale Modernisierungsagenda (MPK Resolution No. 205)

| | |
|---|---|
| **Type** | Ministers-President Conference decision |
| **Requirements** | Open, secure, scalable IT infrastructure; open source preferentially; European sovereign providers preferentially; binding and optional components |
| **Key deadline** | Standards and governance to be established by **31 March 2026** |
| **Applies to** | Federal and state IT cooperation |

### 3.3 Digitalministerkonferenz Decisions

Three decisions from the 4th Digital Ministers' Conference:

| Decision | Requirement |
|---|---|
| **TOP 3.1** | Lock-in reduction, European sovereignty, standardised cloud hosting |
| **TOP 3.3** | Platform core must be *verbindlich* (binding) and openly accessible |
| **TOP 3.8** | Open standards and interfaces used *vorrangig* (preferentially); cooperative governance model with industry and Länder |

### 3.4 Bundeskabinett Resolution (Modernisierungsagenda Bund, V.6)

| | |
|---|---|
| **Type** | Federal Cabinet decision |
| **Requirements** | Modular, reusable solutions; Länder and Kommunen involvement; AI-supported automation; industry standards as foundation |

### 3.5 IT-Planungsrat

| | |
|---|---|
| **Source** | [Beteiligung](https://deutschland-stack.gov.de/beteiligung/) page |
| **Role** | Governance body for federal-state IT cooperation |
| **Relevance** | IT-Planungsrat decisions are binding on federal and state IT. Technologies on the D-Stack may be subject to IT-Planungsrat decisions. |

---

## 4. Architecture Principles with Compliance Implications

The Gesamtbild declares architecture principles that function as compliance
requirements for any technology considered for the stack.

| Principle | Compliance implication |
|---|---|
| **API-First** | All technologies must expose APIs. No closed or proprietary-only interfaces. |
| **Zero-Trust** | All elements require flexible trust-building measures. Implies endpoint posture assessment, workload identity, continuous authentication. |
| **DevSecOps Only** | Security must be integrated into development and operations pipelines. No separation of security from dev/ops. |
| **Managed Services Only** | All services must be professionally operated with SLAs, monitoring, and incident response. |
| **Made in EU First** | European products prioritised. Non-EU products permitted only where no EU alternative exists. |
| **Buy before Make** | Market products preferred over custom development. |
| **Prefer Open Source** | Open source solutions used preferentially (from MPK resolution). |
| **Crypto-Agility** | Algorithms and keys must be rotatable. No hardcoded cryptographic dependencies. |
| **Switchability (Wechselfähigkeit)** | Minimum requirement: ability to switch between operators and providers. No vendor lock-in. |

---

## 5. EU Regulations -- Applicable but Not Named on the Website

The following EU regulations are **directly applicable** to the D-Stack or
technologies on it, but are **not referenced anywhere** on the website. This is
a significant gap in the D-Stack's compliance posture: it mandates BSI
frameworks but is entirely silent on the EU regulatory landscape.

### 5.1 NIS2 Directive (EU 2022/2555)

| | |
|---|---|
| **Why it applies** | Public administration is classified as an essential entity under NIS2 |
| **Transposition** | Must be transposed into German law (IT-Sicherheitsgesetz 2.0 / NIS2UmsuCG) |
| **Key Article 21 requirements** | Incident handling (24h/72h/30d reporting), business continuity, supply chain security, vulnerability handling and disclosure, cybersecurity risk assessment, MFA / continuous authentication, secured voice/video/text, cyber hygiene and training |

**Landscape gaps against NIS2 Article 21:**

| Requirement | What is missing |
|---|---|
| Incident handling | No SIEM, no SOAR, no incident ticketing (TheHive, PagerDuty) |
| Business continuity | No backup tools, no disaster recovery, no HA clustering |
| Supply chain security | No SBOM tools (Syft, CycloneDX), no dependency scanning |
| Vulnerability handling | No vulnerability scanners, no patch management, no CVE tracking |
| Risk assessment | No GRC platform, no penetration testing tools |
| MFA / continuous auth | OTP listed but no MFA platform; no continuous authentication |
| Secured comms | MLS for messaging; no secure video/voice (Jitsi, Matrix/Element) |
| Cyber hygiene | No security awareness or training platforms |

### 5.2 Cyber Resilience Act (EU 2024/2847)

| | |
|---|---|
| **Why it applies** | Applies to all software products placed on the EU market |
| **Effective** | Mandatory vulnerability reporting from September 2026; full compliance from December 2027 |
| **Key Annex I requirements** | SBOM, vulnerability handling without delay, security event logging, software update mechanism, build signing and provenance, secure-by-default configuration, runtime exploit mitigation, secure data deletion, conformity assessment |

**Landscape gaps against CRA Annex I:**

| Requirement | What is missing |
|---|---|
| SBOM | No SBOM generators. Named in Gesamtbild but not on landscape |
| Vulnerability handling | No scanning, no CVE tracking, no automated patching |
| Security event logging | No audit logging, no SIEM, no observability stack |
| Update mechanism | No OTA update or update signing infrastructure |
| Build signing | No Sigstore/cosign, no in-toto, no Notary |
| Secure-by-default | No hardening tools, no config-as-code enforcement |
| Runtime mitigation | No SELinux, AppArmor, gVisor, seccomp on the landscape |
| Secure deletion | No secure wipe or crypto-shredding tools |
| Conformity assessment | No compliance dashboards or documentation platforms |

**Note:** BSI TR-03183 provides German guidance for CRA SBOM requirements. The
Gesamtbild mandates BSI TRs generically but does not reference TR-03183
specifically.

### 5.3 EU AI Act (EU 2024/1689)

| | |
|---|---|
| **Why it applies** | The Gesamtbild has extensive AI sections (Agentische und Generative KI) and mandates "Responsible AI" compliance for AI solution providers |
| **Key requirements** | Risk classification, conformity assessment for high-risk AI, transparency obligations, data governance, human oversight, accuracy and robustness |

The Gesamtbild requires AI provenance, licensing, and processing transparency
but never names the AI Act. No AI governance tooling is on the landscape.

### 5.4 eIDAS 2.0 (EU 2024/1183)

| | |
|---|---|
| **Why it applies** | The EUDI Wallet is listed as a D-Stack base service under "Vertrauen" (trust). The EUDI Wallet is the central instrument of eIDAS 2.0 |
| **Key requirements** | Electronic identification, trust services, qualified electronic signatures, electronic seals |

eIDAS is never named on the website despite the EUDI Wallet being a listed
base service.

### 5.5 GDPR (EU 2016/679)

| | |
|---|---|
| **Why it applies** | Any system processing personal data must comply with GDPR. The D-Stack handles citizen-facing services (EUDI Wallet, FIT-Connect, NOOTS) |
| **Key requirements** | Data protection by design and default, DPIA, consent management, data subject rights, breach notification |

GDPR is not referenced on the website as a technology stack requirement. No
privacy-enhancing technologies or data protection tooling is on the landscape.

### 5.6 EU Interoperability Act (EU 2024/903)

| | |
|---|---|
| **Why it applies** | Interoperability is one of the six evaluation criteria. The Act requires interoperability assessments for public sector digital services |
| **Key requirements** | Interoperability assessments, European Interoperability Framework (EIF) compliance, open standards preference, reusability |

The D-Stack's interoperability criterion aligns with the Act's intent but
neither the Act nor the EIF is referenced.

### 5.7 EU Data Act (EU 2023/2854)

| | |
|---|---|
| **Why it applies** | The Gesamtbild discusses data exchange, data spaces, and IoT data flows |
| **Key requirements** | Data access and use rights, data sharing obligations, interoperability requirements for data processing services, switching between providers |
| **Effective** | September 2025 |

### 5.8 EU Data Governance Act (EU 2022/868)

| | |
|---|---|
| **Why it applies** | DCAT and data catalogues are on the landscape. The Gesamtbild discusses data sharing and data intermediaries |
| **Key requirements** | Conditions for re-use of public sector data, data intermediation services, data altruism |

---

## 6. German Federal Regulations -- Applicable but Not Named

### 6.1 IT-Sicherheitsgesetz 2.0 / NIS2UmsuCG

| | |
|---|---|
| **What it is** | National transposition of NIS2 into German law |
| **Why it matters** | Extends BSI authority, defines KRITIS obligations, mandates incident reporting to BSI |

### 6.2 Onlinezugangsgesetz 2.0 (OZG 2.0)

| | |
|---|---|
| **What it is** | Federal law requiring digital access to government services |
| **Why it matters** | Directly relevant to the Surface and Access layers of the D-Stack. FIT-Connect (a listed base service) is an OZG implementation tool |

### 6.3 E-Government-Gesetz (EGovG)

| | |
|---|---|
| **What it is** | Federal e-government obligations |
| **Why it matters** | Requires electronic access to government, electronic file keeping, open data |

### 6.4 Barrierefreiheitsstärkungsgesetz (BFSG) / BITV 2.0

| | |
|---|---|
| **What it is** | Accessibility law (BFSG) and its implementing regulation for IT (BITV 2.0) |
| **Why it matters** | PDF/UA is named on the Gesamtbild as an accessible document format. The website itself has an accessibility statement. But neither BFSG, BITV 2.0, WCAG, nor EN 301 549 (EU ICT accessibility standard) are named as stack requirements |

**Gap:** Accessibility is acknowledged (PDF/UA) but the regulatory framework
is not referenced. No accessibility testing tools are on the landscape.

### 6.5 Vergaberecht (Public Procurement Law)

| | |
|---|---|
| **What it is** | GWB §§97 ff., VgV, UVgO -- the legal framework governing public procurement |
| **Why it matters** | EVB-IT is named but the underlying procurement law is not. The "Buy before Make" and "Made in EU First" principles must comply with EU procurement directives and German procurement law |

### 6.6 BSI-Kritisverordnung (BSI-KritisV)

| | |
|---|---|
| **What it is** | Regulation defining critical infrastructure sectors and thresholds |
| **Why it matters** | Government IT platforms serving essential functions may qualify as KRITIS |

### 6.7 Registermodernisierungsgesetz (RegMoG)

| | |
|---|---|
| **What it is** | Law modernising government registers |
| **Why it matters** | NOOTS (listed as a D-Stack base service) is a direct implementation of RegMoG requirements |

---

## 7. Evaluation Criteria and Their Compliance Status

The [Kriterien](https://deutschland-stack.gov.de/kriterien/) page defines six
evaluation criteria. The website explicitly states these are **not yet binding**:

> *"Die bestehenden Kriterien haben dabei aktuell leider keinen Detailgrad der
> für eine automatisierte Erhebung und Nutzung in Compliance- und
> Bewertungsprozessen genutzt werden kann. Sie dienen somit vorerst nur der
> Orientierung."*
>
> (The existing criteria currently lack the level of detail that could be used
> for automated collection and use in compliance and assessment processes. They
> therefore serve only as orientation for now.)

This is a significant admission: the criteria are **guidance only**, not
enforceable compliance mechanisms.

| Criterion | Description | Compliance gap |
|---|---|---|
| **Digital Sovereignty** | Switchability, open source, European providers | No automated switchability assessment; no vendor lock-in detection tooling |
| **Interoperability** | Open standards, API compatibility, data portability | No interoperability testing tools; EU Interoperability Act not referenced |
| **Future-Proofing** | Scalability, maintainability, active development | No automated checks for project health or sustainability metrics |
| **Market Relevance** | Adoption, community, ecosystem | No market analysis tooling |
| **Trustworthiness** | Security, privacy, reliability | BSI frameworks mandated but no verification tooling on the landscape |
| **Sustainability** | Resource efficiency, environmental impact | No sustainability metrics or reporting tools |

---

## 8. Cross-Framework Gap Summary

Technology domains required by **multiple frameworks** with **no corresponding
technology** on the landscape:

| Gap domain | Grundschutz | C5 | NIS2 | CRA | AI Act | eIDAS | Example technologies |
|---|---|---|---|---|---|---|---|
| **SIEM / log management / monitoring** | Yes | Yes | Yes | Yes | -- | -- | Wazuh, ELK/OpenSearch, Grafana, Prometheus |
| **IAM platform / IdP** | Yes | Yes | Yes | Yes | -- | Yes | Keycloak, FreeIPA, Zitadel |
| **Vulnerability scanning** | Yes | Yes | Yes | Yes | -- | -- | OpenVAS/Greenbone, Trivy, Grype |
| **Key management / secrets** | Yes | Yes | Yes | Yes | -- | Yes | HashiCorp Vault, SOPS, Barbican |
| **Incident response / SOAR** | Yes | Yes | Yes | Yes | -- | -- | TheHive, Cortex, Shuffle |
| **SBOM & supply chain** | -- | -- | Yes | Yes | -- | -- | Syft, Grype, CycloneDX, SPDX tools |
| **Backup & disaster recovery** | Yes | Yes | Yes | -- | -- | -- | Velero, Restic, Bareos, BorgBackup |
| **Firewall / network segmentation** | Yes | Yes | Yes | -- | -- | -- | pfSense, OPNsense, Calico, Cilium |
| **IDS/IPS / runtime security** | Yes | Yes | Yes | -- | -- | -- | Suricata, Falco, KubeArmor |
| **Policy enforcement / compliance-as-code** | -- | Yes | -- | Yes | Yes | -- | OPA/Gatekeeper, Kyverno, Checkov |
| **SAST/DAST code scanning** | -- | Yes | -- | Yes | -- | -- | SonarQube, Semgrep, OWASP ZAP |
| **Build signing / provenance** | -- | -- | -- | Yes | -- | Yes | Sigstore/cosign, in-toto, Notary |
| **VPN** | Yes | -- | Yes | -- | -- | -- | WireGuard, OpenVPN, strongSwan |
| **WAF** | Yes | Yes | -- | -- | -- | -- | ModSecurity, Coraza |
| **Asset management / CMDB** | Yes | Yes | Yes | -- | -- | -- | NetBox, GLPI, Ralph |
| **GRC / risk management** | Yes | Yes | Yes | -- | Yes | -- | verinice, OpenRMF, Eramba |
| **AI governance / model registry** | -- | -- | -- | -- | Yes | -- | MLflow, DVC, ModelDB |
| **Data protection / privacy tools** | -- | -- | -- | -- | -- | -- | No PETs, no consent management, no DPIA tools |
| **Accessibility testing** | -- | -- | -- | -- | -- | -- | axe, Pa11y, WAVE |

---

## 9. Priority Recommendations

### 9.1 Highest-Impact Technology Additions

The 10 most impactful additions to close the most compliance gaps:

| Priority | Technology | Frameworks addressed | Rationale |
|---|---|---|---|
| 1 | **SIEM / monitoring stack** (Wazuh + Prometheus + Grafana) | Grundschutz, C5, NIS2, CRA | Required by all 4 security frameworks. No alternative exists on the landscape. |
| 2 | **IAM platform** (Keycloak) | Grundschutz, C5, NIS2, CRA, eIDAS | Auth protocols exist but no identity provider. Keycloak is open source, EU-deployed. |
| 3 | **Vulnerability scanner** (Trivy + OpenVAS/Greenbone) | Grundschutz, C5, NIS2, CRA | Required by all 4 security frameworks. Greenbone is a German company. |
| 4 | **Key management** (HashiCorp Vault) | Grundschutz, C5, NIS2, CRA, eIDAS | Crypto-agility is mandated but no key management exists. |
| 5 | **Incident response** (TheHive + Cortex) | Grundschutz, C5, NIS2, CRA | NIS2 requires 24h incident reporting. No tooling exists. |
| 6 | **SBOM tooling** (Syft + Grype) | NIS2, CRA | Named in Gesamtbild. CRA makes SBOM legally mandatory from 2027. |
| 7 | **Backup solution** (Velero + Restic) | Grundschutz, C5, NIS2 | Layer model lists "Sicherung und Wiederherstellung" with zero products. |
| 8 | **Firewall / network policy** (Cilium or OPNsense) | Grundschutz, C5, NIS2 | Transport protocols exist but no network security enforcement. |
| 9 | **IDS / runtime security** (Falco + Suricata) | Grundschutz, C5, NIS2 | DER layer has no products. Runtime security is a Zero-Trust essential. |
| 10 | **GRC platform** (verinice) | Grundschutz, C5, NIS2, AI Act | verinice is German, built specifically for IT-Grundschutz compliance. |

### 9.2 Regulatory Reference Gaps

The website should reference these regulations to demonstrate awareness and
alignment:

| Missing reference | Priority | Rationale |
|---|---|---|
| **NIS2 Directive** | Critical | Public administration is an essential entity. Incident reporting obligations begin 2025. |
| **Cyber Resilience Act** | Critical | SBOM is already mandated; CRA makes it law. Vulnerability reporting mandatory from Sep 2026. |
| **EU AI Act** | High | "Responsible AI" is required but the legal framework is not named. |
| **eIDAS 2.0** | High | EUDI Wallet is a listed base service but eIDAS is never mentioned. |
| **GDPR** | High | Citizen-facing services process personal data. |
| **OZG 2.0** | High | FIT-Connect is an OZG tool but OZG is not referenced. |
| **ITSiG 2.0 / NIS2UmsuCG** | High | National NIS2 transposition. |
| **EU Interoperability Act** | Medium | Interoperability is a core criterion. |
| **BFSG / BITV 2.0** | Medium | Accessibility is acknowledged (PDF/UA) but the legal framework is absent. |
| **Data Act / DGA** | Medium | Data exchange is discussed but data regulation is not referenced. |

### 9.3 Governance Process Gaps

| Gap | Recommendation |
|---|---|
| Criteria are non-binding ("orientation only") | Develop machine-readable, automatable compliance criteria with measurable thresholds |
| No conformity assessment process | Establish a formal assessment process for technologies entering the landscape |
| No audit mechanism | Define periodic compliance review cycles aligned with BSI Grundschutz audit requirements |
| Binding vs. optional components undefined | Publish the classification of which technologies are mandatory vs. optional (per MPK No. 205 requirement, deadline 31 March 2026) |
| No Schutzbedarf classification published | Publish protection level categories for each technology domain |
