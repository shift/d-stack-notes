# Technologies Missing from the D-Stack Landscape

> This document lists technologies and standards that are **named on the
> [deutschland-stack.gov.de](https://deutschland-stack.gov.de/) website** but
> are **not yet present in the
> [landscape](https://technologie.deutschland-stack.gov.de/) CSV data**.
>
> It also lists technologies that are **not mentioned on the website at all**
> but are warranted given the stack's own stated goals, architecture principles,
> and layer model.
>
> Last reviewed against landscape data: March 2026

---

## 1. Named on the Website, Missing from the Landscape

These technologies appear in the
[Gesamtbild](https://deutschland-stack.gov.de/gesamtbild/) strategic text or
in the [layer model](https://deutschland-stack.gov.de/aufbau/) but have no
entry in the landscape CSV.

### 1.1 DevSecOps & APIs (Gesamtbild)

| Technology | Website context | Type |
|---|---|---|
| **MQTT** | Named as an exchange protocol alongside REST, gRPC, and GraphQL. | Protocol / Standard |
| **Git** | Named as the version control standard. | Tool / Standard |
| **SBOM (SPDX / CycloneDX)** | Named as required for software component listing. | Standard |
| **OWASP** | Named as a security guidance framework. | Framework / Guideline |
| **IaC (Infrastructure as Code)** | Named as a DevSecOps principle. No specific product named. | Principle |
| **PaC (Policy as Code)** | Named as a DevSecOps principle. No specific product named. | Principle |

### 1.2 Semantic Technologies & Real-Time Analytics (Gesamtbild)

| Technology | Website context | Type |
|---|---|---|
| **OWL** | Named alongside RDF for linked data and ontologies. | Standard |
| **SPARQL** | Named alongside RDF as the query language for semantic data. | Standard |
| **SKOS** | Named for knowledge organisation systems. | Standard |
| **ODF (Open Document Format)** | Named as a document format standard. | Standard |
| **PDF/UA** | Named as an accessible document format standard. | Standard |
| **SQL** | Named for relational data querying. Databases are on the landscape but SQL itself is not. | Standard |
| **ODBC** | Named as a database connectivity standard. | Standard |
| **JDBC** | Named as a database connectivity standard. | Standard |
| **Apache Kafka** | Explicitly named for streaming analytics. | Platform / Product |
| **ETL** | Named as a business intelligence mechanism. No specific product. | Concept |
| **OLAP** | Named as a business intelligence mechanism. No specific product. | Concept |
| **XOV** | Named for administrative data semantics and interoperability. | Standard family |
| **HL7** | Named as a healthcare data standard. | Standard |
| **SWIFT** | Named as a financial messaging standard. | Standard |

### 1.3 Virtualised Software-Based Infrastructure (Gesamtbild)

| Technology | Website context | Type |
|---|---|---|
| **NFV (Network Function Virtualisation)** | Named for decoupling network services from dedicated hardware. | Standard (ETSI) |

### 1.4 Managed Services & Cloud (Gesamtbild)

| Technology | Website context | Type |
|---|---|---|
| **OpenStack** | Named alongside DVC and SCS as cloud standards to follow. | Platform / Product |
| **Sovereign Cloud Stack (SCS)** | Named alongside DVC and OpenStack. | Standard / Platform |
| **EVB-IT** | Named as a German public IT procurement framework. | Governance / Legal |

### 1.5 IT Security (Gesamtbild)

| Technology | Website context | Type |
|---|---|---|
| **BSI IT-Grundschutz** | Named as a mandatory security baseline. | Framework |
| **BSI Technical Guidelines (TR)** | Named as mandatory compliance standards. | Framework |
| **C5 Catalogue** | Named as mandatory for cloud service security. | Framework |

### 1.6 Portfolio / Base Services (Gesamtbild)

| Technology | Website context | Type |
|---|---|---|
| **EUDI Wallet** | Listed under "Vertrauen" (trust) base service. | Product / Standard |
| **FIT-Connect** | Listed under "Datenaustausch" (data exchange) base service. | Product |
| **NOOTS** | Listed under "Datenaustausch" base service. | Product |
| **ePayBL / ZBDS** | Listed under "Bezahlen" (payment) base service. | Product |

---

## 2. Not Mentioned on the Website, but Warranted

These technologies are absent from both the landscape and the website text but
are warranted by the stack's own architecture principles (API-First, Zero-Trust,
DevSecOps Only, Made in EU First) and the declared layer model subcategories
(monitoring, logging, observability, runtime, compute, storage, etc.).

### 2.1 Observability & Monitoring

The layer model lists "Beobachtung (monitoring, observation)" and
"Protokollierung" (logging) under Managed Services. The Gesamtbild requires
"monitoring, logging, and observability mechanisms." No products are named
anywhere.

| Technology | Rationale |
|---|---|
| **OpenTelemetry** | CNCF standard for unified traces, metrics, and logs. |
| **Prometheus** | Time-series metrics and alerting (CNCF graduated). |
| **Grafana** | Metrics/log visualisation and dashboarding. |
| **Jaeger** | Distributed tracing for microservices (CNCF graduated). |
| **Fluentd / Fluent Bit** | Log collection and forwarding (CNCF graduated). |
| **ELK / OpenSearch** | Log analytics and full-text search. |

### 2.2 Infrastructure as Code

IaC is named as a principle but no tooling is listed.

| Technology | Rationale |
|---|---|
| **OpenTofu / Terraform** | Declarative infrastructure provisioning. OpenTofu is the open-source fork (Linux Foundation). |
| **Ansible** | Agentless configuration management. Widely used in German government IT. |
| **Helm** | Kubernetes package manager. Essential companion to K8s, which is already on the stack. |
| **Pulumi** | IaC using general-purpose programming languages. |

### 2.3 Container & Supply Chain Security

SBOM is named on the website, but the broader container supply chain is absent.

| Technology | Rationale |
|---|---|
| **OCI (Open Container Initiative)** | The standard underlying Docker images and K8s container runtimes. |
| **Sigstore / Cosign** | Container image signing and verification. |
| **containerd / CRI-O** | Container runtimes that Kubernetes depends on. |
| **Notary / TUF** | Secure software update framework (CNCF graduated). |

### 2.4 Identity, Access Management & Zero Trust

Zero-Trust is a declared architecture principle. The landscape has OAuth, OIDC,
Kerberos, JWT, and OTP, but deeper IAM and zero-trust tooling is missing.

| Technology | Rationale |
|---|---|
| **SAML 2.0** | Still dominant in federated government SSO (eIDAS, ELSTER). |
| **FIDO2 / WebAuthn** | Passwordless authentication. EU moving toward phishing-resistant MFA. |
| **SPIFFE / SPIRE** | Workload identity for zero-trust architectures (CNCF graduated). |
| **Keycloak** | Open-source IAM/SSO server. Widely deployed in European public-sector IT. |
| **X.509 / PKI** | Certificate infrastructure. RSA and ECIES are listed but not the cert framework. |

### 2.5 IoT Protocols (beyond MQTT)

MQTT is named on the website but the broader IoT protocol ecosystem is absent.

| Technology | Rationale |
|---|---|
| **AMQP 1.0** | ISO/IEC 19464 enterprise message queuing standard. |
| **CoAP (RFC 7252)** | REST-like protocol for constrained IoT devices. |
| **LwM2M (OMA)** | Device management for IoT sensor fleets in public infrastructure. |

### 2.6 Data Streaming & Event Processing (beyond Kafka)

Kafka is named on the website but the broader streaming ecosystem is absent.

| Technology | Rationale |
|---|---|
| **Apache Flink** | Stateful stream processing for real-time analytics. |
| **Apache Pulsar** | Multi-tenant, geo-replicated messaging and streaming. |
| **NATS** | Lightweight cloud-native messaging (CNCF incubating). |

### 2.7 Databases -- Time-Series, Search & Cache

The Gesamtbild acknowledges need for vector, graph, document, and
object-oriented storage standards. Time-series, search, and caching are absent.

| Technology | Rationale |
|---|---|
| **TimescaleDB / InfluxDB** | Time-series databases for IoT, metrics, and audit logs. |
| **Elasticsearch / OpenSearch** | Full-text search and analytics engine. |
| **Redis / Valkey** | In-memory data store / cache. Valkey is the open-source fork. |
| **etcd** | Distributed key-value store. Kubernetes itself depends on it. |

### 2.8 Edge Computing

| Technology | Rationale |
|---|---|
| **KubeEdge** | CNCF project extending K8s to edge nodes. |
| **K3s** | Lightweight Kubernetes for edge and IoT environments. |
| **EdgeX Foundry** | Open-source IoT edge platform (Linux Foundation). |

### 2.9 European Sovereignty & Governance Frameworks

| Technology | Rationale |
|---|---|
| **Gaia-X** | European data sovereignty framework. Germany co-leads this initiative. |
| **IDSA (International Data Spaces)** | Data sovereignty architecture with German government backing. |
| **Open Policy Agent (OPA)** | CNCF graduated policy engine. Aligns with Policy-as-Code aspiration. |

### 2.10 Endpoint Security & Operating Systems

The landscape lists Android and iOS as mobile operating systems under Zugang >
Native Apps. It lists no desktop or server operating systems and no endpoint
security technologies at all. The security subcategory covers only
cryptographic primitives and auth protocols.

This is a significant gap. The stack lists Kubernetes, Rancher, Docker Swarm,
OKD, Nomad, and multiple container orchestration tools -- all of which run on
Linux. Rancher (listed under Plattform > Integration) is a Kubernetes cluster
management platform from SUSE, a Linux company, but the underlying OS is not
acknowledged. The declared Zero-Trust architecture principle fundamentally
depends on endpoint posture assessment, which requires both OS-level and
endpoint security tooling.

| Technology | Rationale |
|---|---|
| **Linux** | The foundational server and cloud OS. Every container orchestration tool on the landscape (Kubernetes, Rancher, Docker Swarm, OKD, Nomad) runs on Linux. SUSE (Rancher's parent) produces SLE Micro for immutable container hosts. The stack cannot credibly omit the OS that underpins its entire platform layer. |
| **Desktop OS policy** | No desktop OS is listed (Windows, macOS, Linux desktop). Government workstations need a reference. |
| **EDR (Endpoint Detection & Response)** | No endpoint protection tooling is listed. Essential for Zero-Trust posture. |
| **MDM (Mobile Device Management)** | Android and iOS are listed but no device management for securing and configuring them. |
| **Secure Boot / TPM** | Hardware-rooted trust for endpoint integrity. Aligns with Zero-Trust and BSI IT-Grundschutz requirements. |
| **Disk Encryption (LUKS / dm-crypt)** | Full-disk encryption for servers and workstations. Complements the listed AES. |

### 2.11 Device & Fleet Management

The landscape has no tooling for managing the lifecycle of desktops, laptops,
or servers. This covers patch management, configuration enforcement, OS
provisioning, compliance scanning, and automated fleet operations.

The layer model on the website explicitly lists subcategories that should cover
this -- "Betriebsumgebung" (operating environment), "Administration",
"Distribution", "Sicherung und Wiederherstellung" (backup and recovery) -- but
none have any technologies assigned.

This is a critical operational gap:

- **BSI IT-Grundschutz** (mandated by the Gesamtbild) explicitly requires
  patch management processes.
- The **Managed Services Only** architecture principle demands professional
  operations -- patching is the most fundamental operational task.
- The EU **NIS2 directive** requires demonstrable patch and vulnerability
  management for essential and important entities, which includes public
  administration.
- **SUSE Manager** (from the same company as Rancher, which is already on the
  landscape) is a device management and patching platform for Linux fleets
  that would fit naturally.

| Technology | Rationale |
|---|---|
| **Patch management platform** | No tool for automated OS and application patching across fleets. Examples: SUSE Manager, Uyuni (open-source SUSE Manager upstream), Spacewalk, Canonical Landscape. Government fleets of thousands of machines cannot be patched manually. |
| **Configuration management** | Ansible is in our IaC gaps list (section 2.2) but it is equally important here -- it is the primary tool for enforcing consistent configuration and rolling out patches across mixed fleets of desktops, laptops, and servers. Also: Puppet, Chef, Salt. |
| **Systems management platform** | No centralised management for mixed device fleets. Examples: SUSE Manager, Foreman/Katello, Microsoft SCCM/Intune. These platforms combine patching, provisioning, inventory, and compliance in a single pane. |
| **OS provisioning & image management** | No tooling for building, testing, and deploying OS images to bare metal or VMs. Examples: Foreman, MAAS, Packer, cloud-init, Ignition (for immutable OSes like SLE Micro, Fedora CoreOS). |
| **Compliance scanning (host-level)** | No tools for verifying that endpoints meet security baselines. OpenSCAP directly implements BSI and CIS benchmarks. The stack mandates BSI IT-Grundschutz but provides no tooling to verify compliance against it. |
| **Vulnerability scanning** | No host vulnerability scanner. Examples: OpenVAS/Greenbone, Trivy (also covers containers). Required by NIS2 and BSI IT-Grundschutz. |
| **Backup & recovery** | The layer model lists "Sicherung und Wiederherstellung" but no products are assigned. Examples: Bareos, BorgBackup, Restic, Velero (for Kubernetes). |

### 2.12 Other Notable Absences

| Technology | Rationale |
|---|---|
| **SSH / SFTP** | FTPS is listed but not SSH-based secure shell or file transfer. |
| **WireGuard** | Modern VPN protocol (Linux kernel native). IPSec is listed but WireGuard is increasingly preferred. |
| **Matrix Protocol** | Decentralised, E2E-encrypted messaging. Already used by the Bundeswehr (BwMessenger) and French government (Tchap). |
| **WebAssembly (Wasm)** | W3C portable sandboxed execution standard. Browser engines are listed but not Wasm. |
| **WebRTC** | Real-time browser communication for video conferencing and citizen services. |
| **HTML** | The fundamental web markup language. CSS is listed but HTML is not. |
| **DNS-over-HTTPS / DNS-over-TLS** | Encrypted DNS variants. DNS is on the landscape but encrypted forms are not. |
| **S/MIME** | Email signing/encryption. Complements the listed SMTPS. |
