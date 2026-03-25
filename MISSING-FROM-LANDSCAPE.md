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

### 2.12 Testing Frameworks

The landscape lists **Selenium** (browser automation) and nothing else for
testing. The DevSecOps Only architecture principle explicitly requires
continuous testing as part of delivery pipelines. Multiple community issues
(#475, #496) independently identified this gap.

Without testing tooling the stack cannot claim to be DevSecOps -- it is at
best DevSec.

| Technology | Rationale |
|---|---|
| **JUnit / TestNG** | Unit testing for the JVM. The most fundamental testing layer. Every CI pipeline on the landscape (Jenkins, GitLab CI, GitHub Actions) is expected to run unit tests, but the stack names no unit testing framework. |
| **Testcontainers** | Integration testing with real dependencies (databases, message brokers) in disposable containers. Directly complements the stack's container orchestration focus. |
| **Playwright** | Cross-browser E2E testing from Microsoft. Newer and more capable than the listed Selenium. Community issues #475 and #496 specifically request it. |
| **k6** | Load and performance testing (Grafana Labs, open source). No performance testing tooling exists on the landscape at all. Community issues #475 and #496 specifically request it. |
| **Chaos Mesh** | Chaos engineering for Kubernetes (CNCF incubating). Tests resilience by injecting failures into running clusters. Community issue #475 specifically requests it. |
| **pytest** | The dominant Python testing framework. Python is widely used in government data science, AI/ML, and automation. |
| **SonarQube / Semgrep** | Static analysis and code quality. Listed in Section 3 (compliance) under SAST/DAST but equally relevant here as testing infrastructure. |

### 2.13 Virtualisation / Hypervisors

The landscape covers container orchestration (Kubernetes, Docker Swarm, OKD,
Nomad, Rancher) but the virtualisation layer beneath it is entirely absent.
Containers run on virtual machines in nearly every production deployment.
The Gesamtbild names NFV (Network Function Virtualisation) but no
hypervisors.

Issue #229 (ALASCA-FOCIS, 8 upvotes) documents this gap thoroughly: the
IaaS layer -- where VMs are provisioned and managed -- has no representation
on the landscape.

| Technology | Rationale |
|---|---|
| **KVM / QEMU** | The Linux kernel's built-in hypervisor. KVM is the virtualisation engine under OpenStack, Proxmox, and most European sovereign cloud offerings. It is to virtualisation what Linux is to containers -- the invisible foundation the stack refuses to name. |
| **Proxmox VE** | Open-source virtualisation management platform built on KVM/QEMU and LXC. European company (Proxmox Server Solutions GmbH, Vienna). Widely deployed in German municipal IT and universities. Community issue #229 specifically names it. |
| **libvirt** | The standard management API for KVM, QEMU, Xen, and LXC. Used by virtually every virtualisation management tool on Linux. |
| **Xen** | Alternative open-source hypervisor (Linux Foundation). Used in AWS (Nitro is Xen-derived) and some European cloud providers. |

### 2.14 Container / OCI Registries

The landscape includes container orchestration, container runtimes are in
our Section 2.3, and SBOM/supply-chain signing is discussed -- but there is
no container registry. A registry is where container images are stored,
scanned, signed, and distributed. Without one, the supply chain has no
warehouse.

IT-Referat München (issue #328) independently identified this gap.

| Technology | Rationale |
|---|---|
| **Harbor** | CNCF graduated container registry with built-in vulnerability scanning (Trivy), image signing, replication, and RBAC. The most feature-complete open-source registry. Community issue #229 specifically names it. |
| **GitLab Container Registry** | Integrated with GitLab (already on the landscape as a CI/CD tool). Zero additional infrastructure for teams already using GitLab. |
| **Zot** | Lightweight OCI-native registry (Linux Foundation). Minimal footprint, suitable for edge and air-gapped environments. |
| **Docker Hub / registry** | The reference OCI registry implementation. While Docker Hub is a hosted service, the open-source `registry` can be self-hosted. |

### 2.15 Project Management

The landscape contains no project management tooling. Government IT teams
need to plan, track, and report on work -- this is a fundamental operational
capability.

Issue #428 (Cloudogu) highlights the approaching end of Atlassian Data
Center on-premises licences as a sovereignty pressure point: many government
agencies currently depend on Jira/Confluence and need open-source
alternatives.

| Technology | Rationale |
|---|---|
| **OpenProject** | Open-source project management built in Germany (OpenProject GmbH, Berlin). Gantt charts, agile boards, time tracking, BIM integration. Already used by several German federal and state agencies. |
| **Redmine** | Mature open-source project management with issue tracking, wiki, and time tracking. Long track record in European public sector. |
| **Taiga** | Open-source agile project management (Kanban/Scrum). |
| **Plane** | Modern open-source project management alternative. |

### 2.16 Certificate Management

The landscape lists cryptographic algorithms (RSA, ECIES, AES) and transport
security (TLS) but has no tooling for the certificate lifecycle:
provisioning, renewal, revocation, and rotation of TLS certificates and PKI
infrastructure.

Multiple community issues (#475, #496) identify this gap. The stack's own
crypto-agility principle (preparing for post-quantum cryptography) makes
automated certificate management even more critical -- manual cert rotation
at scale during a crypto transition is not feasible.

| Technology | Rationale |
|---|---|
| **cert-manager** | Kubernetes-native certificate management (CNCF graduated). Automates provisioning and renewal of TLS certificates from Let's Encrypt, Vault, Venafi, or internal CAs. Community issues #475 and #496 specifically request it. |
| **step-ca** | Open-source online Certificate Authority from Smallstep. Lightweight internal PKI for zero-trust architectures. Issues ACME, SSH, and X.509 certificates. |
| **CFSSL** | Cloudflare's open-source PKI toolkit. JSON-based CA suitable for programmatic cert issuance. |
| **Boulder** | The CA software that powers Let's Encrypt. Can be self-hosted for internal ACME infrastructure. |

### 2.17 Distributed Storage

The landscape includes databases (PostgreSQL, MySQL, MongoDB, etc.) but no
distributed storage systems. Kubernetes persistent volumes, OpenStack block
and object storage, and backup systems all depend on a storage layer that
is entirely absent.

| Technology | Rationale |
|---|---|
| **Ceph** | The dominant open-source distributed storage platform (block, object, and file). Underlies OpenStack (Cinder/Swift) and Kubernetes (Rook-Ceph). Community issue #229 specifically names it. If the stack acknowledges Kubernetes and aspires to OpenStack/SCS, it implicitly depends on Ceph but refuses to name it. |
| **Garage** | S3-compatible distributed object storage designed from the ground up for geo-distributed deployments. Unlike systems where replication is bolted on after the fact, Garage's architecture assumes nodes are spread across sites with variable latency. Lightweight, self-contained, and suitable for sovereign multi-site storage without depending on a single data centre. |
| **MinIO** | High-performance S3-compatible object storage. Widely used for Kubernetes-native storage and data lake backends. |
| **Longhorn** | CNCF incubating distributed block storage for Kubernetes. Lightweight alternative to Ceph for smaller K8s clusters. |
| **SeaweedFS** | Distributed file system and object store optimised for high volume small files. |

### 2.18 Accessibility Testing Tools

The Gesamtbild names PDF/UA as an accessibility standard. The website itself
has an accessibility statement (Erklärung zur Barrierefreiheit) referencing
BITV 2.0 and EN 301 549. The BFSG (Barrierefreiheitsstärkungsgesetz) takes
effect on 28 June 2025, extending accessibility requirements to digital
products and services.

Despite all this, the landscape contains no accessibility testing tooling.
Mandating accessibility without providing the means to verify it is an
unfunded mandate.

Issue #475 identifies this gap. Our compliance analysis
(`COMPLIANCE-REQUIREMENTS.md` Section 6.4) notes that BFSG/BITV 2.0 are
applicable regulations with no corresponding technology on the landscape.

| Technology | Rationale |
|---|---|
| **axe-core** | The most widely used accessibility testing engine (Deque Systems). Runs in browsers and CI pipelines. Tests against WCAG 2.1/2.2 and EN 301 549. |
| **Pa11y** | Open-source automated accessibility testing. CLI and CI integration for WCAG compliance checking. |
| **Lighthouse** | Google's web auditing tool. Includes accessibility scoring based on axe-core. Built into Chrome DevTools. |
| **WAVE** | Web Accessibility Evaluation Tool. Browser extension and API for manual and automated testing. |
| **PDF Accessibility Checker (PAC)** | Tests PDF documents against PDF/UA (ISO 14289). Essential given the Gesamtbild's explicit mention of PDF/UA. |

### 2.19 Other Notable Absences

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
| **Forgejo** | Lightweight Git forge ([forgejo.org](https://forgejo.org/)), community fork of Gitea under Codeberg e.V. (German nonprofit). The landscape lists GitLab as a CI/CD tool, but GitLab is notoriously resource-heavy -- a full instance demands multiple gigabytes of RAM and significant CPU even at idle. For small to mid-size teams, which describes most government IT units, Forgejo provides Git hosting, issue tracking, CI (via Forgejo Actions, compatible with GitHub Actions workflows), and package registries at a fraction of the resource cost. Codeberg itself runs on Forgejo and hosts a large portion of German open-source work. The "Made in EU First" principle favours it: Forgejo is governed by a German nonprofit, whereas GitLab Inc. is a US corporation. |

### 2.20 Platform Engineering / Internal Developer Portals

The stack lists Kubernetes, CI/CD tools (Jenkins, GitLab, GitHub Actions),
and container orchestration -- but nothing for the platform engineering
layer that sits between infrastructure and application developers.

In a "Managed Services Only" architecture (the stack's own declared
principle), developers should not be wiring together Kubernetes, Helm,
Terraform, monitoring, and secrets management by hand. They should be
consuming self-service abstractions through an Internal Developer Platform
(IDP). This is the operational translation of the Managed Services
principle -- without it, every team reinvents the same glue, and the stack
remains a catalogue rather than a usable platform.

Community issue #475 argues that listing technologies without deployment
context creates a false sense of readiness. Cloudogu (#428) proposes
"Golden Path" reference architectures. Both are describing the need for
platform engineering without using the term.

| Technology | Rationale |
|---|---|
| **Backstage** | Developer portal from Spotify (CNCF incubating). Service catalogue, software templates, TechDocs, and a plugin ecosystem. The leading open-source IDP. Provides the "single pane of glass" for discovering, creating, and managing services. |
| **Crossplane** | Kubernetes-native infrastructure abstraction (CNCF incubating). Lets platform teams define self-service APIs for cloud resources (databases, storage, queues) that developers consume via standard Kubernetes manifests. Decouples "what I need" from "how it's provisioned." |
| **Kratix** | Platform-as-a-product framework. Enables platform teams to define and offer composable "Promises" (self-service capabilities) to development teams. |
| **Argo CD / Flux** | GitOps continuous delivery for Kubernetes (both CNCF graduated/incubating). The delivery mechanism for platform-managed deployments. Munich IT-Referat (#319) specifically names Argo CD and Flux. |
| **Kustomize** | Kubernetes-native configuration management. Template-free customisation of manifests. Munich IT-Referat (#319) specifically names it alongside Helm. |
| **Score** | Open-source workload specification (Humanitec). Developer-centric descriptor that abstracts away platform-specific details, enabling portability across environments. |

---

## 3. Compliance Framework Gap Analysis

The Gesamtbild mandates compliance with **BSI IT-Grundschutz**, **BSI
Technical Guidelines**, the **BSI C5 catalogue** (for cloud services), and
references the broader EU regulatory landscape. The stack also falls under the
**EU NIS2 Directive** (public administration is an essential entity) and the
**EU Cyber Resilience Act** (for any software products placed on the EU
market).

This section cross-references the technical control domains required by each
framework against the technologies currently on the landscape.

### 3.1 What the Landscape Already Covers

| Landscape area | Frameworks partially satisfied |
|---|---|
| Encryption algorithms (AES, RSA, ECIES, SHA, ML-KEM) | All 4 -- cryptographic requirements |
| Auth protocols (OAuth, OIDC, JWT, Kerberos, OTP) | All 4 -- authentication protocol layer |
| Transport security (TLS, IPSec, QUIC) | All 4 -- encrypted communications |
| Network protocols (DNS, BGP, OSPF, IPv6) | Grundschutz NET, NIS2 network security |
| Container orchestration (Kubernetes, Docker Swarm, etc.) | C5 cloud architecture, Grundschutz SYS |
| Databases (PostgreSQL, MySQL, MongoDB, etc.) | Grundschutz APP, C5 data management |
| CI/CD (Jenkins, GitLab, GitHub Actions, etc.) | C5 development security, CRA secure development |
| Messaging security (MLS) | NIS2 secure communications (partial) |
| Connectivity (WiFi, Ethernet, Bluetooth, Cellular) | Grundschutz NET, INF |

However, protocols and algorithms alone do not satisfy these frameworks. Each
requires **operational tooling** that implements, enforces, monitors, and
audits the controls. This tooling is almost entirely absent.

### 3.2 BSI IT-Grundschutz Kompendium

The Grundschutz Kompendium is structured into building block layers
(Bausteine). The following layers have **no corresponding technology** on the
landscape:

| Baustein Layer | Domain | What is missing |
|---|---|---|
| **OPS** (Operations) | Patch management, vulnerability management, logging, monitoring, cloud usage | No SIEM, no vulnerability scanners, no patch management, no config management |
| **DER** (Detection & Reaction) | Intrusion detection, incident response, forensics, auditing | No IDS/IPS, no SOAR, no forensics tools |
| **SYS** (IT Systems) | Servers, clients, mobile devices, virtualisation, IoT devices | No OS hardening tools, no MDM, no hypervisors, no endpoint protection |
| **NET** (Networks) | Firewalls, VPN, WLAN management, network segmentation | Transport protocols listed but no firewalls, no VPN solutions, no network monitoring |
| **CON** (Concepts) | Data backup, key management, secure deletion | Encryption algos listed but no backup tools, no key management (Vault), no DLP |
| **IND** (Industrial IT) | ICS/SCADA, OT security | Entirely absent |
| **INF** (Infrastructure) | Physical access control, data centre management | Entirely absent |
| **APP** (Applications) | Web application security, directory services, email security | Databases covered, but no WAF, no LDAP/directory services, no email security gateway |

### 3.3 BSI C5 Cloud Catalogue

The C5:2020 catalogue defines 17 control domains for cloud providers. Gaps
against the landscape:

| C5 Domain | What is missing |
|---|---|
| **IDM** (Identity & Access Management) | Auth protocols exist (OAuth, OIDC) but no IAM platform (Keycloak, FreeIPA) or Privileged Access Management (PAM) |
| **CRY** (Cryptography & Key Management) | Encryption algos exist but no Key Management Service (HashiCorp Vault, Barbican) or HSM integration |
| **LOG** (Logging & Monitoring) | Entirely missing. No centralised logging, alerting, or monitoring platform |
| **SIM** (Security Incident Management) | Entirely missing. No SIEM or incident response platform |
| **BCM** (Business Continuity Management) | Entirely missing. No backup, disaster recovery, or failover tools |
| **AM** (Asset Management) | Entirely missing. No CMDB or asset inventory (NetBox, GLPI) |
| **PRD** (Procurement & Development) | CI/CD tools exist but no SAST/DAST security scanners (SonarQube, Semgrep, OWASP ZAP) |
| **SP** (Security Policies) | No policy-as-code tools (OPA, Kyverno, Gatekeeper) |
| **DEV** (Cloud Development Security) | Container orchestration exists but no container runtime security (Falco, KubeArmor) or image scanning (Trivy) |
| **PI** (Portability & Interoperability) | No data migration tools or portability standards (OCI listed in section 2.3) |

### 3.4 EU NIS2 Directive (Article 21 Requirements)

NIS2 applies to public administration as an essential entity. Article 21
mandates risk-management measures including:

| NIS2 Requirement | What is missing |
|---|---|
| **Incident handling** (24h/72h/30d reporting) | No SIEM, no SOAR, no incident ticketing (TheHive, PagerDuty) |
| **Business continuity & crisis management** | No backup tools, no disaster recovery orchestration, no HA clustering |
| **Supply chain security** | No SBOM tools (Syft, CycloneDX), no dependency scanning (Dependabot, Renovate) |
| **Vulnerability handling & disclosure** | No vulnerability scanners, no patch management, no CVE tracking |
| **Cybersecurity risk assessment** | No GRC platform, no penetration testing tools, no audit tooling |
| **MFA / continuous authentication** | OTP is listed but no MFA platform; no continuous authentication mechanism |
| **Secured voice/video/text** | MLS listed for messaging; no secure video/voice platform (Jitsi, Matrix/Element) |
| **Cyber hygiene & training** | No security awareness or training platforms |

### 3.5 EU Cyber Resilience Act (Annex I Requirements)

The CRA applies to software products placed on the EU market. Essential
cybersecurity requirements include:

| CRA Requirement | What is missing |
|---|---|
| **SBOM (Software Bill of Materials)** | No SBOM generators (Syft, CycloneDX, SPDX tools). Named in Gesamtbild but not on landscape |
| **Vulnerability handling without delay** | No vulnerability scanning, no CVE tracking, no automated patching |
| **Security event logging & monitoring** | No audit logging, no SIEM, no observability stack |
| **Software update mechanism** | No OTA update infrastructure, no update signing infrastructure |
| **Build signing & provenance** | No Sigstore/cosign, no in-toto, no Notary. CI/CD exists but no supply-chain attestation |
| **Secure by default configuration** | No hardening tools, no config-as-code enforcement |
| **Runtime exploit mitigation** | No SELinux, AppArmor, gVisor, seccomp tooling on the landscape |
| **Secure data deletion** | No secure wipe or crypto-shredding tools |
| **Conformity assessment** | No compliance dashboards or documentation platforms |

### 3.6 Cross-Framework Gap Summary

The following technology domains are required by **multiple frameworks** and
have **no corresponding technology** on the landscape. Ordered by the number
of frameworks that require them:

| Gap domain | Grundschutz | C5 | NIS2 | CRA | Example technologies |
|---|---|---|---|---|---|
| **SIEM / log management / monitoring** | Yes | Yes | Yes | Yes | Wazuh, ELK/OpenSearch, Grafana, Prometheus, Graylog |
| **IAM platform / IdP** | Yes | Yes | Yes | Yes | Keycloak, FreeIPA, Zitadel, Authentik |
| **Vulnerability scanning** | Yes | Yes | Yes | Yes | OpenVAS/Greenbone, Trivy, Grype, Nuclei |
| **Key management / secrets** | Yes | Yes | Yes | Yes | HashiCorp Vault, SOPS, Barbican |
| **Incident response / SOAR** | Yes | Yes | Yes | Yes | TheHive, Cortex, Shuffle |
| **SBOM & supply chain security** | -- | -- | Yes | Yes | Syft, Grype, CycloneDX, SPDX, Dependabot, Renovate |
| **Backup & disaster recovery** | Yes | Yes | Yes | -- | Velero, Restic, Bareos, BorgBackup |
| **Firewall / network segmentation** | Yes | Yes | Yes | -- | pfSense, OPNsense, Calico, Cilium, nftables |
| **IDS/IPS / runtime security** | Yes | Yes | Yes | -- | Suricata, Falco, KubeArmor, Snort |
| **Policy enforcement / compliance-as-code** | -- | Yes | -- | Yes | OPA/Gatekeeper, Kyverno, Checkov |
| **SAST/DAST code security scanning** | -- | Yes | -- | Yes | SonarQube, Semgrep, OWASP ZAP, Bandit |
| **Build signing / provenance** | -- | -- | -- | Yes | Sigstore/cosign, in-toto, Notary |
| **VPN** | Yes | -- | Yes | -- | WireGuard, OpenVPN, strongSwan |
| **WAF (Web Application Firewall)** | Yes | Yes | -- | -- | ModSecurity, Coraza |
| **Asset management / CMDB** | Yes | Yes | Yes | -- | NetBox, GLPI, Ralph |
| **GRC / risk management** | Yes | Yes | Yes | -- | OpenRMF, Eramba, verinice (German GRC tool for IT-Grundschutz) |

### 3.7 Priority Recommendations

The highest-impact additions to close the most compliance gaps across all four
frameworks:

1. **SIEM / monitoring stack** (e.g. Wazuh + Prometheus + Grafana) -- all 4 frameworks
2. **IAM platform** (e.g. Keycloak) -- all 4 frameworks
3. **Vulnerability scanner** (e.g. Trivy, OpenVAS/Greenbone) -- all 4 frameworks
4. **Key management** (e.g. HashiCorp Vault) -- all 4 frameworks
5. **Incident response platform** (e.g. TheHive) -- all 4 frameworks
6. **SBOM tooling** (e.g. Syft + Grype) -- NIS2 + CRA, also named in Gesamtbild
7. **Backup solution** (e.g. Velero for K8s, Restic for general) -- 3 frameworks
8. **Firewall / network policy** (e.g. Cilium or OPNsense) -- 3 frameworks
9. **IDS / runtime security** (e.g. Falco + Suricata) -- 3 frameworks
10. **GRC platform** (e.g. verinice for IT-Grundschutz) -- 3 frameworks
