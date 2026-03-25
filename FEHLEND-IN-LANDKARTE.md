# Fehlende Technologien in der D-Stack-Landkarte

> Dieses Dokument listet Technologien und Standards auf, die auf der
> **[deutschland-stack.gov.de](https://deutschland-stack.gov.de/) Webseite
> genannt werden**, aber **noch nicht in den
> [Landkarten](https://technologie.deutschland-stack.gov.de/)-CSV-Daten
> enthalten sind**.
>
> Zusatzlich werden Technologien aufgefuhrt, die **auf der Webseite nicht
> erwahnt werden**, aber angesichts der erklarten Ziele, Architekturprinzipien
> und des Schichtenmodells des Stacks begruendet sind.
>
> Letzter Abgleich mit Landkarten-Daten: Marz 2026

---

## 1. Auf der Webseite genannt, in der Landkarte fehlend

Diese Technologien erscheinen im
[Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) oder im
[Schichtenmodell](https://deutschland-stack.gov.de/aufbau/), haben aber keinen
Eintrag in den Landkarten-CSV-Daten.

### 1.1 DevSecOps und APIs (Gesamtbild)

| Technologie | Kontext auf der Webseite | Typ |
|---|---|---|
| **MQTT** | Als Austauschprotokoll neben REST, gRPC und GraphQL genannt. | Protokoll / Standard |
| **Git** | Als Standard fur Versionskontrolle genannt. | Werkzeug / Standard |
| **SBOM (SPDX / CycloneDX)** | Als erforderlich fur die Auflistung von Softwarekomponenten genannt. | Standard |
| **OWASP** | Als Sicherheitsleitfaden genannt. | Framework / Richtlinie |
| **IaC (Infrastructure as Code)** | Als DevSecOps-Prinzip genannt. Kein konkretes Produkt benannt. | Prinzip |
| **PaC (Policy as Code)** | Als DevSecOps-Prinzip genannt. Kein konkretes Produkt benannt. | Prinzip |

### 1.2 Semantische Technologien und Echtzeitanalytik (Gesamtbild)

| Technologie | Kontext auf der Webseite | Typ |
|---|---|---|
| **OWL** | Neben RDF fur Linked Data und Ontologien genannt. | Standard |
| **SPARQL** | Neben RDF als Abfragesprache fur semantische Daten genannt. | Standard |
| **SKOS** | Fur Wissensorganisationssysteme genannt. | Standard |
| **ODF (Open Document Format)** | Als Dokumentenformat-Standard genannt. | Standard |
| **PDF/UA** | Als barrierefreier Dokumentenformat-Standard genannt. | Standard |
| **SQL** | Fur relationale Datenabfragen genannt. Datenbanken sind auf der Landkarte, SQL selbst nicht. | Standard |
| **ODBC** | Als Datenbank-Konnektivitatsstandard genannt. | Standard |
| **JDBC** | Als Datenbank-Konnektivitatsstandard genannt. | Standard |
| **Apache Kafka** | Explizit fur Streaming-Analytik genannt. | Plattform / Produkt |
| **ETL** | Als Business-Intelligence-Mechanismus genannt. Kein konkretes Produkt. | Konzept |
| **OLAP** | Als Business-Intelligence-Mechanismus genannt. Kein konkretes Produkt. | Konzept |
| **XOV** | Fur Verwaltungsdatenstandards und semantische Interoperabilitat genannt. | Standardfamilie |
| **HL7** | Als Gesundheitsdatenstandard genannt. | Standard |
| **SWIFT** | Als Finanznachrichtenstandard genannt. | Standard |

### 1.3 Virtualisierte softwarebasierte Infrastruktur (Gesamtbild)

| Technologie | Kontext auf der Webseite | Typ |
|---|---|---|
| **NFV (Network Function Virtualisation)** | Fur die Entkopplung von Netzdiensten von dedizierter Hardware genannt. | Standard (ETSI) |

### 1.4 Managed Services und Cloud (Gesamtbild)

| Technologie | Kontext auf der Webseite | Typ |
|---|---|---|
| **OpenStack** | Neben DVC und SCS als einzuhaltender Cloud-Standard genannt. | Plattform / Produkt |
| **Sovereign Cloud Stack (SCS)** | Neben DVC und OpenStack genannt. | Standard / Plattform |
| **EVB-IT** | Als Beschaffungsrahmen fur IT der offentlichen Verwaltung genannt. | Governance / Recht |

### 1.5 IT-Sicherheit (Gesamtbild)

| Technologie | Kontext auf der Webseite | Typ |
|---|---|---|
| **BSI IT-Grundschutz** | Als verbindliche Sicherheitsbasislinie genannt. | Framework |
| **BSI Technische Richtlinien (TR)** | Als verbindliche Compliance-Standards genannt. | Framework |
| **C5-Katalog** | Als verbindlich fur Cloud-Dienste-Sicherheit genannt. | Framework |

### 1.6 Portfolio / Basisdienste (Gesamtbild)

| Technologie | Kontext auf der Webseite | Typ |
|---|---|---|
| **EUDI-Wallet** | Unter dem Basisdienst "Vertrauen" aufgefuhrt. | Produkt / Standard |
| **FIT-Connect** | Unter dem Basisdienst "Datenaustausch" aufgefuhrt. | Produkt |
| **NOOTS** | Unter dem Basisdienst "Datenaustausch" aufgefuhrt. | Produkt |
| **ePayBL / ZBDS** | Unter dem Basisdienst "Bezahlen" aufgefuhrt. | Produkt |

---

## 2. Auf der Webseite nicht erwahnt, aber begruendet

Diese Technologien fehlen sowohl in der Landkarte als auch im Webseiten-Text,
sind aber durch die Architekturprinzipien des Stacks (API-First, Zero-Trust,
DevSecOps Only, Made in EU First) und die erklarten Schichtenmodell-
Unterkategorien (Monitoring, Logging, Observability, Laufzeit, Berechnung,
Speicher usw.) begruendet.

### 2.1 Beobachtbarkeit und Monitoring

Das Schichtenmodell listet "Beobachtung (Monitoring, Observation)" und
"Protokollierung" (Logging) unter Managed Services. Das Gesamtbild fordert
"Monitoring-, Logging- und Observability-Mechanismen." Nirgendwo werden
konkrete Produkte genannt.

| Technologie | Begruendung |
|---|---|
| **OpenTelemetry** | CNCF-Standard fur einheitliche Traces, Metriken und Logs. |
| **Prometheus** | Zeitreihen-Metriken und Alerting (CNCF graduated). |
| **Grafana** | Visualisierung und Dashboarding fur Metriken und Logs. |
| **Jaeger** | Verteiltes Tracing fur Microservices (CNCF graduated). |
| **Fluentd / Fluent Bit** | Log-Sammlung und -Weiterleitung (CNCF graduated). |
| **ELK / OpenSearch** | Log-Analytik und Volltextsuche. |

### 2.2 Infrastructure as Code

IaC wird als Prinzip genannt, aber kein konkretes Werkzeug ist aufgefuhrt.

| Technologie | Begruendung |
|---|---|
| **OpenTofu / Terraform** | Deklarative Infrastruktur-Provisionierung. OpenTofu ist der Open-Source-Fork (Linux Foundation). |
| **Ansible** | Agentenloses Konfigurationsmanagement. In der deutschen Verwaltungs-IT weit verbreitet. |
| **Helm** | Kubernetes-Paketmanager. Wesentlicher Begleiter zu K8s, das bereits auf dem Stack ist. |
| **Pulumi** | IaC mit universellen Programmiersprachen. |

### 2.3 Container- und Lieferkettensicherheit

SBOM wird auf der Webseite genannt, aber die breitere Container-Lieferkette fehlt.

| Technologie | Begruendung |
|---|---|
| **OCI (Open Container Initiative)** | Der Standard, auf dem Docker-Images und K8s-Container-Laufzeiten basieren. |
| **Sigstore / Cosign** | Signierung und Verifizierung von Container-Images. |
| **containerd / CRI-O** | Container-Laufzeiten, von denen Kubernetes abhangt. |
| **Notary / TUF** | Sicheres Software-Update-Framework (CNCF graduated). |

### 2.4 Identitat, Zugriffsmanagement und Zero Trust

Zero-Trust ist ein erklartes Architekturprinzip. Die Landkarte enthalt OAuth,
OIDC, Kerberos, JWT und OTP, aber tiefergehendes IAM- und Zero-Trust-Werkzeug
fehlt.

| Technologie | Begruendung |
|---|---|
| **SAML 2.0** | Weiterhin dominant im foderierten Behorden-SSO (eIDAS, ELSTER). |
| **FIDO2 / WebAuthn** | Passwortlose Authentifizierung. EU bewegt sich in Richtung Phishing-resistenter MFA. |
| **SPIFFE / SPIRE** | Workload-Identitat fur Zero-Trust-Architekturen (CNCF graduated). |
| **Keycloak** | Open-Source-IAM/SSO-Server. In der europaischen offentlichen Verwaltung weit verbreitet. |
| **X.509 / PKI** | Zertifikatsinfrastruktur. RSA und ECIES sind gelistet, aber nicht das Zertifikats-Framework. |

### 2.5 IoT-Protokolle (uber MQTT hinaus)

MQTT wird auf der Webseite genannt, aber das breitere IoT-Protokoll-Okosystem fehlt.

| Technologie | Begruendung |
|---|---|
| **AMQP 1.0** | ISO/IEC 19464 Enterprise-Message-Queuing-Standard. |
| **CoAP (RFC 7252)** | REST-ahnliches Protokoll fur ressourcenbeschrankte IoT-Gerate. |
| **LwM2M (OMA)** | Gerateverwaltung fur IoT-Sensorflotten in offentlicher Infrastruktur. |

### 2.6 Daten-Streaming und Ereignisverarbeitung (uber Kafka hinaus)

Kafka wird auf der Webseite genannt, aber das breitere Streaming-Okosystem fehlt.

| Technologie | Begruendung |
|---|---|
| **Apache Flink** | Zustandsbehaftete Stream-Verarbeitung fur Echtzeitanalytik. |
| **Apache Pulsar** | Mandantenfahiges, geo-repliziertes Messaging und Streaming. |
| **NATS** | Leichtgewichtiges Cloud-natives Messaging-System (CNCF incubating). |

### 2.7 Datenbanken -- Zeitreihen, Suche und Cache

Das Gesamtbild erkennt den Bedarf an Standards fur Vektor-, Graphen-,
Dokumenten- und objektorientierte Datenhaltung an. Zeitreihen-, Such- und
Caching-Datenbanken fehlen.

| Technologie | Begruendung |
|---|---|
| **TimescaleDB / InfluxDB** | Zeitreihendatenbanken fur IoT, Metriken und Prufprotokolle. |
| **Elasticsearch / OpenSearch** | Volltextsuche und Analytik-Engine. |
| **Redis / Valkey** | In-Memory-Datenspeicher / Cache. Valkey ist der Open-Source-Fork. |
| **etcd** | Verteilter Key-Value-Speicher. Kubernetes selbst basiert darauf. |

### 2.8 Edge Computing

| Technologie | Begruendung |
|---|---|
| **KubeEdge** | CNCF-Projekt zur Erweiterung von K8s auf Edge-Knoten. |
| **K3s** | Leichtgewichtige Kubernetes-Distribution fur Edge- und IoT-Umgebungen. |
| **EdgeX Foundry** | Open-Source-IoT-Edge-Plattform (Linux Foundation). |

### 2.9 Europaische Souveranitat und Governance-Frameworks

| Technologie | Begruendung |
|---|---|
| **Gaia-X** | Europaisches Datensouveranitats-Framework. Deutschland ist Mitinitiator. |
| **IDSA (International Data Spaces)** | Datensouveranitats-Architektur mit Unterstutzung der Bundesregierung. |
| **Open Policy Agent (OPA)** | CNCF graduated Policy-Engine. Passt zum Policy-as-Code-Ziel. |

### 2.10 Endpunktsicherheit und Betriebssysteme

Die Landkarte listet Android und iOS als mobile Betriebssysteme unter Zugang >
Native Apps. Es sind keine Desktop- oder Server-Betriebssysteme und keinerlei
Endpunktsicherheitstechnologien aufgefuhrt. Die Sicherheitsunterkategorie
umfasst ausschliesslich kryptografische Grundbausteine und
Authentifizierungsprotokolle.

Dies ist eine erhebliche Lucke. Der Stack listet Kubernetes, Rancher, Docker
Swarm, OKD, Nomad und mehrere Container-Orchestrierungswerkzeuge -- die alle
auf Linux laufen. Rancher (unter Plattform > Integration gelistet) ist eine
Kubernetes-Cluster-Management-Plattform von SUSE, einem Linux-Unternehmen,
aber das zugrunde liegende Betriebssystem wird nicht anerkannt. Das erklarte
Zero-Trust-Architekturprinzip hangt grundlegend von der Endpunkt-
Zustandsbewertung ab, die sowohl Betriebssystem- als auch
Endpunktsicherheitswerkzeuge erfordert.

| Technologie | Begruendung |
|---|---|
| **Linux** | Das grundlegende Server- und Cloud-Betriebssystem. Jedes Container-Orchestrierungswerkzeug auf der Landkarte (Kubernetes, Rancher, Docker Swarm, OKD, Nomad) lauft auf Linux. SUSE (Ranchers Mutterkonzern) produziert SLE Micro fur unveranderliche Container-Hosts. Der Stack kann das Betriebssystem, das seine gesamte Plattformschicht tragt, nicht glaubwurdig auslassen. |
| **Desktop-Betriebssystem-Richtlinie** | Kein Desktop-OS ist gelistet (Windows, macOS, Linux-Desktop). Behorden-Arbeitsplatze brauchen eine Referenz. |
| **EDR (Endpoint Detection & Response)** | Kein Endpunktschutz-Werkzeug ist gelistet. Wesentlich fur Zero-Trust-Zustandsbewertung. |
| **MDM (Mobile Device Management)** | Android und iOS sind gelistet, aber keine Gerateverwaltung fur deren Absicherung und Konfiguration. |
| **Secure Boot / TPM** | Hardware-verankertes Vertrauen fur Endpunkt-Integritat. Passt zu Zero-Trust und BSI-IT-Grundschutz-Anforderungen. |
| **Festplattenverschlusselung (LUKS / dm-crypt)** | Vollverschlusselung fur Server und Arbeitsplatze. Erganzt das gelistete AES. |

### 2.11 Gerate- und Flottenmanagement

Die Landkarte enthalt kein Werkzeug fur das Lebenszyklusmanagement von
Desktops, Laptops oder Servern. Dies umfasst Patch-Management,
Konfigurationsdurchsetzung, Betriebssystem-Provisionierung,
Compliance-Scanning und automatisierten Flottenbetrieb.

Das Schichtenmodell auf der Webseite listet explizit Unterkategorien, die dies
abdecken sollten -- "Betriebsumgebung", "Administration", "Distribution",
"Sicherung und Wiederherstellung" -- aber keiner davon sind Technologien
zugeordnet.

Dies ist eine kritische betriebliche Lucke:

- **BSI IT-Grundschutz** (im Gesamtbild vorgeschrieben) fordert explizit
  Patch-Management-Prozesse.
- Das Architekturprinzip **Managed Services Only** verlangt professionellen
  Betrieb -- Patching ist die grundlegendste betriebliche Aufgabe.
- Die EU-**NIS2-Richtlinie** verlangt nachweisbares Patch- und
  Schwachstellenmanagement fur wesentliche und wichtige Einrichtungen,
  einschliesslich der offentlichen Verwaltung.
- **SUSE Manager** (vom selben Unternehmen wie Rancher, das bereits auf der
  Landkarte ist) ist eine Gerateverwaltungs- und Patching-Plattform fur
  Linux-Flotten, die naturlich passen wurde.

| Technologie | Begruendung |
|---|---|
| **Patch-Management-Plattform** | Kein Werkzeug fur automatisiertes OS- und Anwendungspatching uber Flotten hinweg. Beispiele: SUSE Manager, Uyuni (Open-Source-Upstream von SUSE Manager), Spacewalk, Canonical Landscape. Behordenflotten mit Tausenden von Rechnern konnen nicht manuell gepatcht werden. |
| **Konfigurationsmanagement** | Ansible ist in unserer IaC-Luckenliste (Abschnitt 2.2), aber ebenso wichtig hier -- es ist das primare Werkzeug fur die Durchsetzung konsistenter Konfiguration und das Ausrollen von Patches uber gemischte Flotten von Desktops, Laptops und Servern. Auch: Puppet, Chef, Salt. |
| **Systemmanagement-Plattform** | Keine zentralisierte Verwaltung fur gemischte Gerateflotten. Beispiele: SUSE Manager, Foreman/Katello, Microsoft SCCM/Intune. Diese Plattformen vereinen Patching, Provisionierung, Inventar und Compliance in einer einzigen Oberflache. |
| **Betriebssystem-Provisionierung und Image-Management** | Kein Werkzeug fur das Erstellen, Testen und Bereitstellen von OS-Images auf Bare Metal oder VMs. Beispiele: Foreman, MAAS, Packer, cloud-init, Ignition (fur unveranderliche Betriebssysteme wie SLE Micro, Fedora CoreOS). |
| **Compliance-Scanning (Host-Ebene)** | Keine Werkzeuge zur Uberprufung, ob Endpunkte Sicherheitsbaselines erfullen. OpenSCAP implementiert direkt BSI- und CIS-Benchmarks. Der Stack schreibt BSI IT-Grundschutz vor, bietet aber kein Werkzeug zur Uberprufung der Einhaltung. |
| **Schwachstellenscanning** | Kein Host-Schwachstellenscanner. Beispiele: OpenVAS/Greenbone, Trivy (deckt auch Container ab). Gefordert durch NIS2 und BSI IT-Grundschutz. |
| **Sicherung und Wiederherstellung** | Das Schichtenmodell listet "Sicherung und Wiederherstellung", aber es sind keine Produkte zugeordnet. Beispiele: Bareos, BorgBackup, Restic, Velero (fur Kubernetes). |

### 2.12 Weitere bemerkenswerte Abwesenheiten

| Technologie | Begruendung |
|---|---|
| **SSH / SFTP** | FTPS ist gelistet, aber nicht SSH-basierter Dateizugriff oder Secure Shell. |
| **WireGuard** | Modernes VPN-Protokoll (Linux-Kernel-nativ). IPSec ist gelistet, aber WireGuard wird zunehmend bevorzugt. |
| **Matrix-Protokoll** | Dezentrales, Ende-zu-Ende-verschlusseltes Messaging. Bereits von der Bundeswehr (BwMessenger) und der franzosischen Regierung (Tchap) genutzt. |
| **WebAssembly (Wasm)** | W3C-Standard fur portable, sandboxed Ausfuhrung. Browser-Engines sind gelistet, aber nicht Wasm. |
| **WebRTC** | Echtzeit-Browser-Kommunikation fur Videokonferenzen und Burgerdienste. |
| **HTML** | Die grundlegende Web-Auszeichnungssprache. CSS ist gelistet, aber HTML nicht. |
| **DNS-over-HTTPS / DNS-over-TLS** | Verschlusselte DNS-Varianten. DNS ist auf der Landkarte, verschlusselte Formen nicht. |
| **S/MIME** | E-Mail-Signierung/-Verschlusselung. Erganzt das gelistete SMTPS. |

---

## 3. Compliance-Framework-Luckenanalyse

Das Gesamtbild schreibt die Einhaltung von **BSI IT-Grundschutz**, **BSI
Technischen Richtlinien**, dem **BSI-C5-Katalog** (fur Cloud-Dienste) vor und
verweist auf die breitere EU-Regulierungslandschaft. Der Stack unterliegt
zudem der **EU-NIS2-Richtlinie** (die offentliche Verwaltung ist eine
wesentliche Einrichtung) und dem **EU Cyber Resilience Act** (fur jede auf den
EU-Markt gebrachte Software).

Dieser Abschnitt gleicht die von jedem Framework geforderten technischen
Kontrollbereiche mit den derzeit auf der Landkarte vorhandenen Technologien ab.

### 3.1 Was die Landkarte bereits abdeckt

| Landkarten-Bereich | Teilweise erfuellte Frameworks |
|---|---|
| Verschlusselungsalgorithmen (AES, RSA, ECIES, SHA, ML-KEM) | Alle 4 -- kryptografische Anforderungen |
| Authentifizierungsprotokolle (OAuth, OIDC, JWT, Kerberos, OTP) | Alle 4 -- Authentifizierungsprotokollschicht |
| Transportsicherheit (TLS, IPSec, QUIC) | Alle 4 -- verschlusselte Kommunikation |
| Netzwerkprotokolle (DNS, BGP, OSPF, IPv6) | Grundschutz NET, NIS2 Netzwerksicherheit |
| Container-Orchestrierung (Kubernetes, Docker Swarm usw.) | C5 Cloud-Architektur, Grundschutz SYS |
| Datenbanken (PostgreSQL, MySQL, MongoDB usw.) | Grundschutz APP, C5 Datenmanagement |
| CI/CD (Jenkins, GitLab, GitHub Actions usw.) | C5 Entwicklungssicherheit, CRA sichere Entwicklung |
| Messaging-Sicherheit (MLS) | NIS2 sichere Kommunikation (teilweise) |
| Konnektivitat (WiFi, Ethernet, Bluetooth, Mobilfunk) | Grundschutz NET, INF |

Protokolle und Algorithmen allein erfullen diese Frameworks jedoch nicht. Jedes
erfordert **operatives Werkzeug**, das die Kontrollen implementiert,
durchsetzt, uberwacht und auditiert. Dieses Werkzeug fehlt nahezu vollstandig.

### 3.2 BSI IT-Grundschutz-Kompendium

Das Grundschutz-Kompendium ist in Baustein-Schichten (Bausteine) gegliedert.
Die folgenden Schichten haben **keine entsprechende Technologie** auf der
Landkarte:

| Baustein-Schicht | Bereich | Was fehlt |
|---|---|---|
| **OPS** (Betrieb) | Patch-Management, Schwachstellenmanagement, Logging, Monitoring, Cloud-Nutzung | Kein SIEM, keine Schwachstellenscanner, kein Patch-Management, kein Konfigurationsmanagement |
| **DER** (Detektion und Reaktion) | Angriffserkennung, Incident Response, Forensik, Auditierung | Kein IDS/IPS, kein SOAR, keine Forensik-Werkzeuge |
| **SYS** (IT-Systeme) | Server, Clients, Mobilgerate, Virtualisierung, IoT-Gerate | Keine OS-Hartungswerkzeuge, kein MDM, keine Hypervisoren, kein Endpunktschutz |
| **NET** (Netze) | Firewalls, VPN, WLAN-Management, Netzsegmentierung | Transportprotokolle gelistet, aber keine Firewalls, keine VPN-Losungen, kein Netzwerk-Monitoring |
| **CON** (Konzepte) | Datensicherung, Schlusselmanagement, sicheres Loschen | Verschlusselungsalgorithmen gelistet, aber keine Backup-Werkzeuge, kein Key-Management (Vault), kein DLP |
| **IND** (Industrielle IT) | ICS/SCADA, OT-Sicherheit | Vollstandig abwesend |
| **INF** (Infrastruktur) | Physische Zutrittskontrolle, Rechenzentrumsverwaltung | Vollstandig abwesend |
| **APP** (Anwendungen) | Webanwendungssicherheit, Verzeichnisdienste, E-Mail-Sicherheit | Datenbanken abgedeckt, aber keine WAF, kein LDAP/Verzeichnisdienst, kein E-Mail-Security-Gateway |

### 3.3 BSI-C5-Cloud-Katalog

Der C5:2020-Katalog definiert 17 Kontrollbereiche fur Cloud-Anbieter. Lucken
gegenuber der Landkarte:

| C5-Bereich | Was fehlt |
|---|---|
| **IDM** (Identitats- und Zugriffsmanagement) | Authentifizierungsprotokolle vorhanden (OAuth, OIDC), aber keine IAM-Plattform (Keycloak, FreeIPA) oder Privileged Access Management (PAM) |
| **CRY** (Kryptographie und Schlusselmanagement) | Verschlusselungsalgorithmen vorhanden, aber kein Key-Management-Dienst (HashiCorp Vault, Barbican) oder HSM-Integration |
| **LOG** (Protokollierung und Monitoring) | Vollstandig fehlend. Keine zentrale Logging-, Alerting- oder Monitoring-Plattform |
| **SIM** (Sicherheitsvorfallmanagement) | Vollstandig fehlend. Kein SIEM oder Incident-Response-Plattform |
| **BCM** (Business-Continuity-Management) | Vollstandig fehlend. Keine Backup-, Disaster-Recovery- oder Failover-Werkzeuge |
| **AM** (Asset-Management) | Vollstandig fehlend. Keine CMDB oder Asset-Inventur (NetBox, GLPI) |
| **PRD** (Beschaffung und Entwicklung) | CI/CD-Werkzeuge vorhanden, aber keine SAST/DAST-Sicherheitsscanner (SonarQube, Semgrep, OWASP ZAP) |
| **SP** (Sicherheitsrichtlinien) | Keine Policy-as-Code-Werkzeuge (OPA, Kyverno, Gatekeeper) |
| **DEV** (Cloud-Entwicklungssicherheit) | Container-Orchestrierung vorhanden, aber keine Container-Laufzeitsicherheit (Falco, KubeArmor) oder Image-Scanning (Trivy) |
| **PI** (Portabilitat und Interoperabilitat) | Keine Datenmigrationstools oder Portabilitatsstandards (OCI in Abschnitt 2.3 aufgefuhrt) |

### 3.4 EU-NIS2-Richtlinie (Anforderungen aus Artikel 21)

NIS2 gilt fur die offentliche Verwaltung als wesentliche Einrichtung.
Artikel 21 schreibt Risikomanagement-Massnahmen vor, darunter:

| NIS2-Anforderung | Was fehlt |
|---|---|
| **Vorfallbehandlung** (24h/72h/30d-Meldung) | Kein SIEM, kein SOAR, kein Incident-Ticketing (TheHive, PagerDuty) |
| **Business Continuity und Krisenmanagement** | Keine Backup-Werkzeuge, keine Disaster-Recovery-Orchestrierung, kein HA-Clustering |
| **Lieferkettensicherheit** | Keine SBOM-Werkzeuge (Syft, CycloneDX), kein Dependency-Scanning (Dependabot, Renovate) |
| **Schwachstellenbehandlung und -offenlegung** | Keine Schwachstellenscanner, kein Patch-Management, kein CVE-Tracking |
| **Cybersicherheits-Risikobewertung** | Keine GRC-Plattform, keine Penetrationstest-Werkzeuge, keine Audit-Werkzeuge |
| **MFA / kontinuierliche Authentifizierung** | OTP gelistet, aber keine MFA-Plattform; kein Mechanismus fur kontinuierliche Authentifizierung |
| **Gesicherte Sprach-/Video-/Textkommunikation** | MLS fur Messaging gelistet; keine sichere Video-/Sprachplattform (Jitsi, Matrix/Element) |
| **Cyberhygiene und Schulung** | Keine Plattformen fur Sicherheitsbewusstsein oder Schulung |

### 3.5 EU Cyber Resilience Act (Anforderungen aus Anhang I)

Der CRA gilt fur Softwareprodukte, die auf den EU-Markt gebracht werden.
Wesentliche Cybersicherheitsanforderungen umfassen:

| CRA-Anforderung | Was fehlt |
|---|---|
| **SBOM (Software Bill of Materials)** | Keine SBOM-Generatoren (Syft, CycloneDX, SPDX-Tools). Im Gesamtbild genannt, aber nicht auf der Landkarte |
| **Schwachstellenbehandlung ohne Verzogerung** | Kein Schwachstellenscanning, kein CVE-Tracking, kein automatisiertes Patching |
| **Sicherheitsereignis-Protokollierung und -Uberwachung** | Kein Audit-Logging, kein SIEM, kein Observability-Stack |
| **Software-Update-Mechanismus** | Keine OTA-Update-Infrastruktur, keine Update-Signierungsinfrastruktur |
| **Build-Signierung und Herkunftsnachweis** | Kein Sigstore/cosign, kein in-toto, kein Notary. CI/CD vorhanden, aber keine Lieferketten-Attestierung |
| **Sichere Standardkonfiguration** | Keine Hartungswerkzeuge, keine Config-as-Code-Durchsetzung |
| **Laufzeit-Exploit-Abschwachung** | Kein SELinux, AppArmor, gVisor, seccomp-Werkzeug auf der Landkarte |
| **Sicheres Loschen von Daten** | Keine Werkzeuge fur sicheres Loschen oder Krypto-Shredding |
| **Konformitatsbewertung** | Keine Compliance-Dashboards oder Dokumentationsplattformen |

### 3.6 Framework-ubergreifende Luckenzusammenfassung

Die folgenden Technologiebereiche werden von **mehreren Frameworks** gefordert
und haben **keine entsprechende Technologie** auf der Landkarte. Geordnet nach
Anzahl der Frameworks, die sie erfordern:

| Luckenbereich | Grundschutz | C5 | NIS2 | CRA | Beispieltechnologien |
|---|---|---|---|---|---|
| **SIEM / Log-Management / Monitoring** | Ja | Ja | Ja | Ja | Wazuh, ELK/OpenSearch, Grafana, Prometheus, Graylog |
| **IAM-Plattform / IdP** | Ja | Ja | Ja | Ja | Keycloak, FreeIPA, Zitadel, Authentik |
| **Schwachstellenscanning** | Ja | Ja | Ja | Ja | OpenVAS/Greenbone, Trivy, Grype, Nuclei |
| **Schlusselmanagement / Secrets** | Ja | Ja | Ja | Ja | HashiCorp Vault, SOPS, Barbican |
| **Incident Response / SOAR** | Ja | Ja | Ja | Ja | TheHive, Cortex, Shuffle |
| **SBOM und Lieferkettensicherheit** | -- | -- | Ja | Ja | Syft, Grype, CycloneDX, SPDX, Dependabot, Renovate |
| **Backup und Disaster Recovery** | Ja | Ja | Ja | -- | Velero, Restic, Bareos, BorgBackup |
| **Firewall / Netzsegmentierung** | Ja | Ja | Ja | -- | pfSense, OPNsense, Calico, Cilium, nftables |
| **IDS/IPS / Laufzeitsicherheit** | Ja | Ja | Ja | -- | Suricata, Falco, KubeArmor, Snort |
| **Richtliniendurchsetzung / Compliance-as-Code** | -- | Ja | -- | Ja | OPA/Gatekeeper, Kyverno, Checkov |
| **SAST/DAST-Code-Sicherheitsscanning** | -- | Ja | -- | Ja | SonarQube, Semgrep, OWASP ZAP, Bandit |
| **Build-Signierung / Herkunftsnachweis** | -- | -- | -- | Ja | Sigstore/cosign, in-toto, Notary |
| **VPN** | Ja | -- | Ja | -- | WireGuard, OpenVPN, strongSwan |
| **WAF (Web Application Firewall)** | Ja | Ja | -- | -- | ModSecurity, Coraza |
| **Asset-Management / CMDB** | Ja | Ja | Ja | -- | NetBox, GLPI, Ralph |
| **GRC / Risikomanagement** | Ja | Ja | Ja | -- | OpenRMF, Eramba, verinice (deutsches GRC-Tool fur IT-Grundschutz) |

### 3.7 Prioritatsempfehlungen

Die wirkungsstarksten Erganzungen zur Schliessung der meisten Compliance-Lucken
uber alle vier Frameworks hinweg:

1. **SIEM / Monitoring-Stack** (z.B. Wazuh + Prometheus + Grafana) -- alle 4 Frameworks
2. **IAM-Plattform** (z.B. Keycloak) -- alle 4 Frameworks
3. **Schwachstellenscanner** (z.B. Trivy, OpenVAS/Greenbone) -- alle 4 Frameworks
4. **Schlusselmanagement** (z.B. HashiCorp Vault) -- alle 4 Frameworks
5. **Incident-Response-Plattform** (z.B. TheHive) -- alle 4 Frameworks
6. **SBOM-Werkzeuge** (z.B. Syft + Grype) -- NIS2 + CRA, auch im Gesamtbild genannt
7. **Backup-Losung** (z.B. Velero fur K8s, Restic allgemein) -- 3 Frameworks
8. **Firewall / Netzwerkrichtlinien** (z.B. Cilium oder OPNsense) -- 3 Frameworks
9. **IDS / Laufzeitsicherheit** (z.B. Falco + Suricata) -- 3 Frameworks
10. **GRC-Plattform** (z.B. verinice fur IT-Grundschutz) -- 3 Frameworks
