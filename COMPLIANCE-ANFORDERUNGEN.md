# D-Stack Compliance-Anforderungen

> Umfassende Bestandsaufnahme der Compliance-Frameworks, Verordnungen und
> Governance-Anforderungen, die fur den Deutschland Stack gelten -- sowohl
> diejenigen, die **explizit auf der Webseite genannt werden**, als auch
> diejenigen, die **anwendbar, aber noch nicht referenziert sind**.
>
> Letzter Abgleich mit Webseite und Landkarten-Daten: Marz 2026

---

## 1. Verbindliche Frameworks, die auf der Webseite genannt werden

Diese Frameworks werden auf
[deutschland-stack.gov.de](https://deutschland-stack.gov.de/) mit
verbindlicher Sprache aufgefuhrt ("werden festgelegt", "einzuhalten",
"verbindlich", "einzusetzen").

### 1.1 BSI IT-Grundschutz kompakt

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Wortlaut** | *"Anforderungen gemäß BSI IT-Grundschutz kompakt"* |
| **Verbindlich?** | Ja -- verbindliche Sicherheitsbasislinie |
| **Gilt fur** | Technologien auf dem Stack und deren Betreiber |

Die Webseite spezifiziert "kompakt" -- die vereinfachte Schnelleinstiegs-
Variante des IT-Grundschutzes, nicht zwingend das vollstandige
Grundschutz-Kompendium. Diese Unterscheidung ist relevant: Grundschutz kompakt
ist fur kleinere Organisationen und schnellere Einfuhrung konzipiert, wahrend
das vollstandige Kompendium (mit ca. 100 Bausteinen) umfassender, aber
aufwandiger ist.

**Grundschutz-Kompendium Baustein-Schichten und Landkarten-Abdeckung:**

| Baustein-Schicht | Bereich | Landkarten-Abdeckung |
|---|---|---|
| **OPS** (Betrieb) | Patch-Management, Schwachstellenmanagement, Logging, Monitoring, Cloud-Nutzung | **Keine.** Kein SIEM, keine Schwachstellenscanner, kein Patch-Management, kein Konfigurationsmanagement |
| **DER** (Detektion und Reaktion) | Angriffserkennung, Incident Response, Forensik, Auditierung | **Keine.** Kein IDS/IPS, kein SOAR, keine Forensik-Werkzeuge |
| **SYS** (IT-Systeme) | Server, Clients, Mobilgerate, Virtualisierung, IoT-Gerate | **Minimal.** Container-Orchestrierung vorhanden, aber keine OS-Hartungswerkzeuge, kein MDM, keine Hypervisoren, kein Endpunktschutz |
| **NET** (Netze) | Firewalls, VPN, WLAN-Management, Netzsegmentierung | **Teilweise.** Transportprotokolle gelistet (TLS, IPSec, QUIC), aber keine Firewalls, keine VPN-Losungen, kein Netzwerk-Monitoring |
| **CON** (Konzepte) | Datensicherung, Schlusselmanagement, sicheres Loschen | **Teilweise.** Verschlusselungsalgorithmen gelistet, aber keine Backup-Werkzeuge, kein Key-Management (Vault), kein DLP |
| **IND** (Industrielle IT) | ICS/SCADA, OT-Sicherheit | **Keine.** Vollstandig abwesend |
| **INF** (Infrastruktur) | Physische Zutrittskontrolle, Rechenzentrumsverwaltung | **Keine.** Vollstandig abwesend |
| **APP** (Anwendungen) | Webanwendungssicherheit, Verzeichnisdienste, E-Mail-Sicherheit | **Teilweise.** Datenbanken abgedeckt, aber keine WAF, kein LDAP/Verzeichnisdienst, kein E-Mail-Security-Gateway |

### 1.2 BSI Technische Richtlinien

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Wortlaut** | *"Einhaltung der technischen Richtlinien BSI"* |
| **Verbindlich?** | Ja -- "Einhaltung" = Compliance |
| **Gilt fur** | Technologien auf dem Stack |

Keine konkreten TR-Nummern werden genannt. Die relevantesten Technischen
Richtlinien fur diesen Stack umfassen:

| BSI TR | Gegenstand | Landkarten-Relevanz |
|---|---|---|
| **TR-02102** | Kryptographische Algorithmen und Schlussellangen | Direkt relevant -- AES, RSA, SHA, ML-KEM auf der Landkarte. TR-02102 regelt zulassige Schlussellangen und Modi. |
| **TR-03116** | Kryptographische Protokolle (TLS, IPSec, S/MIME) | Direkt relevant -- TLS und IPSec auf der Landkarte. Regelt Mindest-TLS-Versionen und Cipher-Suites. |
| **TR-03107** | Elektronische Identitaten und Vertrauensdienste | Relevant fur EUDI-Wallet (als Basisdienst gelistet) und eIDAS-Integration. |
| **TR-03125** | Beweiswerterhaltung / Langzeitarchivierung (TR-ESOR) | Relevant fur Dokumentenstandards (ODF, PDF/UA im Gesamtbild genannt). |
| **TR-03183** | Cyber-Resilienz-Anforderungen (SBOM) | Direkt relevant -- SBOM im Gesamtbild genannt. TR-03183 enthalt BSI-SBOM-Leitfaden zum CRA. |
| **TR-03148** | Sichere Breitband-Router | Relevant fur Netzwerkschicht (DNS, BGP, IPv6 auf der Landkarte). |

**Lucke:** Die Landkarte enthalt die Algorithmen, aber kein Werkzeug zur
Uberprufung oder Durchsetzung der TR-Konformitat (kein Krypto-
Konfigurationsaudit, kein TLS-Scanner, kein Zertifikatsmanagement).

### 1.3 BSI-C5-Katalog

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Wortlaut** | *"C5 Katalog für Cloud-Dienste"* |
| **Verbindlich?** | Ja -- verbindlich fur Cloud-Dienste |
| **Gilt fur** | Cloud-Dienstanbieter und -Betreiber innerhalb des Stacks |

Der C5:2020-Katalog definiert 17 Kontrollbereiche. Abdeckung gegenuber der
Landkarte:

| C5-Bereich | Status |
|---|---|
| **IDM** (Identitats- und Zugriffsmanagement) | **Lucke.** Authentifizierungsprotokolle vorhanden (OAuth, OIDC), aber keine IAM-Plattform (Keycloak, FreeIPA) oder PAM |
| **CRY** (Kryptographie und Schlusselmanagement) | **Lucke.** Algorithmen vorhanden, aber kein Key-Management-Dienst (Vault, Barbican) oder HSM-Integration |
| **COM** (Kommunikationssicherheit) | **Teilweise.** TLS, IPSec, QUIC gelistet |
| **PHY** (Physische Sicherheit) | **Lucke.** Vollstandig abwesend |
| **OPS** (Betriebssicherheit) | **Lucke.** Kein Change-Management, kein Kapazitatsmanagement, kein operatives Monitoring |
| **LOG** (Protokollierung und Monitoring) | **Lucke.** Keine zentrale Logging-, Alerting- oder Monitoring-Plattform |
| **SIM** (Sicherheitsvorfallmanagement) | **Lucke.** Kein SIEM oder Incident-Response-Plattform |
| **BCM** (Business-Continuity-Management) | **Lucke.** Keine Backup-, Disaster-Recovery- oder Failover-Werkzeuge |
| **AM** (Asset-Management) | **Lucke.** Keine CMDB oder Asset-Inventur |
| **HR** (Personal) | Ausserhalb des Technologie-Stack-Umfangs |
| **PSA** (Physische Sicherheit und Umgebung) | **Lucke.** Keine Rechenzentrumsinfrastruktur oder physische Sicherheit |
| **PRD** (Beschaffung und Entwicklung) | **Teilweise.** CI/CD-Werkzeuge vorhanden, aber keine SAST/DAST-Scanner |
| **SP** (Sicherheitsrichtlinien) | **Lucke.** Keine Policy-as-Code-Werkzeuge |
| **ORG** (Organisation der Informationssicherheit) | Governance-Angelegenheit, keine Technologie |
| **DEV** (Cloud-Entwicklungssicherheit) | **Lucke.** Container-Orchestrierung vorhanden, aber keine Laufzeitsicherheit (Falco) oder Image-Scanning (Trivy) |
| **PI** (Portabilitat und Interoperabilitat) | **Lucke.** Keine Datenmigrations- oder Portabilitatstools |
| **SSO** (Compliance und Audit) | **Lucke.** Keine Audit- oder Compliance-Werkzeuge |

### 1.4 DVC / OpenStack / SCS Cloud-Standards

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > Managed Services und Cloud |
| **Wortlaut** | *"Standards aus Deutsche Verwaltungscloud (DVC), OpenStack und Sovereign Cloud Stack (SCS) einzuhalten sind"* |
| **Verbindlich?** | Ja -- "einzuhalten" ist die starkste Compliance-Sprache auf der gesamten Webseite |
| **Gilt fur** | Cloud-Plattform-Betreiber und -Anbieter |

**Lucke:** Weder OpenStack noch SCS erscheinen auf der Landkarte. DVC wird
referenziert, aber nicht als Technologie gelistet. Die verbindlichen
Cloud-Standards haben keine entsprechenden Landkarten-Eintrage.

### 1.5 EVB-IT-Beschaffungsrahmen

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > Managed Services und Cloud |
| **Wortlaut** | *"Grundlagen der Beschaffung genutzt (u.a. EVB-IT)"* |
| **Verbindlich?** | Ja -- EVB-IT ist durch Verwaltungsvorschrift fur die Bundes-IT-Beschaffung rechtsverbindlich |
| **Gilt fur** | Beschaffungsprozesse (Nutzer des Stacks) |

EVB-IT ist nicht auf der Landkarte. Die Webseite fordert zudem, dass EVB-IT
"dynamisiert" werden soll, was impliziert, dass der aktuelle Rahmen als zu
starr fur Cloud-/agile Beschaffung angesehen wird.

### 1.6 Kryptographische Standards

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > IT-Sicherheit |
| **Verbindlich?** | Ja -- "werden festgelegt", "einzusetzen" |
| **Gilt fur** | Alle Technologien auf dem Stack |

Konkrete Vorgaben:

| Anforderung | Standard | Auf der Landkarte? |
|---|---|---|
| Symmetrische Verschlusselung | **AES** | Ja |
| Asymmetrische Verschlusselung | **RSA**, **ECIES** | Ja |
| Hashing | **SHA** | Ja |
| Post-Quanten | **ML-KEM** | Ja |
| Authentifizierungsprotokolle | **OAuth 2.0**, **OIDC**, **JWT** -- "sind einzusetzen" | Ja |
| Multi-Faktor-Authentifizierung | **OTP** -- "zu verwenden" entsprechend Sicherheitsbedarf | Ja |
| Krypto-Agilitat | Schlussel- und Algorithmus-Rotation | **Kein Werkzeug.** Kein Key-Management, keine Rotationsautomatisierung |
| Messaging-Sicherheit | **MLS** (Messaging Layer Security) | Ja |

**Lucke:** Algorithmen sind gelistet, aber kein Werkzeug fur
Schlusselmanagement, Zertifikats-Lebenszyklus, Krypto-Konfigurationsaudit
oder Durchsetzung der Krypto-Agilitat existiert. HashiCorp Vault,
cert-manager o.A. fehlen.

### 1.7 SBOM-Anforderung

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > DevSecOps und APIs |
| **Verbindlich?** | Ja -- als erforderlich fur Softwarekomponenten-Auflistung angegeben |
| **Gilt fur** | Alle Software auf dem Stack |

SPDX und CycloneDX werden als SBOM-Formate genannt. Keines ist auf der
Landkarte, und kein SBOM-Generierungswerkzeug (Syft, Trivy, CycloneDX CLI)
ist gelistet.

### 1.8 DevSecOps-Sicherheitsmechanismen

| | |
|---|---|
| **Quelle** | [Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) > DevSecOps und APIs |
| **Verbindlich?** | Ja -- "DevSecOps Only" ist ein erklartes Architekturprinzip |
| **Gilt fur** | Alle Entwicklung und Betrieb |

Das Gesamtbild fordert:
- Scanning-, Test- und Analysemechanismen
- Monitoring-, Logging- und Observability-Mechanismen
- OWASP als Handlungsleitfaden

**Lucke:** CI/CD-Werkzeuge existieren (Jenkins, GitLab, GitHub Actions), aber
keine SAST/DAST-Scanner (SonarQube, Semgrep, OWASP ZAP), kein
Monitoring-/Logging-/Observability-Stack (Prometheus, Grafana, OpenTelemetry)
und keine Laufzeitsicherheit (Falco, KubeArmor).

---

## 2. Referenzierte, aber nicht verbindliche Frameworks

Diese Frameworks erscheinen auf der Webseite mit empfehlendem Sprachgebrauch
("ggf.", "u.a.", "Handlungsleitfaden") statt verbindlicher Vorgabe.

### 2.1 OWASP

| | |
|---|---|
| **Quelle** | Gesamtbild > DevSecOps und APIs |
| **Wortlaut** | *"OWASP als Handlungsleitfaden"* |
| **Status** | Empfohlene Praxisleitlinie, kein verbindlicher Standard |

OWASP ist nicht auf der Landkarte. Kein OWASP-Werkzeug ist gelistet (ZAP,
Dependency-Check, ASVS, SAMM).

### 2.2 IEEE 2675

| | |
|---|---|
| **Quelle** | Gesamtbild > DevSecOps und APIs |
| **Wortlaut** | *"(siehe ggf. auch IEEE 2675)"* |
| **Status** | Empfehlung -- "ggf." = gegebenenfalls |

IEEE 2675 ist der Standard fur DevOps-Praktiken. Im Kontext von CI/CD, IaC
und PaC referenziert. Nicht auf der Landkarte.

### 2.3 ITIL

| | |
|---|---|
| **Quelle** | Gesamtbild > Managed Services und Cloud |
| **Wortlaut** | *"standardisierten Vertragsgrundlagen und Berichtsmechanismen ausgestattet werden (u.a. ITIL, SLAs, AGBs/GGBs)"* |
| **Status** | Als Beispiel-Framework referenziert -- "u.a." = unter anderem |

ITIL wird fur Managed-Service-Vertrage neben SLAs und allgemeinen
Geschaftsbedingungen referenziert. Nicht auf der Landkarte.

### 2.4 IBCS (International Business Communication Standards)

| | |
|---|---|
| **Quelle** | Gesamtbild > Echtzeitanalytik |
| **Wortlaut** | *"Visualisierungs-, Navigations- und Suchfunktionen (u.a. Dashboard, IBCS)"* |
| **Status** | Als Datenvisualisierungsstandard referenziert |

### 2.5 Responsible-AI-Compliance

| | |
|---|---|
| **Quelle** | Gesamtbild > Agentische und Generative KI |
| **Wortlaut** | *"Einhaltung der Compliance gegeben werden muss (im Sinne Responsible AI, u.a. Nachweise zu Quellen, Lizenzen, Verarbeitung)"* |
| **Status** | Verbindliche Anforderung an KI-Anbieter ("muss...gegeben werden"), aber kein spezifischer Standard referenziert |

Das Gesamtbild verlangt von KI-Losungen Herkunftsnachweise, Lizenzierung und
Verarbeitungstransparenz. Dies steht im Einklang mit dem EU AI Act, der
jedoch nicht namentlich genannt wird. Kein spezifischer Standard (z.B.
ISO/IEC 42001 fur KI-Managementsysteme) wird referenziert.

---

## 3. Politische und Governance-Vorgaben

Dies sind die politischen Entscheidungen, die die Existenz des D-Stacks
begründen und seine Governance-Parameter festlegen.

### 3.1 Koalitionsvertrag ("Verantwortung fur Deutschland")

| | |
|---|---|
| **Typ** | Politisches Mandat |
| **Anforderungen** | Interoperabler, europaischer, souveraner Technologie-Stack; Integration von KI, Cloud-Diensten, Basiskomponenten; Berucksichtigung europaischer Anbieter |
| **Gilt fur** | Die gesamte D-Stack-Initiative |

### 3.2 Foderale Modernisierungsagenda (MPK-Beschluss Nr. 205)

| | |
|---|---|
| **Typ** | Ministerprasidentenkonferenz-Beschluss |
| **Anforderungen** | Offene, sichere, skalierbare IT-Infrastruktur; Open Source vorrangig; europaische souverane Anbieter vorrangig; verbindliche und fakultative Komponenten |
| **Frist** | Standards und Governance bis **31. Marz 2026** festzulegen |
| **Gilt fur** | Bund-Lander-IT-Kooperation |

### 3.3 Digitalministerkonferenz-Beschlusse

Drei Beschlusse der 4. Digitalministerkonferenz:

| Beschluss | Anforderung |
|---|---|
| **TOP 3.1** | Lock-in-Reduzierung, europaische Souveranitat, standardisiertes Cloud-Hosting |
| **TOP 3.3** | Plattformkern muss *verbindlich* und offen zuganglich sein |
| **TOP 3.8** | Offene Standards und Schnittstellen *vorrangig* eingesetzt; kooperatives Steuerungsmodell mit Wirtschaft und Landern |

### 3.4 Bundeskabinett-Beschluss (Modernisierungsagenda Bund, V.6)

| | |
|---|---|
| **Typ** | Kabinettssbeschluss |
| **Anforderungen** | Modulare, wiederverwendbare Losungen; Einbindung von Landern und Kommunen; KI-gestutzte Automatisierung; Industriestandards als Grundlage |

### 3.5 IT-Planungsrat

| | |
|---|---|
| **Quelle** | [Beteiligung](https://deutschland-stack.gov.de/beteiligung/) |
| **Rolle** | Steuerungsgremium fur Bund-Lander-IT-Kooperation |
| **Relevanz** | IT-Planungsrat-Beschlusse sind fur die IT-Zusammenarbeit von Bund und Landern verbindlich. Technologien auf dem D-Stack konnen IT-Planungsrat-Beschlussen unterliegen. |

---

## 4. Architekturprinzipien mit Compliance-Implikationen

Das Gesamtbild deklariert Architekturprinzipien, die als Compliance-
Anforderungen fur jede fur den Stack in Betracht gezogene Technologie fungieren.

| Prinzip | Compliance-Implikation |
|---|---|
| **API-First** | Alle Technologien mussen APIs bereitstellen. Keine geschlossenen oder proprietar-exklusiven Schnittstellen. |
| **Zero-Trust** | Alle Elemente erfordern flexible vertrauensbildende Massnahmen. Impliziert Endpunkt-Zustandsbewertung, Workload-Identitat, kontinuierliche Authentifizierung. |
| **DevSecOps Only** | Sicherheit muss in Entwicklungs- und Betriebspipelines integriert sein. Keine Trennung von Sicherheit und Entwicklung/Betrieb. |
| **Managed Services Only** | Alle Dienste mussen professionell mit SLAs, Monitoring und Incident Response betrieben werden. |
| **Made in EU First** | Europaische Produkte priorisiert. Nicht-EU-Produkte nur zulassig, wenn keine EU-Alternative existiert. |
| **Buy before Make** | Marktprodukte gegenuber Eigenentwicklung bevorzugt. |
| **Open Source bevorzugt** | Open-Source-Losungen vorrangig eingesetzt (aus MPK-Beschluss). |
| **Krypto-Agilitat** | Algorithmen und Schlussel mussen rotierbar sein. Keine hartcodierten kryptographischen Abhangigkeiten. |
| **Wechselfahigkeit** | Mindestanforderung: Fahigkeit zum Wechsel zwischen Betreibern und Anbietern. Kein Vendor-Lock-in. |

---

## 5. EU-Verordnungen -- anwendbar, aber auf der Webseite nicht genannt

Die folgenden EU-Verordnungen sind fur den D-Stack oder dessen Technologien
**direkt anwendbar**, werden aber **nirgendwo** auf der Webseite referenziert.
Dies ist eine erhebliche Lucke in der Compliance-Darstellung des D-Stacks: Er
schreibt BSI-Frameworks vor, schweigt aber vollig zur EU-Regulierungslandschaft.

### 5.1 NIS2-Richtlinie (EU 2022/2555)

| | |
|---|---|
| **Warum anwendbar** | Die offentliche Verwaltung ist als wesentliche Einrichtung unter NIS2 klassifiziert |
| **Umsetzung** | Muss in deutsches Recht umgesetzt werden (IT-Sicherheitsgesetz 2.0 / NIS2UmsuCG) |
| **Wesentliche Anforderungen (Art. 21)** | Vorfallbehandlung (24h/72h/30d-Meldung), Business Continuity, Lieferkettensicherheit, Schwachstellenbehandlung und -offenlegung, Cybersicherheits-Risikobewertung, MFA / kontinuierliche Authentifizierung, gesicherte Sprach-/Video-/Textkommunikation, Cyberhygiene und Schulung |

**Landkarten-Lucken gegenuber NIS2 Artikel 21:**

| Anforderung | Was fehlt |
|---|---|
| Vorfallbehandlung | Kein SIEM, kein SOAR, kein Incident-Ticketing (TheHive, PagerDuty) |
| Business Continuity | Keine Backup-Werkzeuge, keine Disaster-Recovery, kein HA-Clustering |
| Lieferkettensicherheit | Keine SBOM-Werkzeuge (Syft, CycloneDX), kein Dependency-Scanning |
| Schwachstellenbehandlung | Keine Schwachstellenscanner, kein Patch-Management, kein CVE-Tracking |
| Risikobewertung | Keine GRC-Plattform, keine Penetrationstest-Werkzeuge |
| MFA / kontinuierliche Auth. | OTP gelistet, aber keine MFA-Plattform; kein Mechanismus fur kontinuierliche Authentifizierung |
| Gesicherte Kommunikation | MLS fur Messaging gelistet; keine sichere Video-/Sprachplattform (Jitsi, Matrix/Element) |
| Cyberhygiene | Keine Plattformen fur Sicherheitsbewusstsein oder Schulung |

### 5.2 Cyber Resilience Act (EU 2024/2847)

| | |
|---|---|
| **Warum anwendbar** | Gilt fur alle Softwareprodukte, die auf den EU-Markt gebracht werden |
| **Gultigkeit** | Pflicht zur Schwachstellen-Meldung ab September 2026; volle Konformitat ab Dezember 2027 |
| **Wesentliche Anforderungen (Anhang I)** | SBOM, Schwachstellenbehandlung ohne Verzogerung, Sicherheitsereignis-Protokollierung, Software-Update-Mechanismus, Build-Signierung und Herkunftsnachweis, sichere Standardkonfiguration, Laufzeit-Exploit-Abschwachung, sicheres Loschen von Daten, Konformitatsbewertung |

**Landkarten-Lucken gegenuber CRA Anhang I:**

| Anforderung | Was fehlt |
|---|---|
| SBOM | Keine SBOM-Generatoren. Im Gesamtbild genannt, aber nicht auf der Landkarte |
| Schwachstellenbehandlung | Kein Scanning, kein CVE-Tracking, kein automatisiertes Patching |
| Sicherheitsereignis-Protokollierung | Kein Audit-Logging, kein SIEM, kein Observability-Stack |
| Update-Mechanismus | Keine OTA-Update- oder Update-Signierungsinfrastruktur |
| Build-Signierung | Kein Sigstore/cosign, kein in-toto, kein Notary |
| Sichere Standardkonfiguration | Keine Hartungswerkzeuge, keine Config-as-Code-Durchsetzung |
| Laufzeit-Abschwachung | Kein SELinux, AppArmor, gVisor, seccomp auf der Landkarte |
| Sicheres Loschen | Keine Werkzeuge fur sicheres Loschen oder Krypto-Shredding |
| Konformitatsbewertung | Keine Compliance-Dashboards oder Dokumentationsplattformen |

**Hinweis:** BSI TR-03183 enthalt deutsche Leitlinien fur CRA-SBOM-
Anforderungen. Das Gesamtbild schreibt BSI TRs generisch vor, referenziert
aber TR-03183 nicht spezifisch.

### 5.3 EU AI Act (EU 2024/1689)

| | |
|---|---|
| **Warum anwendbar** | Das Gesamtbild enthalt umfangreiche KI-Abschnitte und schreibt "Responsible AI"-Compliance fur KI-Losungsanbieter vor |
| **Wesentliche Anforderungen** | Risikoklassifizierung, Konformitatsbewertung fur Hochrisiko-KI, Transparenzpflichten, Daten-Governance, menschliche Aufsicht, Genauigkeit und Robustheit |

Das Gesamtbild fordert KI-Herkunftsnachweise, Lizenzierung und
Verarbeitungstransparenz, nennt aber den AI Act nie. Kein KI-Governance-
Werkzeug ist auf der Landkarte.

### 5.4 eIDAS 2.0 (EU 2024/1183)

| | |
|---|---|
| **Warum anwendbar** | Die EUDI-Wallet ist als D-Stack-Basisdienst unter "Vertrauen" gelistet. Die EUDI-Wallet ist das zentrale Instrument von eIDAS 2.0 |
| **Wesentliche Anforderungen** | Elektronische Identifizierung, Vertrauensdienste, qualifizierte elektronische Signaturen, elektronische Siegel |

eIDAS wird auf der Webseite nie genannt, obwohl die EUDI-Wallet ein
gelisteter Basisdienst ist.

### 5.5 DSGVO (EU 2016/679)

| | |
|---|---|
| **Warum anwendbar** | Jedes System, das personenbezogene Daten verarbeitet, muss die DSGVO einhalten. Der D-Stack umfasst buergernahe Dienste (EUDI-Wallet, FIT-Connect, NOOTS) |
| **Wesentliche Anforderungen** | Datenschutz durch Technikgestaltung und datenschutzfreundliche Voreinstellungen, DSFA, Einwilligungsmanagement, Betroffenenrechte, Meldepflicht bei Datenschutzverletzungen |

Die DSGVO wird auf der Webseite nicht als Anforderung an den Technologie-Stack
referenziert. Keine Privacy-Enhancing-Technologies oder
Datenschutz-Werkzeuge sind auf der Landkarte.

### 5.6 EU-Interoperabilitatsverordnung (EU 2024/903)

| | |
|---|---|
| **Warum anwendbar** | Interoperabilitat ist eines der sechs Bewertungskriterien. Die Verordnung verlangt Interoperabilitatsbewertungen fur digitale Dienste des offentlichen Sektors |
| **Wesentliche Anforderungen** | Interoperabilitatsbewertungen, Konformitat mit dem Europaischen Interoperabilitatsrahmen (EIF), Praferenz fur offene Standards, Wiederverwendbarkeit |

Das Interoperabilitatskriterium des D-Stacks stimmt mit der Intention der
Verordnung uberein, aber weder die Verordnung noch der EIF werden referenziert.

### 5.7 EU Data Act (EU 2023/2854)

| | |
|---|---|
| **Warum anwendbar** | Das Gesamtbild diskutiert Datenaustausch, Datenraume und IoT-Datenflüsse |
| **Wesentliche Anforderungen** | Datenzugangs- und Nutzungsrechte, Datenteilungspflichten, Interoperabilitatsanforderungen fur Datenverarbeitungsdienste, Wechsel zwischen Anbietern |
| **Gultigkeit** | Seit September 2025 |

### 5.8 EU Data Governance Act (EU 2022/868)

| | |
|---|---|
| **Warum anwendbar** | DCAT und Datenkataloge sind auf der Landkarte. Das Gesamtbild diskutiert Datenfreigabe und Datenvermittler |
| **Wesentliche Anforderungen** | Bedingungen fur Weiterverwendung offentlicher Daten, Datenvermittlungsdienste, Datenaltruismus |

---

## 6. Deutsche Bundesgesetze -- anwendbar, aber nicht genannt

### 6.1 IT-Sicherheitsgesetz 2.0 / NIS2UmsuCG

| | |
|---|---|
| **Was es ist** | Nationale Umsetzung der NIS2 in deutsches Recht |
| **Warum relevant** | Erweitert BSI-Befugnisse, definiert KRITIS-Pflichten, schreibt Vorfallmeldung an das BSI vor |

### 6.2 Onlinezugangsgesetz 2.0 (OZG 2.0)

| | |
|---|---|
| **Was es ist** | Bundesgesetz zur Verpflichtung des digitalen Zugangs zu Verwaltungsleistungen |
| **Warum relevant** | Direkt relevant fur die Zugangs- und Oberflachenschichten des D-Stacks. FIT-Connect (gelisteter Basisdienst) ist ein OZG-Umsetzungswerkzeug |

### 6.3 E-Government-Gesetz (EGovG)

| | |
|---|---|
| **Was es ist** | Pflichten fur elektronische Verwaltung auf Bundesebene |
| **Warum relevant** | Fordert elektronischen Zugang zur Verwaltung, elektronische Aktenfuhrung, offene Daten |

### 6.4 Barrierefreiheitsstarkungsgesetz (BFSG) / BITV 2.0

| | |
|---|---|
| **Was es ist** | Barrierefreiheitsgesetz (BFSG) und seine IT-Durchfuhrungsverordnung (BITV 2.0) |
| **Warum relevant** | PDF/UA wird im Gesamtbild als barrierefreier Dokumentenformat-Standard genannt. Die Webseite selbst hat eine Barrierefreiheitserklarung. Aber weder BFSG, BITV 2.0, WCAG noch EN 301 549 (EU-ICT-Barrierefreiheitsstandard) werden als Stack-Anforderungen genannt |

**Lucke:** Barrierefreiheit wird anerkannt (PDF/UA), aber der regulatorische
Rahmen wird nicht referenziert. Keine Barrierefreiheits-Testwerkzeuge sind auf
der Landkarte.

### 6.5 Vergaberecht

| | |
|---|---|
| **Was es ist** | GWB §§97 ff., VgV, UVgO -- der Rechtsrahmen fur offentliche Beschaffung |
| **Warum relevant** | EVB-IT wird genannt, aber das zugrundeliegende Vergaberecht nicht. Die Prinzipien "Buy before Make" und "Made in EU First" mussen EU-Vergaberichtlinien und deutschem Vergaberecht entsprechen |

### 6.6 BSI-Kritisverordnung (BSI-KritisV)

| | |
|---|---|
| **Was es ist** | Verordnung zur Bestimmung kritischer Infrastruktursektoren und Schwellenwerte |
| **Warum relevant** | IT-Plattformen der Verwaltung, die wesentliche Funktionen erfullen, konnen als KRITIS eingestuft werden |

### 6.7 Registermodernisierungsgesetz (RegMoG)

| | |
|---|---|
| **Was es ist** | Gesetz zur Modernisierung der Verwaltungsregister |
| **Warum relevant** | NOOTS (gelisteter D-Stack-Basisdienst) ist eine direkte Umsetzung der RegMoG-Anforderungen |

---

## 7. Bewertungskriterien und ihr Compliance-Status

Die [Kriterien](https://deutschland-stack.gov.de/kriterien/)-Seite definiert
sechs Bewertungskriterien. Die Webseite stellt explizit fest, dass diese
**noch nicht verbindlich** sind:

> *"Die bestehenden Kriterien haben dabei aktuell leider keinen Detailgrad der
> für eine automatisierte Erhebung und Nutzung in Compliance- und
> Bewertungsprozessen genutzt werden kann. Sie dienen somit vorerst nur der
> Orientierung."*

Dies ist eine bedeutsame Feststellung: Die Kriterien sind **nur
Orientierung**, keine durchsetzbaren Compliance-Mechanismen.

| Kriterium | Beschreibung | Compliance-Lucke |
|---|---|---|
| **Digitale Souveranitat** | Wechselfahigkeit, Open Source, europaische Anbieter | Keine automatisierte Wechselfahigkeitsbewertung; keine Vendor-Lock-in-Erkennungswerkzeuge |
| **Interoperabilitat** | Offene Standards, API-Kompatibilitat, Datenportabilitat | Keine Interoperabilitats-Testwerkzeuge; EU-Interoperabilitatsverordnung nicht referenziert |
| **Zukunftsfahigkeit** | Skalierbarkeit, Wartbarkeit, aktive Entwicklung | Keine automatisierten Prufungen fur Projektgesundheit oder Nachhaltigkeitsmetriken |
| **Marktrelevanz** | Verbreitung, Community, Okosystem | Keine Marktanalysewerkzeuge |
| **Vertrauenswurdigkeit** | Sicherheit, Datenschutz, Zuverlassigkeit | BSI-Frameworks vorgeschrieben, aber keine Verifizierungswerkzeuge auf der Landkarte |
| **Nachhaltigkeit** | Ressourceneffizienz, Umweltauswirkungen | Keine Nachhaltigkeitsmetriken oder Berichtswerkzeuge |

---

## 8. Framework-ubergreifende Luckenzusammenfassung

Technologiebereiche, die von **mehreren Frameworks** gefordert werden und
**keine entsprechende Technologie** auf der Landkarte haben:

| Luckenbereich | Grundschutz | C5 | NIS2 | CRA | AI Act | eIDAS | Beispieltechnologien |
|---|---|---|---|---|---|---|---|
| **SIEM / Log-Management / Monitoring** | Ja | Ja | Ja | Ja | -- | -- | Wazuh, ELK/OpenSearch, Grafana, Prometheus |
| **IAM-Plattform / IdP** | Ja | Ja | Ja | Ja | -- | Ja | Keycloak, FreeIPA, Zitadel |
| **Schwachstellenscanning** | Ja | Ja | Ja | Ja | -- | -- | OpenVAS/Greenbone, Trivy, Grype |
| **Schlusselmanagement / Secrets** | Ja | Ja | Ja | Ja | -- | Ja | HashiCorp Vault, SOPS, Barbican |
| **Incident Response / SOAR** | Ja | Ja | Ja | Ja | -- | -- | TheHive, Cortex, Shuffle |
| **SBOM und Lieferkettensicherheit** | -- | -- | Ja | Ja | -- | -- | Syft, Grype, CycloneDX, SPDX |
| **Backup und Disaster Recovery** | Ja | Ja | Ja | -- | -- | -- | Velero, Restic, Bareos, BorgBackup |
| **Firewall / Netzsegmentierung** | Ja | Ja | Ja | -- | -- | -- | pfSense, OPNsense, Calico, Cilium |
| **IDS/IPS / Laufzeitsicherheit** | Ja | Ja | Ja | -- | -- | -- | Suricata, Falco, KubeArmor |
| **Richtliniendurchsetzung / Compliance-as-Code** | -- | Ja | -- | Ja | Ja | -- | OPA/Gatekeeper, Kyverno, Checkov |
| **SAST/DAST-Code-Scanning** | -- | Ja | -- | Ja | -- | -- | SonarQube, Semgrep, OWASP ZAP |
| **Build-Signierung / Herkunftsnachweis** | -- | -- | -- | Ja | -- | Ja | Sigstore/cosign, in-toto, Notary |
| **VPN** | Ja | -- | Ja | -- | -- | -- | WireGuard, OpenVPN, strongSwan |
| **WAF** | Ja | Ja | -- | -- | -- | -- | ModSecurity, Coraza |
| **Asset-Management / CMDB** | Ja | Ja | Ja | -- | -- | -- | NetBox, GLPI, Ralph |
| **GRC / Risikomanagement** | Ja | Ja | Ja | -- | Ja | -- | verinice, OpenRMF, Eramba |
| **KI-Governance / Modellregister** | -- | -- | -- | -- | Ja | -- | MLflow, DVC, ModelDB |
| **Datenschutz / Privacy-Werkzeuge** | -- | -- | -- | -- | -- | -- | Keine PETs, kein Einwilligungsmanagement, keine DSFA-Werkzeuge |
| **Barrierefreiheitstests** | -- | -- | -- | -- | -- | -- | axe, Pa11y, WAVE |

---

## 9. Prioritatsempfehlungen

### 9.1 Technologie-Erganzungen mit hochster Wirkung

Die 10 wirkungsstarksten Erganzungen zur Schliessung der meisten
Compliance-Lucken:

| Prioritat | Technologie | Adressierte Frameworks | Begruendung |
|---|---|---|---|
| 1 | **SIEM / Monitoring-Stack** (Wazuh + Prometheus + Grafana) | Grundschutz, C5, NIS2, CRA | Von allen 4 Sicherheitsframeworks gefordert. Keine Alternative auf der Landkarte. |
| 2 | **IAM-Plattform** (Keycloak) | Grundschutz, C5, NIS2, CRA, eIDAS | Authentifizierungsprotokolle vorhanden, aber kein Identity Provider. Keycloak ist Open Source, EU-verbreitet. |
| 3 | **Schwachstellenscanner** (Trivy + OpenVAS/Greenbone) | Grundschutz, C5, NIS2, CRA | Von allen 4 Sicherheitsframeworks gefordert. Greenbone ist ein deutsches Unternehmen. |
| 4 | **Schlusselmanagement** (HashiCorp Vault) | Grundschutz, C5, NIS2, CRA, eIDAS | Krypto-Agilitat vorgeschrieben, aber kein Key-Management vorhanden. |
| 5 | **Incident Response** (TheHive + Cortex) | Grundschutz, C5, NIS2, CRA | NIS2 fordert 24h-Vorfallmeldung. Kein Werkzeug vorhanden. |
| 6 | **SBOM-Werkzeuge** (Syft + Grype) | NIS2, CRA | Im Gesamtbild genannt. CRA macht SBOM ab 2027 gesetzlich verpflichtend. |
| 7 | **Backup-Losung** (Velero + Restic) | Grundschutz, C5, NIS2 | Schichtenmodell listet "Sicherung und Wiederherstellung" ohne Produkte. |
| 8 | **Firewall / Netzwerkrichtlinien** (Cilium oder OPNsense) | Grundschutz, C5, NIS2 | Transportprotokolle vorhanden, aber keine Netzwerksicherheitsdurchsetzung. |
| 9 | **IDS / Laufzeitsicherheit** (Falco + Suricata) | Grundschutz, C5, NIS2 | DER-Schicht ohne Produkte. Laufzeitsicherheit ist Zero-Trust-Grundlage. |
| 10 | **GRC-Plattform** (verinice) | Grundschutz, C5, NIS2, AI Act | verinice ist deutsch, speziell fur IT-Grundschutz-Compliance entwickelt. |

### 9.2 Lucken bei regulatorischen Verweisen

Die Webseite sollte diese Verordnungen referenzieren, um Bewusstsein und
Konformitat zu demonstrieren:

| Fehlender Verweis | Prioritat | Begruendung |
|---|---|---|
| **NIS2-Richtlinie** | Kritisch | Offentliche Verwaltung ist wesentliche Einrichtung. Vorfallmeldepflichten ab 2025. |
| **Cyber Resilience Act** | Kritisch | SBOM bereits vorgeschrieben; CRA macht es zum Gesetz. Schwachstellenmeldung ab Sep 2026 verpflichtend. |
| **EU AI Act** | Hoch | "Responsible AI" gefordert, aber Rechtsrahmen nicht genannt. |
| **eIDAS 2.0** | Hoch | EUDI-Wallet ist gelisteter Basisdienst, eIDAS wird nie erwahnt. |
| **DSGVO** | Hoch | Burgernahe Dienste verarbeiten personenbezogene Daten. |
| **OZG 2.0** | Hoch | FIT-Connect ist OZG-Werkzeug, OZG wird nicht referenziert. |
| **ITSiG 2.0 / NIS2UmsuCG** | Hoch | Nationale NIS2-Umsetzung. |
| **EU-Interoperabilitatsverordnung** | Mittel | Interoperabilitat ist Kernkriterium. |
| **BFSG / BITV 2.0** | Mittel | Barrierefreiheit anerkannt (PDF/UA), Rechtsrahmen fehlt. |
| **Data Act / DGA** | Mittel | Datenaustausch diskutiert, Datenregulierung nicht referenziert. |

### 9.3 Governance-Prozess-Lucken

| Lucke | Empfehlung |
|---|---|
| Kriterien sind unverbindlich ("nur Orientierung") | Maschinenlesbare, automatisierbare Compliance-Kriterien mit messbaren Schwellenwerten entwickeln |
| Kein Konformitatsbewertungsprozess | Formalen Bewertungsprozess fur Technologien, die in die Landkarte aufgenommen werden, etablieren |
| Kein Audit-Mechanismus | Regelmaessige Compliance-Prufzyklen definieren, die an BSI-Grundschutz-Auditanforderungen ausgerichtet sind |
| Verbindliche vs. fakultative Komponenten undefiniert | Klassifizierung veroffentlichen, welche Technologien verbindlich vs. fakultativ sind (gemaess MPK Nr. 205, Frist 31. Marz 2026) |
| Keine Schutzbedarf-Klassifizierung veroffentlicht | Schutzbedarfskategorien fur jeden Technologiebereich veroffentlichen |
