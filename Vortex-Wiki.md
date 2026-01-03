# VORTEX — Enterprise Red-Team OSINT Platform

**Official Repository**: [POWDER-RANGER/red-team-osint-tool](https://github.com/POWDER-RANGER/red-team-osint-tool)

---

## Executive Summary

VORTEX is a production-grade, Python-based Open Source Intelligence (OSINT) automation framework engineered for adversarial reconnaissance, threat intelligence collection, and evidence-grade dark web monitoring. Unlike commodity OSINT tools, VORTEX is architected as a modular intelligence platform capable of conducting concurrent reconnaissance across surface, deep, and dark web sources while maintaining forensic integrity and reproducibility standards required for evidence-based security operations.

**Design Philosophy**: "Built like a weapon. Operated like an instrument. Evidence you can defend. Intelligence you can trust."

VORTEX is designed for:
- **Red-team engagements** requiring comprehensive target profiling
- **Threat intelligence analysts** monitoring adversary infrastructure
- **Forensic investigators** requiring evidence-grade chain-of-custody
- **Security researchers** studying threat actor operations and emerging attack techniques
- **Enterprise reconnaissance** supporting authorized security assessments

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core Capabilities](#core-capabilities)
3. [Technical Stack](#technical-stack)
4. [Installation & Setup](#installation--setup)
5. [Module Reference](#module-reference)
6. [Configuration](#configuration)
7. [Usage Workflows](#usage-workflows)
8. [Dark Web Integration](#dark-web-integration)
9. [Evidence Collection](#evidence-collection)
10. [Performance & Scalability](#performance--scalability)
11. [Security & OpSec](#security--opsec)
12. [Contributing](#contributing)
13. [Legal & Ethical Considerations](#legal--ethical-considerations)
14. [Troubleshooting](#troubleshooting)

---

## Architecture Overview

### System Architecture

VORTEX follows a modular, microservice-inspired architecture designed for parallel execution and extensibility:

```
┌─────────────────────────────────────────────────────────┐
│                  VORTEX CLI Interface                    │
│              (Command, Config, Orchestration)            │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│            Async Reconnaissance Engine                   │
│     (Concurrent tasks, circuit management, throttling)   │
└────────┬─────────────┬──────────────┬──────────────┬────┘
         │             │              │              │
    ┌────▼──┐  ┌──────▼────┐  ┌─────▼─────┐  ┌────▼────┐
    │ OSINT  │  │  Dark Web │  │ Identity  │  │  API    │
    │Collector│  │ Crawler   │  │ Resolution│  │ Gateway │
    └────┬──┘  └──────┬────┘  └─────┬─────┘  └────┬────┘
         │             │              │              │
┌────────▼─────────────▼──────────────▼──────────────▼────┐
│              Data Aggregation Layer                      │
│    (Deduplication, Enrichment, Cross-correlation)       │
└────────┬─────────────────────────────────────────────────┘
         │
┌────────▼─────────────────────────────────────────────────┐
│           Evidence Vault & Storage                       │
│  (MongoDB, PostgreSQL, Encrypted IPFS/S3, Local Cache)   │
└────────┬─────────────────────────────────────────────────┘
         │
┌────────▼─────────────────────────────────────────────────┐
│         Output & Reporting Engine                        │
│  (JSON, CSV, HTML, XLSX, STIX, Evidence Bundles)        │
└─────────────────────────────────────────────────────────┘
```

### Key Architectural Principles

**Asynchronous Processing**: VORTEX utilizes Python's async/await paradigm with `asyncio` and `aiohttp` to execute hundreds of concurrent reconnaissance tasks without blocking. This enables scanning across multiple data sources simultaneously while maintaining responsive CLI interaction.

**Modular Design**: Each OSINT capability is implemented as an independent, pluggable module. Modules communicate through a standardized interface, allowing users to selectively enable/disable functionality and contribute custom modules without modifying core code.

**Evidence-Grade Logging**: All operations generate cryptographically signed audit trails. Every data point carries timestamp, source, collection method, and verification status metadata—essential for legal proceedings and incident investigations.

**Reproducible Execution**: Scans are deterministic. Given identical input and configuration, VORTEX produces identical output, enabling verification and regression testing. Randomized operations use seeded RNGs for reproducibility.

**Distributed Readiness**: Architecture supports horizontal scaling via task queues (Celery/RQ), distributed databases, and remote API integration for enterprise deployments.

---

## Core Capabilities

### 1. OSINT Collection Engine

VORTEX orchestrates parallel intelligence gathering across publicly available sources:

#### DNS & Network Intelligence
- **WHOIS/RDAP Interrogation**: Recursive queries to authoritative registrar databases
- **DNS Enumeration**: Zone transfer attempts, subdomain brute-forcing with optimized wordlists
- **Certificate Transparency Logs**: Passive certificate discovery from CT aggregators (crt.sh, Censys)
- **DNS Records Analysis**: MX, TXT, SPF, DKIM, DMARC, CAA record extraction
- **Reverse DNS**: IP-to-hostname mapping and PTR record validation

#### Domain & Web Intelligence
- **Website Crawling**: JavaScript-aware crawling with Playwright for modern SPAs
- **Metadata Extraction**: EXIF, IPTC, XMP data from hosted images and documents
- **Technology Stack Detection**: Web server identification, CMS detection, framework fingerprinting
- **SSL/TLS Certificate Analysis**: Chain validation, SAN enumeration, expiration tracking
- **HTTP Security Header Analysis**: CSP, HSTS, X-Frame-Options enforcement checks
- **Wayback Machine Integration**: Historical content recovery and timeline analysis

#### Identity & Credential Intelligence
- **Email Address Discovery**: Recursive searching across breach databases, social media, archives
- **Username/Handle Correlation**: Cross-platform account linking and activity timeline
- **Data Breach Querying**: Integration with HaveIBeenPwned, Dehashed, and custom breach databases
- **Leaked Credential Detection**: Automated scanning for target-specific exposed credentials
- **Social Engineering Indicator Detection**: Phishing domain patterns, lookalike domain discovery

#### API & Service Enumeration
- **Shodan Integration**: Internet-wide device scanning and service fingerprinting
- **Censys Integration**: Certificate and asset discovery across internet-facing infrastructure
- **Rapid7 Sonar Data**: Passive DNS and endpoint metadata
- **ASN & BGP Analysis**: Autonomous system ownership tracking and IP space mapping

#### Real-Time Threat Feeds
- **RSS Feed Aggregation**: Automated monitoring of security news, threat reports, vulnerability disclosures
- **Alert Generation**: Configurable triggers for keyword matching, domain mentions, IP activity
- **Feed Enrichment**: Automated deduplication, confidence scoring, threat actor attribution

### 2. Dark Web Monitoring & Reconnaissance

VORTEX provides sophisticated, Tor-integrated dark web capabilities:

#### Onion Service Discovery
- **Tor Circuit Management**: Direct control over entry nodes, middle relays, and exit selection via Stem library
- **Directory Listing Enumeration**: Systematic .onion address discovery from distributed directory services
- **Service Liveness Detection**: Active probing and availability verification with timeout handling
- **Load Balancing Detection**: Identification of multi-node services and failover infrastructure

#### Marketplace Monitoring
- **Forum Crawling**: Deep crawling of Tor-based forums with JavaScript rendering
- **Listing Scraping**: Automated extraction of product listings, vendor profiles, pricing data
- **User Profile Extraction**: Vendor reputation metrics, post history, cryptographic verification
- **Transaction Tracking**: Cryptocurrency address correlation with marketplace activity
- **Inventory Monitoring**: Time-series tracking of product availability and pricing trends

#### Data Leak Site Monitoring
- **Automated Detection**: Discovery of new leak sites and breach disclosures
- **Keyword Alerting**: Real-time notification for organization/individual mentions
- **Archive Integration**: Integration with breach aggregators and historical leak databases
- **Evidence Preservation**: Automated screenshot capture, HTML archival, metadata recording

#### Communication Channel Monitoring
- **Channel Discovery**: Identification of IRC, Telegram, Discord threat actor channels
- **Message Analysis**: NLP-based threat sentiment and intent detection
- **Historical Reconstruction**: Timeline analysis of threat actor communication

### 3. Threat Intelligence Analysis

#### Entity Linking & Graph Analysis
- **Relationship Mapping**: Visual and database representation of connections between domains, IPs, emails, usernames
- **Threat Actor Attribution**: Pattern matching against known TTPs and historical campaigns
- **Infrastructure Mapping**: Discovery of bulletproof hosting providers, shared hosting clusters, C2 infrastructure

#### Advanced Analytics
- **Machine Learning Classification**: TensorFlow/PyTorch models for phishing domain detection, malware C2 identification
- **NLP-Based Threat Detection**: BERT fine-tuned models for forum post analysis, threat severity scoring
- **Behavioral Analysis**: Anomaly detection for suspicious activity patterns
- **Temporal Analysis**: Time-series correlation of events and infrastructure changes

### 4. Evidence Collection & Preservation

VORTEX maintains forensic integrity throughout collection:

#### Cryptographic Verification
- **SHA-256 Hashing**: Every collected artifact is hashed for tamper detection
- **Digital Signatures**: Optional signing of evidence bundles using operator's cryptographic keys
- **Chain-of-Custody Documentation**: Automated timestamped logs with operator identity verification

#### Evidence Formats
- **STIX 2.0 Bundles**: Standardized format for sharing threat intelligence with SOCs and ISACs
- **JSON-LD Output**: Linked data format for semantic analysis and integration
- **Forensic Archives**: WARC format for web content, with metadata preservation
- **Encrypted Vault**: AES-256 encrypted local storage for sensitive findings

---

## Technical Stack

### Core Languages & Frameworks

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Primary Language** | Python 3.9+ | Rapid development, extensive OSINT library ecosystem, async/await native support |
| **Async Runtime** | asyncio + aiohttp | Non-blocking concurrent I/O for multi-source intelligence gathering |
| **Web Scraping** | Scrapy + Playwright | Distributed crawling + JavaScript rendering for modern web applications |
| **HTTP Client** | requests + requests_tor | Standard HTTP + Tor circuit support for anonymous requests |
| **HTML Parsing** | BeautifulSoup4 + lxml | Robust HTML/XML parsing with CSS selector and XPath support |
| **Data Processing** | Pandas + NumPy | Time-series analysis, statistical operations, bulk data transformation |
| **Database ORM** | SQLAlchemy | Database-agnostic persistence layer supporting PostgreSQL, MySQL, SQLite |
| **NLP/ML** | TensorFlow + Keras + scikit-learn | Deep learning for text classification, clustering for entity resolution |
| **Cryptography** | cryptography + PyCryptodome | AES-256 encryption, HMAC signatures, key derivation (PBKDF2) |
| **CLI Framework** | Click + Rich | Professional command-line interface with formatted output |
| **Configuration** | Pydantic + YAML | Type-safe configuration management with validation |
| **Task Scheduling** | APScheduler + Celery (optional) | Recurring scans, distributed task execution for scale |

### Data Storage

- **MongoDB**: Unstructured OSINT data (web pages, forum posts, leaked documents)
- **PostgreSQL**: Structured intelligence (entities, relationships, artifacts)
- **Redis**: Caching, rate-limit tracking, job queuing
- **Local SQLite**: Portable deployments without external dependencies
- **IPFS/S3**: Encrypted vault for sensitive evidence bundles
- **Elasticsearch** (optional): Full-text search and analytics for large datasets

### Tor Integration

- **Stem Library**: Pythonic Tor controller for circuit management and relay selection
- **requests-tor**: Transparent Tor proxy integration for requests library
- **torpy** (fallback): Alternative pure-Python Tor implementation for air-gapped environments

### Security Libraries

- **cryptography**: TLS/SSL, key management, digital signatures
- **pycryptodome**: AES-256-GCM, PBKDF2, cryptographic hashing
- **argon2-cffi**: Memory-hard key derivation (resistant to GPU attacks)
- **python-dotenv**: Secure environment variable management

### Deployment & DevOps

- **Docker**: Containerized deployments with pre-configured environments
- **Docker Compose**: Multi-service orchestration (core + MongoDB + Redis)
- **Kubernetes**: Enterprise deployments with auto-scaling and high availability
- **GitHub Actions**: CI/CD automation, automated security scanning, dependency updates

---

## Installation & Setup

### Prerequisites

- **Operating System**: Linux (Ubuntu 20.04+, Debian 11+, CentOS 8+), macOS 10.15+, or Windows 10+ (WSL2 recommended)
- **Python**: 3.9 or higher
- **System Packages**: `libssl-dev`, `libffi-dev`, `python3-dev` (Debian/Ubuntu)
- **Tor Browser**: For dark web verification (optional)
- **RAM**: Minimum 2GB (4GB recommended for concurrent operations)
- **Disk**: 5GB free space for databases and cache

### Installation Methods

#### Method 1: Local Development Installation

```bash
# Clone repository
git clone https://github.com/POWDER-RANGER/red-team-osint-tool.git
cd red-team-osint-tool

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install -r requirements-dev.txt  # For testing and documentation

# Verify installation
python -m vortex --version
python -m vortex --help
```

#### Method 2: Docker Installation

```bash
# Build Docker image
docker build -t vortex:latest .

# Run container with volume mounts
docker run -it \
  -v $(pwd)/config:/root/.vortex/config \
  -v $(pwd)/output:/root/.vortex/output \
  -v $(pwd)/evidence:/root/.vortex/evidence \
  vortex:latest

# Or use Docker Compose for full stack
docker-compose up -d
```

#### Method 3: Pip Installation (when packaged)

```bash
pip install vortex-osint
vortex --version
```

### Initial Configuration

```bash
# Generate default configuration
vortex config init

# This creates:
# ~/.vortex/config.yml           - Main configuration
# ~/.vortex/api_keys.env         - API credentials (encrypted)
# ~/.vortex/wordlists/           - Default wordlists
# ~/.vortex/evidence/            - Evidence vault directory
```

### Configuration File Structure

```yaml
# ~/.vortex/config.yml

# Core settings
core:
  log_level: INFO
  max_workers: 50
  timeout_seconds: 30
  verify_ssl: true
  user_agent: "Mozilla/5.0 (compatible; Vortex/1.0)"

# Database configuration
database:
  primary:
    type: postgresql
    host: localhost
    port: 5432
    database: vortex
    user: vortex_user
    # password loaded from environment variable VORTEX_DB_PASSWORD
  cache:
    type: redis
    host: localhost
    port: 6379
    db: 0

# Tor configuration
tor:
  enabled: true
  socks_host: 127.0.0.1
  socks_port: 9050
  control_port: 9051
  control_password: "ControlPassword123"  # Or use environment variable
  circuit_rotation: 600  # seconds
  bridges_enabled: false
  
# API Integrations
api:
  shodan:
    enabled: true
    api_key: "${SHODAN_API_KEY}"
  censys:
    enabled: true
    api_id: "${CENSYS_API_ID}"
    api_secret: "${CENSYS_API_SECRET}"
  havebeenpwned:
    enabled: true
    user_agent: "Vortex (red-team-osint)"

# Dark web monitoring
darkweb:
  enabled: true
  marketplace_urls:
    - "mirror1.onion"
    - "mirror2.onion"
  keyword_alerts:
    - "corporate_domain"
    - "internal_project_names"
  check_interval_hours: 24

# Output settings
output:
  formats: [json, csv, html]
  directory: ~/.vortex/output
  include_evidence_hashes: true
  encrypt_sensitive_fields: true

# Evidence collection
evidence:
  enabled: true
  vault_path: ~/.vortex/evidence
  encryption_key_derivation: argon2id
  log_all_operations: true
  preserve_screenshots: true

# Logging
logging:
  level: INFO
  file: ~/.vortex/logs/vortex.log
  max_size_mb: 100
  backup_count: 10
```

### Environment Variables

```bash
# API Credentials (never store in config.yml)
export SHODAN_API_KEY="your-shodan-key"
export CENSYS_API_ID="your-censys-id"
export CENSYS_API_SECRET="your-censys-secret"

# Database
export VORTEX_DB_PASSWORD="postgres_password"
export VORTEX_REDIS_PASSWORD="redis_password"

# Tor Control
export VORTEX_TOR_PASSWORD="control_password"

# Evidence Encryption
export VORTEX_VAULT_PASSWORD="strong_evidence_password"
```

---

## Module Reference

### Built-In Modules

#### 1. WHOIS & DNS Module (`collectors.domain.whois`)

Authoritative domain registration and DNS record enumeration.

```bash
vortex collect domain --target example.com \
  --methods whois,dns,ptr \
  --output whois_results.json
```

**Features**:
- WHOIS/RDAP recursive lookup (all registrars)
- DNS zone transfer attempts (AXFR/IXFR)
- Subdomain enumeration via brute-force
- DNS record types: A, AAAA, MX, TXT, SPF, DKIM, DMARC, CAA, NS, SOA, SRV
- Reverse DNS (PTR) resolution
- Mail server identification and analysis

**Output Schema**:
```json
{
  "domain": "example.com",
  "whois": {
    "registrar": "GoDaddy",
    "registrant": "...",
    "nameservers": [...],
    "updated_date": "2024-01-15"
  },
  "dns_records": {
    "A": [...],
    "MX": [...],
    "TXT": [...],
    "DMARC": "v=DMARC1; ..."
  }
}
```

#### 2. Certificate Transparency Module (`collectors.certs.ct_logs`)

Passive certificate discovery and analysis.

```bash
vortex collect certificates --domain example.com \
  --include_subdomains \
  --output cert_results.json
```

**Features**:
- CT log aggregator queries (crt.sh, Censys)
- SAN enumeration and analysis
- Certificate chain validation
- Revocation status checking
- issuance timeline tracking
- Wildcard certificate detection

#### 3. Identity Resolution Module (`collectors.identity.email_search`)

Email and account discovery across breach databases.

```bash
vortex collect identity --email admin@example.com \
  --search_scope [linkedin,github,twitter,breaches] \
  --output identity_results.json
```

**Features**:
- HaveIBeenPwned integration
- Dehashed API queries
- Social media enumeration
- Github account discovery
- Username/handle correlation

#### 4. Dark Web Module (`collectors.darkweb.tor_crawler`)

Tor-based reconnaissance and monitoring.

```bash
vortex collect darkweb --target "example.onion" \
  --crawl_depth 3 \
  --screenshot \
  --preserve_html
```

**Features**:
- Tor circuit management
- .onion site crawling with JavaScript support
- Screenshot capture
- HTML archival (WARC format)
- Forum scraping
- Marketplace monitoring
- Keyword alerting

#### 5. Shodan Integration Module (`collectors.shodan.shodan_scanner`)

Internet-wide device and service enumeration.

```bash
vortex collect shodan --query "org:example.com" \
  --include_vulns \
  --output shodan_results.json
```

**Features**:
- Custom query syntax
- Vulnerability disclosure integration
- Geolocation tracking
- Port/service identification
- Autonomous system mapping

#### 6. Threat Intelligence Module (`analysis.threat_intel`)

ATT&CK framework integration and threat actor profiling.

```bash
vortex analyze threat --target example.com \
  --techniques [t1566,t1598] \
  --attribution_scoring
```

**Features**:
- MITRE ATT&CK mapping
- Threat actor TTP correlation
- Infrastructure analysis
- Attribution confidence scoring

#### 7. Machine Learning Module (`analysis.ml_detection`)

Advanced classification using fine-tuned models.

```bash
vortex analyze ml --dataset darkweb_posts.json \
  --model distilbert-phishing \
  --confidence_threshold 0.85
```

**Features**:
- Phishing domain detection
- Malware C2 identification
- Threat sentiment analysis
- Anomaly detection

---

## Configuration

### Advanced Configuration Topics

#### API Key Management

```yaml
# Option 1: Environment variables (recommended)
api:
  shodan:
    api_key: "${SHODAN_API_KEY}"

# Option 2: Encrypted configuration store
api:
  shodan:
    api_key_path: /root/.vortex/secrets/shodan.key
    # Uses aes-256-gcm encryption
```

#### Proxy Configuration

```yaml
network:
  http_proxy: "http://proxy.example.com:8080"
  socks_proxy: "socks5://localhost:1080"
  no_proxy_domains: [localhost, 127.0.0.1]
```

#### Rate Limiting & Throttling

```yaml
rate_limiting:
  global_qps: 10  # Queries per second
  per_domain_qps: 1
  concurrent_connections: 50
  backoff_strategy: exponential
  max_retries: 3
```

#### Custom Module Development

```python
# custom_modules/my_collector.py
from vortex.collectors.base import BaseCollector
from vortex.models import Evidence

class MyCustomCollector(BaseCollector):
    """Custom OSINT collector implementation"""
    
    name = "my_custom"
    async def collect(self, target: str, **kwargs) -> Evidence:
        """Implement collection logic"""
        data = await self.fetch_intelligence(target)
        return Evidence(
            source="my_custom",
            data=data,
            timestamp=datetime.utcnow(),
            hash=self.hash_evidence(data)
        )

# Register in config.yml
modules:
  custom:
    - path: custom_modules.my_collector.MyCustomCollector
      enabled: true
```

---

## Usage Workflows

### Workflow 1: Complete Target Reconnaissance

```bash
# Stage 1: Gather domain intelligence
vortex collect domain --target example.com \
  --methods all \
  --output stage1_domain.json

# Stage 2: Identity enumeration
vortex collect identity --domain example.com \
  --scope full \
  --output stage2_identity.json

# Stage 3: Infrastructure mapping
vortex collect infrastructure --target example.com \
  --include_asn \
  --geolocate \
  --output stage3_infrastructure.json

# Stage 4: Consolidate evidence
vortex report generate \
  --input stage*.json \
  --template red_team_assessment \
  --output final_report.html \
  --evidence_bundle final_evidence.stix
```

### Workflow 2: Continuous Dark Web Monitoring

```bash
# Initialize monitoring job
vortex monitor start \
  --target example.com \
  --sources [marketplaces, forums, leak_sites] \
  --keywords [company_name, products, employees] \
  --check_interval 6h \
  --alert_method email \
  --alert_recipients security@example.com

# View active monitoring jobs
vortex monitor list

# Check recent findings
vortex monitor status --job-id monitoring_12345

# Stop monitoring
vortex monitor stop --job-id monitoring_12345
```

### Workflow 3: Breach Credential Analysis

```bash
# Stage 1: Identify breached accounts
vortex search breaches --domain example.com \
  --include_subdomains \
  --output breached_accounts.json

# Stage 2: Analyze exposure
vortex analyze exposure \
  --input breached_accounts.json \
  --risk_assessment \
  --timeline_analysis

# Stage 3: Generate remediation report
vortex report expose \
  --input breached_accounts.json \
  --template incident_response \
  --output exposure_report.html
```

### Workflow 4: Threat Actor Attribution

```bash
# Collect adversary IOCs
vortex collect threat \
  --actor "APT28" \
  --techniques [t1566,t1598,t1087] \
  --infrastructure \
  --output apt28_profile.json

# Link to target
vortex analyze correlate \
  --actor_profile apt28_profile.json \
  --target_evidence target_recon.json \
  --confidence_scoring \
  --output attribution_analysis.json
```

---

## Dark Web Integration

### Tor Network Setup

VORTEX can operate in three modes:

#### Mode 1: System Tor (Recommended for Production)

```bash
# Install system Tor
sudo apt install tor

# Configure /etc/tor/torrc
SocksPort 9050
ControlPort 9051
CookieAuthentication 1

# Start Tor
sudo systemctl start tor

# Configure VORTEX
vortex config set tor.socks_host 127.0.0.1
vortex config set tor.socks_port 9050
```

#### Mode 2: Isolated Docker Tor

```yaml
# docker-compose.yml
version: '3'
services:
  tor:
    image: osminogin/tor-simple:latest
    ports:
      - "9050:9050"
      - "9051:9051"
    environment:
      TOR_PASSWORD: "control_password"
  
  vortex:
    image: vortex:latest
    depends_on:
      - tor
    environment:
      VORTEX_TOR_HOST: tor
      VORTEX_TOR_PORT: 9050
```

#### Mode 3: Multi-Circuit Tor Bridges

For obfuscating VORTEX activity:

```yaml
tor:
  bridges:
    - "obfs4 1.2.3.4:443 XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX cert=XXX iat-mode=0"
    - "obfs4 5.6.7.8:443 YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY cert=YYY iat-mode=0"
  circuit_isolation: true  # New circuit per request
```

### Dark Web Collection Patterns

#### Pattern 1: Forum Monitoring

```python
# Automated forum scraping
import asyncio
from vortex.collectors.darkweb import ForumCrawler

async def monitor_forums():
    crawler = ForumCrawler(
        urls=["forum1.onion", "forum2.onion"],
        keywords=["our_company", "product_name"],
        depth=3
    )
    
    async for post in crawler.crawl():
        print(f"Found: {post.title} by {post.author}")
        # Automatically preserved with screenshots
```

#### Pattern 2: Marketplace Monitoring

```bash
vortex collect darkweb \
  --type marketplace \
  --monitors [source1, source2] \
  --products [category_1, category_2] \
  --vendor_profiles \
  --crypto_tracking \
  --output marketplace_intel.json
```

#### Pattern 3: Data Leak Detection

```bash
vortex monitor leaks \
  --target example.com \
  --keywords [internal_project, secret_code] \
  --check_frequency 12h \
  --alert_webhook "https://security.example.com/webhook" \
  --preserve_evidence
```

---

## Evidence Collection

### Forensic Chain-of-Custody

Every piece of intelligence collected carries cryptographic evidence:

```json
{
  "evidence_id": "EVD-20240115-001",
  "timestamp_utc": "2024-01-15T14:23:45.123Z",
  "operator": "analyst@example.com",
  "source": "collectors.darkweb.marketplace",
  "target": "example.onion",
  "data": { ... },
  "hash_sha256": "abcd1234...",
  "digital_signature": "MIGfMA0GCSq...",
  "tor_exit_node": "AS12345 (Country XX)",
  "collection_method": "automated_web_crawl",
  "verification_status": "verified",
  "legal_basis": "authorized_red_team_engagement"
}
```

### Evidence Encryption

VORTEX uses AES-256-GCM with Argon2id key derivation:

```bash
# Create encrypted evidence vault
vortex evidence vault create \
  --password-prompt \
  --path ~/.vortex/evidence_vault

# Store sensitive findings
vortex evidence store \
  --vault ~/.vortex/evidence_vault \
  --data sensitive_intel.json \
  --classification CONFIDENTIAL \
  --chain_of_custody

# Retrieve with verification
vortex evidence retrieve \
  --vault ~/.vortex/evidence_vault \
  --id EVD-20240115-001 \
  --verify_signature \
  --verify_timestamp
```

### STIX 2.0 Export

```bash
vortex report export \
  --format stix2.0 \
  --input intel_findings.json \
  --include_relationships \
  --output intelligence_bundle.stix.json

# Share with SOC/SIEM
curl -X POST \
  -H "Authorization: Bearer token" \
  -d @intelligence_bundle.stix.json \
  https://siem.example.com/api/stix/import
```

---

## Performance & Scalability

### Benchmarks

Typical performance on modern hardware (4-core, 8GB RAM):

| Task | Scope | Duration | Results |
|------|-------|----------|---------|
| Domain Enumeration | 1 domain + subdomains | 45 seconds | 500-2000 domains |
| Certificate Search | 1 domain | 10 seconds | 50-500 certificates |
| Dark Web Crawl | 10 .onion sites | 5 minutes | 5000+ pages |
| Email Breach Search | 1000 emails | 2 minutes | Breach status for all |
| Threat Intelligence | 1 organization | 3 minutes | Full IOC profile |

### Optimization Strategies

#### Increasing Concurrency

```yaml
core:
  max_workers: 100  # Default 50
  connection_pool_size: 200
  dns_worker_threads: 20
```

#### Database Indexing

```bash
# Create performance indexes
vortex db optimize \
  --index evidence \
  --index entities \
  --index relationships

# Analyze query performance
vortex db profile --slow_query_threshold_ms 100
```

#### Distributed Execution (Enterprise)

```yaml
# Celery/Redis configuration
celery:
  broker: redis://redis-cluster:6379
  backend: redis://redis-cluster:6379
  worker_pool: prefork
  worker_concurrency: 4
  
distributed:
  enabled: true
  coordinator: kubernetes  # or etcd, consul
```

### Caching Strategy

```yaml
caching:
  ttl_seconds: 86400
  backends:
    - type: redis
      host: localhost
      ttl: 24h
    - type: disk
      path: ~/.vortex/cache
      ttl: 7d
  cache_patterns:
    dns_queries: true
    whois_results: true
    certificate_logs: true
```

---

## Security & OpSec

### Operational Security Recommendations

#### 1. Anonymity & Attribution Resistance

```yaml
# Avoid IP leaking
tor:
  enabled: true
  circuit_isolation: true  # New circuit per request
  exit_node_country: ["XX"]  # Restrict to specific countries
  bridges_enabled: true  # Use Tor bridges if detected

# DNS privacy
dns:
  over_tor: true  # Force all DNS through Tor
  leak_test: true  # Regular IPv4/IPv6 leak tests
```

#### 2. Credential Management

```bash
# Never hardcode credentials
export SHODAN_API_KEY="..."
export CENSYS_API_SECRET="..."

# Use encrypted credential store
vortex secrets add shodan --interactive
vortex secrets add censys --interactive

# Rotate API keys regularly
vortex config rotate-keys --days 90
```

#### 3. Activity Logging & Audit

```bash
# Enable comprehensive logging
vortex config set logging.level DEBUG
vortex config set logging.file ~/.vortex/logs/audit.log

# View audit trail
vortex audit log --filter operator=analyst@example.com
vortex audit log --filter action=collect --date-range 2024-01-15..2024-01-20
```

#### 4. Network Isolation

For highly sensitive operations:

```bash
# Run in isolated network namespace
sudo unshare -n vortex collect darkweb \
  --target sensitive_investigation.onion \
  --output sensitive_results.json

# Or use dedicated VM/container
docker run --rm \
  --network isolation_network \
  --cap-drop=all \
  vortex:latest collect ...
```

#### 5. Evidence Integrity

```bash
# Sign evidence with operator key
vortex evidence sign \
  --input findings.json \
  --key operator_private.pem \
  --output findings.signed.json

# Verify authenticity later
vortex evidence verify \
  --input findings.signed.json \
  --public_key operator_public.pem
```

---

## Contributing

VORTEX welcomes contributions that enhance reconnaissance capabilities, improve data accuracy, or strengthen security posture.

### Contribution Areas

#### 1. New OSINT Modules

```python
# Example: Custom threat feed parser
from vortex.collectors.base import BaseCollector
from vortex.models import Evidence

class CustomThreatFeed(BaseCollector):
    """Collect intelligence from custom threat feed"""
    
    name = "custom_feed"
    description = "Parse proprietary threat feed"
    
    async def collect(self, target: str, **kwargs) -> Evidence:
        # Implementation
        pass
```

#### 2. Dark Web Integration Improvements

- Enhanced .onion discovery techniques
- Marketplace API reverse-engineering
- Forum NLP analysis improvements
- Cryptocurrency transaction tracking

#### 3. ML/NLP Enhancements

- Better phishing domain classification
- Threat actor behavior clustering
- Credential exposure risk scoring
- Emerging threat detection

#### 4. Documentation & Guides

- Workflow documentation
- Video tutorials
- Case study walkthroughs
- Operational guides for specific scenarios

### Development Workflow

```bash
# 1. Fork and clone
git clone https://github.com/YOUR_USERNAME/red-team-osint-tool.git
cd red-team-osint-tool

# 2. Create feature branch
git checkout -b feature/my-enhancement

# 3. Install development dependencies
pip install -r requirements-dev.txt

# 4. Write tests
pytest tests/

# 5. Submit pull request
# Reference: https://github.com/POWDER-RANGER/red-team-osint-tool/pulls
```

---

## Legal & Ethical Considerations

### Authorization Requirements

VORTEX may only be used for:

✅ **Authorized Activities**:
- Authorized red-team engagements with written scope
- Security research within legal bounds
- Incident response investigations
- Internal security assessments
- Law enforcement investigations (with proper warrants)

❌ **Prohibited Activities**:
- Unauthorized access to computer systems
- Collecting PII for malicious purposes
- Facilitating cybercrime
- Violating privacy laws (GDPR, CCPA, etc.)
- Operating in jurisdictions where OSINT tools are illegal

### Responsible Disclosure

When VORTEX discovers sensitive information:

1. **Verify the finding** through multiple sources
2. **Contact the organization** through official security contact
3. **Provide timeline** for remediation (typically 90 days)
4. **Respect embargo** before public disclosure
5. **Document communication** for legal protection

### GDPR & Privacy Compliance

VORTEX includes privacy-respecting modes:

```yaml
privacy:
  gdpr_mode: true
  
  # Automatic PII masking
  mask_pii:
    enabled: true
    patterns: [email, phone, ssn, credit_card]
    replacement: "[REDACTED]"
  
  # Right-to-be-forgotten support
  retention_days: 30
  auto_purge: true
  
  # Data minimization
  collect_only: [necessary_fields]
  exclude_sensitive: true
```

---

## Troubleshooting

### Common Issues & Solutions

#### Issue: Tor Connection Timeouts

```bash
# Solution 1: Increase timeout
vortex config set tor.timeout_seconds 60

# Solution 2: Use Tor bridges
# Add to torrc:
# UseBridges 1
# Bridge obfs4 ...

# Solution 3: Check Tor daemon
systemctl status tor
tail -f /var/log/tor/notices.log
```

#### Issue: Rate Limiting by Target

```bash
# Reduce concurrent workers
vortex config set core.max_workers 10

# Add delays between requests
vortex config set rate_limiting.per_domain_qps 0.5

# Use random user agents
vortex config set core.random_user_agent true
```

#### Issue: Database Connection Errors

```bash
# Test database connectivity
vortex db health-check

# Reset database
vortex db reset --confirm

# Migrate schema
vortex db migrate --version latest
```

#### Issue: Tor Circuit Failures

```bash
# Restart Tor
sudo systemctl restart tor

# Force new circuit
vortex tor new-circuit

# Check exit node
vortex tor status
```

#### Issue: Memory Exhaustion

```bash
# Monitor memory
vortex monitor memory

# Reduce cache size
vortex config set caching.max_size_gb 1

# Enable swap
vortex config set memory.enable_swap true
```

### Debug Mode

```bash
# Enable verbose logging
vortex --debug collect domain --target example.com

# Save debug information
vortex debug collect --output debug_info.tar.gz

# Replay previous scan
vortex debug replay --scan-id scan_20240115_001
```

### Performance Profiling

```bash
# Profile CPU usage
vortex profile cpu --collect domain --target example.com

# Profile memory
vortex profile memory --collect darkweb --target example.onion

# Generate flame graph
vortex profile generate-flamegraph --output profile.html
```

---

## Roadmap

### Upcoming Features (2024-2025)

- **GraphQL API** for external integration
- **Machine Learning Module v2** with transfer learning
- **Blockchain Intelligence** for cryptocurrency tracking
- **Supply Chain Reconnaissance** module
- **Web3/Smart Contract Analysis** tools
- **Multi-Language NLP Support** (Chinese, Arabic, Russian)
- **Mobile App** for remote monitoring
- **Integration with Commercial Threat Intel** feeds

### Community Contribution Areas

- Additional dark web marketplace modules
- Regional ISP/telecom intelligence modules
- Geopolitical OSINT capabilities
- Audio/video analysis for threat content
- Blockchain transaction clustering

---

## License & Attribution

**License**: MIT License

**Author**: POWDER-RANGER ([@POWDER-RANGER](https://github.com/POWDER-RANGER))

**Project**: red-team-osint-tool  
**Repository**: https://github.com/POWDER-RANGER/red-team-osint-tool

---

## Support & Community

- **GitHub Issues**: Report bugs and request features
- **Security Reporting**: [SECURITY.md](SECURITY.md)
- **Community Forum**: Discussions tab in GitHub repository
- **Documentation**: https://red-team-osint-tool.readthedocs.io

---

**Last Updated**: January 15, 2024  
**Documentation Version**: 2.0  
**VORTEX Version**: 1.0+