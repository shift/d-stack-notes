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

### 2.12 Testframeworks

Die Landkarte listet **Selenium** (Browser-Automatisierung) und nichts
weiteres zum Thema Testen. Das Architekturprinzip DevSecOps Only fordert
explizit kontinuierliches Testen als Teil der Delivery-Pipelines. Mehrere
Community-Issues (#475, #496) haben diese Lucke unabhangig voneinander
identifiziert.

Ohne Test-Werkzeuge kann der Stack nicht beanspruchen, DevSecOps zu sein --
er ist bestenfalls DevSec.

| Technologie | Begruendung |
|---|---|
| **JUnit / TestNG** | Unit-Testing fur die JVM. Die grundlegendste Testebene. Jede CI-Pipeline auf der Landkarte (Jenkins, GitLab CI, GitHub Actions) wird erwartet, Unit-Tests auszufuhren, aber der Stack benennt kein Unit-Test-Framework. |
| **Testcontainers** | Integrationstests mit realen Abhangigkeiten (Datenbanken, Message Broker) in Einweg-Containern. Erganzt direkt den Container-Orchestrierungs-Fokus des Stacks. |
| **Playwright** | Cross-Browser-E2E-Tests von Microsoft. Neuer und leistungsfahiger als das gelistete Selenium. Community-Issues #475 und #496 fordern es spezifisch an. |
| **k6** | Last- und Performance-Tests (Grafana Labs, Open Source). Keinerlei Performance-Test-Werkzeuge existieren auf der Landkarte. Community-Issues #475 und #496 fordern es spezifisch an. |
| **Chaos Mesh** | Chaos Engineering fur Kubernetes (CNCF incubating). Testet Resilienz durch Einspeisung von Fehlern in laufende Cluster. Community-Issue #475 fordert es spezifisch an. |
| **pytest** | Das dominierende Python-Testframework. Python ist in der Verwaltung fur Data Science, KI/ML und Automatisierung weit verbreitet. |
| **SonarQube / Semgrep** | Statische Analyse und Codequalitat. In Abschnitt 3 (Compliance) unter SAST/DAST gelistet, aber ebenso relevant als Testinfrastruktur. |

### 2.13 Virtualisierung / Hypervisoren

Die Landkarte umfasst Container-Orchestrierung (Kubernetes, Docker Swarm,
OKD, Nomad, Rancher), aber die darunter liegende Virtualisierungsschicht
fehlt vollstandig. Container laufen in nahezu jedem Produktions-Deployment
auf virtuellen Maschinen. Das Gesamtbild nennt NFV (Network Function
Virtualisation), aber keine Hypervisoren.

Issue #229 (ALASCA-FOCIS, 8 Upvotes) dokumentiert diese Lucke grundlich:
Die IaaS-Schicht -- in der VMs provisioniert und verwaltet werden -- hat
keine Reprasentation auf der Landkarte.

| Technologie | Begruendung |
|---|---|
| **KVM / QEMU** | Der im Linux-Kernel integrierte Hypervisor. KVM ist die Virtualisierungs-Engine unter OpenStack, Proxmox und den meisten europaischen souveranen Cloud-Angeboten. KVM ist fur die Virtualisierung, was Linux fur Container ist -- das unsichtbare Fundament, das der Stack nicht benennen will. |
| **Proxmox VE** | Open-Source-Virtualisierungsmanagement-Plattform auf Basis von KVM/QEMU und LXC. Europaisches Unternehmen (Proxmox Server Solutions GmbH, Wien). Weit verbreitet in deutscher kommunaler IT und an Universitaten. Community-Issue #229 benennt es spezifisch. |
| **libvirt** | Die Standard-Management-API fur KVM, QEMU, Xen und LXC. Wird von praktisch jedem Virtualisierungsmanagement-Werkzeug unter Linux genutzt. |
| **Xen** | Alternativer Open-Source-Hypervisor (Linux Foundation). Verwendet in AWS (Nitro ist Xen-abgeleitet) und einigen europaischen Cloud-Anbietern. |

### 2.14 Container- / OCI-Registries

Die Landkarte enthalt Container-Orchestrierung, Container-Laufzeiten sind in
unserem Abschnitt 2.3, und SBOM-/Lieferkettensignierung wird diskutiert --
aber es gibt keine Container-Registry. Eine Registry ist der Ort, an dem
Container-Images gespeichert, gescannt, signiert und verteilt werden. Ohne
sie hat die Lieferkette kein Lager.

Das IT-Referat Munchen (Issue #328) hat diese Lucke unabhangig identifiziert.

| Technologie | Begruendung |
|---|---|
| **Harbor** | CNCF graduated Container-Registry mit integriertem Schwachstellenscanning (Trivy), Image-Signierung, Replikation und RBAC. Die funktional vollstandigste Open-Source-Registry. Community-Issue #229 benennt sie spezifisch. |
| **GitLab Container Registry** | Integriert mit GitLab (bereits auf der Landkarte als CI/CD-Werkzeug). Keine zusatzliche Infrastruktur fur Teams, die GitLab bereits nutzen. |
| **Zot** | Leichtgewichtige OCI-native Registry (Linux Foundation). Minimaler Footprint, geeignet fur Edge- und Air-Gapped-Umgebungen. |
| **Docker Hub / registry** | Die OCI-Referenz-Registry-Implementierung. Wahrend Docker Hub ein gehosteter Dienst ist, kann die Open-Source-`registry` selbst betrieben werden. |

### 2.15 Projektmanagement

Die Landkarte enthalt kein Projektmanagement-Werkzeug. IT-Teams der
offentlichen Verwaltung mussen Arbeit planen, verfolgen und berichten --
dies ist eine grundlegende betriebliche Fahigkeit.

Issue #428 (Cloudogu) hebt das nahende Ende der Atlassian-Data-Center-
On-Premises-Lizenzen als Souveranitatsdruck hervor: Viele Behorden hangen
derzeit von Jira/Confluence ab und brauchen Open-Source-Alternativen.

| Technologie | Begruendung |
|---|---|
| **OpenProject** | Open-Source-Projektmanagement, entwickelt in Deutschland (OpenProject GmbH, Berlin). Gantt-Diagramme, agile Boards, Zeiterfassung, BIM-Integration. Bereits bei mehreren Bundes- und Landesbehorden im Einsatz. |
| **Redmine** | Ausgereiftes Open-Source-Projektmanagement mit Issue-Tracking, Wiki und Zeiterfassung. Langjahrige Erfolgsbilanz im europaischen offentlichen Sektor. |
| **Taiga** | Open-Source agiles Projektmanagement (Kanban/Scrum). |
| **Plane** | Moderne Open-Source-Projektmanagement-Alternative. |

### 2.16 Zertifikatsmanagement

Die Landkarte listet kryptografische Algorithmen (RSA, ECIES, AES) und
Transportsicherheit (TLS), aber kein Werkzeug fur den Zertifikats-
Lebenszyklus: Bereitstellung, Erneuerung, Widerruf und Rotation von
TLS-Zertifikaten und PKI-Infrastruktur.

Mehrere Community-Issues (#475, #496) identifizieren diese Lucke. Das
eigene Kryptoagilitats-Prinzip des Stacks (Vorbereitung auf
Post-Quanten-Kryptographie) macht automatisiertes Zertifikatsmanagement
noch kritischer -- manuelle Zertifikatsrotation im grossen Massstab wahrend
einer Krypto-Transition ist nicht machbar.

| Technologie | Begruendung |
|---|---|
| **cert-manager** | Kubernetes-natives Zertifikatsmanagement (CNCF graduated). Automatisiert Bereitstellung und Erneuerung von TLS-Zertifikaten von Let's Encrypt, Vault, Venafi oder internen CAs. Community-Issues #475 und #496 fordern es spezifisch an. |
| **step-ca** | Open-Source-Online-Zertifizierungsstelle von Smallstep. Leichtgewichtige interne PKI fur Zero-Trust-Architekturen. Stellt ACME-, SSH- und X.509-Zertifikate aus. |
| **CFSSL** | Cloudflares Open-Source-PKI-Toolkit. JSON-basierte CA fur programmatische Zertifikatsausstellung. |
| **Boulder** | Die CA-Software, die Let's Encrypt betreibt. Kann fur interne ACME-Infrastruktur selbst gehostet werden. |

### 2.17 Verteilter Speicher

Die Landkarte enthalt Datenbanken (PostgreSQL, MySQL, MongoDB usw.), aber
keine verteilten Speichersysteme. Kubernetes Persistent Volumes, OpenStack
Block- und Objektspeicher sowie Backup-Systeme hangen alle von einer
Speicherschicht ab, die vollstandig fehlt.

| Technologie | Begruendung |
|---|---|
| **Ceph** | Die dominierende Open-Source-Plattform fur verteilten Speicher (Block, Objekt und Datei). Grundlage von OpenStack (Cinder/Swift) und Kubernetes (Rook-Ceph). Community-Issue #229 benennt es spezifisch. Wenn der Stack Kubernetes anerkennt und OpenStack/SCS anstrebt, hangt er implizit von Ceph ab, weigert sich aber, es zu benennen. |
| **Garage** | S3-kompatibler verteilter Objektspeicher, der von Grund auf fur geo-verteilte Deployments konzipiert wurde. Anders als Systeme, bei denen Replikation nachtraglich angebaut wurde, geht Garages Architektur davon aus, dass Knoten uber Standorte mit variabler Latenz verteilt sind. Leichtgewichtig, eigenstandig und geeignet fur souveranen Multi-Site-Speicher ohne Abhangigkeit von einem einzelnen Rechenzentrum. |
| **MinIO** | Hochperformanter S3-kompatibler Objektspeicher. Weit verbreitet fur Kubernetes-nativen Speicher und Data-Lake-Backends. |
| **Longhorn** | CNCF incubating verteilter Blockspeicher fur Kubernetes. Leichtgewichtige Alternative zu Ceph fur kleinere K8s-Cluster. |
| **SeaweedFS** | Verteiltes Dateisystem und Objektspeicher, optimiert fur grosse Mengen kleiner Dateien. |

### 2.18 Barrierefreiheits-Testwerkzeuge

Das Gesamtbild nennt PDF/UA als Barrierefreiheitsstandard. Die Webseite
selbst hat eine Erklarung zur Barrierefreiheit mit Verweis auf BITV 2.0
und EN 301 549. Das BFSG (Barrierefreiheitsstarkungsgesetz) tritt am 28.
Juni 2025 in Kraft und erweitert die Barrierefreiheitsanforderungen auf
digitale Produkte und Dienstleistungen.

Trotz alledem enthalt die Landkarte keine Barrierefreiheits-Testwerkzeuge.
Barrierefreiheit vorzuschreiben, ohne die Mittel zu ihrer Uberprufung
bereitzustellen, ist ein ungedecktes Mandat.

Issue #475 identifiziert diese Lucke. Unsere Compliance-Analyse
(`COMPLIANCE-ANFORDERUNGEN.md` Abschnitt 6.4) stellt fest, dass BFSG/BITV
2.0 anwendbare Vorschriften ohne entsprechende Technologie auf der
Landkarte sind.

| Technologie | Begruendung |
|---|---|
| **axe-core** | Die am weitesten verbreitete Barrierefreiheits-Test-Engine (Deque Systems). Lauft in Browsern und CI-Pipelines. Testet gegen WCAG 2.1/2.2 und EN 301 549. |
| **Pa11y** | Open-Source automatisierte Barrierefreiheitstests. CLI- und CI-Integration fur WCAG-Compliance-Prufung. |
| **Lighthouse** | Googles Web-Auditing-Werkzeug. Enthalt Barrierefreiheits-Scoring basierend auf axe-core. In Chrome DevTools integriert. |
| **WAVE** | Web Accessibility Evaluation Tool. Browser-Erweiterung und API fur manuelle und automatisierte Tests. |
| **PDF Accessibility Checker (PAC)** | Testet PDF-Dokumente gegen PDF/UA (ISO 14289). Unerlasslich angesichts der expliziten Nennung von PDF/UA im Gesamtbild. |

### 2.19 Weitere bemerkenswerte Abwesenheiten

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
| **Forgejo** | Leichtgewichtige Git-Forge ([forgejo.org](https://forgejo.org/)), Community-Fork von Gitea unter Codeberg e.V. (deutscher gemeinnutziger Verein). Die Landkarte listet GitLab als CI/CD-Werkzeug, aber GitLab ist bekannt ressourcenhungrig -- eine vollstandige Instanz benotigt mehrere Gigabyte RAM und erhebliche CPU selbst im Leerlauf. Fur kleine bis mittelgrosse Teams, was die meisten behordlichen IT-Einheiten beschreibt, bietet Forgejo Git-Hosting, Issue-Tracking, CI (uber Forgejo Actions, kompatibel mit GitHub-Actions-Workflows) und Paket-Registries bei einem Bruchteil des Ressourcenbedarfs. Codeberg selbst lauft auf Forgejo und hostet einen grossen Teil der deutschen Open-Source-Arbeit. Das Prinzip "Made in EU First" begunstigt es: Forgejo wird von einem deutschen gemeinnuetzigen Verein geleitet, wahrend GitLab Inc. ein US-Unternehmen ist. |

### 2.20 Plattform-Engineering / Interne Entwicklerportale

Der Stack listet Kubernetes, CI/CD-Werkzeuge (Jenkins, GitLab, GitHub
Actions) und Container-Orchestrierung -- aber nichts fur die
Plattform-Engineering-Schicht, die zwischen Infrastruktur und
Anwendungsentwicklern liegt.

In einer "Managed Services Only"-Architektur (das eigene erklarte Prinzip
des Stacks) sollten Entwickler nicht Kubernetes, Helm, Terraform,
Monitoring und Secrets-Management von Hand zusammenstecken. Sie sollten
Self-Service-Abstraktionen uber eine Internal Developer Platform (IDP)
konsumieren. Dies ist die betriebliche Umsetzung des Managed-Services-
Prinzips -- ohne sie erfindet jedes Team denselben Klebstoff neu, und der
Stack bleibt ein Katalog statt einer nutzbaren Plattform.

Community-Issue #475 argumentiert, dass das Auflisten von Technologien ohne
Deployment-Kontext ein falsches Gefuhl der Einsatzbereitschaft erzeugt.
Cloudogu (#428) schlagt "Golden Path"-Referenzarchitekturen vor. Beide
beschreiben den Bedarf an Plattform-Engineering, ohne den Begriff zu
verwenden.

| Technologie | Begruendung |
|---|---|
| **Backstage** | Entwicklerportal von Spotify (CNCF incubating). Service-Katalog, Software-Templates, TechDocs und ein Plugin-Okosystem. Die fuhrende Open-Source-IDP. Bietet das "Single Pane of Glass" zum Entdecken, Erstellen und Verwalten von Diensten. |
| **Crossplane** | Kubernetes-native Infrastrukturabstraktion (CNCF incubating). Ermoglicht Plattformteams die Definition von Self-Service-APIs fur Cloud-Ressourcen (Datenbanken, Speicher, Queues), die Entwickler uber Standard-Kubernetes-Manifeste konsumieren. Entkoppelt "was ich brauche" von "wie es provisioniert wird." |
| **Kratix** | Platform-as-a-Product-Framework. Ermoglicht Plattformteams die Definition und das Angebot komponierbarer "Promises" (Self-Service-Fahigkeiten) an Entwicklungsteams. |
| **Argo CD / Flux** | GitOps Continuous Delivery fur Kubernetes (beide CNCF graduated/incubating). Der Auslieferungsmechanismus fur plattformverwaltete Deployments. Munchner IT-Referat (#319) benennt Argo CD und Flux spezifisch. |
| **Kustomize** | Kubernetes-natives Konfigurationsmanagement. Vorlagenfreie Anpassung von Manifesten. Munchner IT-Referat (#319) benennt es spezifisch neben Helm. |
| **Score** | Open-Source-Workload-Spezifikation (Humanitec). Entwicklerzentrierter Deskriptor, der plattformspezifische Details abstrahiert und Portabilitat uber Umgebungen hinweg ermoglicht. |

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
