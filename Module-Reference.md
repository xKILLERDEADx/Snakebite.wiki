# 📦 Module Reference

Snakebite includes **122+ security modules** organized into categories. Each module runs automatically during a scan based on the selected [Scan Profile](Scan-Profiles).

---

## 🔍 Reconnaissance & OSINT (15 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 1 | DNS Records | Enumerates A, AAAA, MX, NS, TXT, CNAME, SOA records |
| 2 | GeoIP Lookup | Geolocates target IP with ISP and ASN information |
| 3 | Reverse IP | Finds all domains hosted on the same IP address |
| 4 | Subdomain Enumeration (CT) | Discovers subdomains via Certificate Transparency logs |
| 5 | Subdomain Brute Force | Dictionary-based subdomain discovery |
| 6 | Wayback Machine | Retrieves archived URLs from the Wayback Machine |
| 7 | Email Harvesting | Collects email addresses associated with the target |
| 8 | Social Media OSINT | Discovers linked social media profiles |
| 9 | Technology Fingerprinting | Identifies frameworks, libraries, and server software |
| 10 | Google Dorking | Automated Google dork queries for exposed data |
| 11 | Shodan Integration | Queries Shodan for open ports, services, vulns |
| 12 | Open Ports Scanner | TCP/UDP port scanning |
| 13 | Link Crawler | Crawls and maps all links on the target |
| 14 | JS Secret Scanner | Analyzes JavaScript files for leaked API keys/secrets |
| 15 | Sensitive File Finder | Discovers exposed config files, backups, and debug endpoints |

---

## 💉 Injection Testing (18 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 16 | SQL Injection (Error-Based) | Detects SQLi through error messages |
| 17 | SQL Injection (Blind) | Boolean-based blind SQL injection |
| 18 | SQL Injection (Time-Based) | Time-delay blind SQL injection |
| 19 | Silent SQLi | Stealthy SQL injection with minimal noise |
| 20 | Cross-Site Scripting (Reflected) | Reflected XSS payload testing |
| 21 | Cross-Site Scripting (Stored) | Stored/persistent XSS detection |
| 22 | DOM XSS Scanner | Client-side DOM-based XSS analysis |
| 23 | Remote Code Execution (RCE) | OS command execution via web parameters |
| 24 | Ghost RCE (Time-Based) | Time-based blind RCE detection |
| 25 | Server-Side Template Injection | SSTI in Jinja2, Twig, Freemarker, etc. |
| 26 | Local File Inclusion (LFI) | Path traversal and file read vulnerabilities |
| 27 | XML External Entity (XXE) | XXE injection in XML parsers |
| 28 | NoSQL Injection | MongoDB and NoSQL database injection |
| 29 | LDAP Injection | LDAP query injection attacks |
| 30 | XPath Injection | XPath query manipulation |
| 31 | OS Command Injection | Shell command injection via parameters |
| 32 | Log4Shell | CVE-2021-44228 — Apache Log4j RCE |
| 33 | Spring4Shell | CVE-2022-22965 — Spring Framework RCE |

---

## 🌐 Web Application Security (19 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 34 | CORS Misconfiguration | Tests for insecure Cross-Origin Resource Sharing |
| 35 | Clickjacking | Missing X-Frame-Options / frame-ancestors CSP |
| 36 | HTTP Request Smuggling | CL.TE and TE.CL desync attacks |
| 37 | H2C Smuggling | HTTP/2 Cleartext protocol smuggling |
| 38 | Cache Poisoning | Web cache poisoning via unkeyed headers |
| 39 | Web Cache Deception | Tricking caches to store sensitive responses |
| 40 | WebSocket Hijacking | Cross-Site WebSocket Hijacking (CSWSH) |
| 41 | Race Condition Scanner | TOCTOU and race-window exploitation |
| 42 | Prototype Pollution | JavaScript prototype chain pollution |
| 43 | CRLF Injection | HTTP header injection via carriage return |
| 44 | Host Header Injection | Password reset poisoning, cache poisoning |
| 45 | Open Redirect | Unvalidated redirects for phishing |
| 46 | Reverse Tabnabbing | `target="_blank"` without `rel=noopener` |
| 47 | SSI Injection | Server-Side Includes injection |
| 48 | XSLT Injection | XSL Transformation injection |
| 49 | CSV Injection | Formula injection in exported CSV/Excel |
| 50 | RPO Scanner | Relative Path Overwrite attacks |
| 51 | ESI Injection | Edge Side Includes injection |
| 52 | Dangling Markup | Dangling markup injection for data exfiltration |
| 53 | HPP Scanner | HTTP Parameter Pollution attacks |

---

## 🔐 Authentication & Session (7 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 54 | JWT Security Analysis | JWT signature bypass, algorithm confusion, key brute force |
| 55 | JWT Forge Engine | Attempts to forge valid JWT tokens |
| 56 | OAuth2 Chain Testing | Full OAuth2 flow testing for misconfigurations |
| 57 | Session Fixation | Tests if sessions can be fixed/hijacked |
| 58 | BOLA/BFLA (IDOR) | Broken Object Level / Function Level Authorization |
| 59 | Password Spray | Common password testing against login forms |
| 60 | Brute Force Detection | Login brute force with rate limit detection |

---

## ☁️ Cloud & Infrastructure (10 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 61 | AWS S3 Bucket Scanner | Discovers and tests open S3 buckets |
| 62 | S3 Bucket Brute Force | Dictionary-based S3 bucket name discovery |
| 63 | Cloud Metadata SSRF | EC2/GCP/Azure metadata service access via SSRF |
| 64 | SSRF Port Scanner | Internal network scanning via SSRF |
| 65 | Kubernetes (K8s) Scanner | K8s API, dashboard, and secret exposure |
| 66 | Docker API Scanner | Exposed Docker daemon API detection |
| 67 | Firebase Misconfiguration | Open Firebase Realtime Database detection |
| 68 | Cloud IAM Privilege Escalation | AWS/GCP IAM misconfiguration checks |
| 69 | Cloud Bucket Discovery | Generic cloud storage bucket finder |
| 70 | MinIO Leak | MinIO object storage exposure detection |

---

## 🏢 CMS Detection & Exploitation (10 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 71 | WordPress Scanner | Plugin enumeration, user detection, known CVEs |
| 72 | Drupal RCE | Drupalgeddon and Drupal-specific exploits |
| 73 | Joomla Scanner | Joomla version detection and known vulnerabilities |
| 74 | Magento Scanner | Magento e-commerce platform vulnerabilities |
| 75 | Shopify Misconfiguration | Shopify store security misconfigurations |
| 76 | Laravel Debug | Laravel debug mode and sensitive data exposure |
| 77 | Django Debug | Django debug page information disclosure |
| 78 | Spring Boot Actuator | Exposed Spring Boot management endpoints |
| 79 | Admin Panel Finder | Discovers admin login pages |
| 80 | Ultra Admin Discovery | Deep admin panel enumeration with 500+ paths |

---

## 🖥️ Enterprise & Server Software (25 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 81 | Jenkins CI | Exposed Jenkins instances, unauthenticated script console |
| 82 | Elasticsearch | Open Elasticsearch cluster detection |
| 83 | Apache Tomcat Manager | Default credentials and manager exposure |
| 84 | Oracle WebLogic RCE | WebLogic deserialization and SSRF exploits |
| 85 | SAP Recon | SAP ICM SSRF (CVE-2020-6287) |
| 86 | Microsoft Exchange | ProxyShell, ProxyLogon exploit detection |
| 87 | VMware RCE | vCenter and ESXi vulnerability detection |
| 88 | F5 BIG-IP RCE | F5 TMUI RCE (CVE-2020-5902) |
| 89 | Jira RCE | Atlassian Jira known exploit detection |
| 90 | Confluence RCE | Confluence OGNL injection and RCE |
| 91 | Citrix RCE | Citrix ADC/Gateway path traversal |
| 92 | SonarQube | Open SonarQube instance detection |
| 93 | Grafana LFI | Grafana arbitrary file read (CVE-2021-43798) |
| 94 | Redis RCE | Exposed Redis instance exploitation |
| 95 | Memcached | Open Memcached service detection |
| 96 | Gitea RCE | Gitea remote code execution |
| 97 | Zabbix Bypass | Zabbix authentication bypass |
| 98 | JBoss RCE | JBoss/WildFly exploitation |
| 99 | GlassFish LFI | GlassFish file disclosure |
| 100 | Apache Solr RCE | Solr RemoteStreaming and Velocity RCE |
| 101 | Struts RCE | Apache Struts OGNL injection |
| 102 | Nginx Alias Traversal | Nginx alias path traversal |
| 103 | Hadoop RCE | Exposed Hadoop YARN RCE |
| 104 | Pulse VPN | Pulse Secure VPN file read |
| 105 | ColdFusion LFI | Adobe ColdFusion file disclosure |

---

## 🔒 Security Headers & Protocols (5 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 106 | Email Security (SPF/DKIM/DMARC) | Validates email authentication records |
| 107 | Security Headers Audit | CSP, HSTS, X-Content-Type, Referrer-Policy |
| 108 | Server Protocol Detection | HTTP/2, HTTP/3, TLS version detection |
| 109 | WebDAV Methods | Dangerous HTTP methods (PUT, DELETE) detection |
| 110 | IIS Shortname Scanner | IIS 8.3 filename enumeration |

---

## 🤖 Advanced & AI-Powered (8 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 111 | WAF Detection | Identifies and fingerprints Web Application Firewalls |
| 112 | WAF ML Bypass | Machine learning-based WAF evasion techniques |
| 113 | Zero-Day Pattern Detection | Heuristic-based unknown vulnerability detection |
| 114 | AI Vulnerability Prediction | ML model for vulnerability likelihood scoring |
| 115 | Auto CVE Exploit Engine | Automated exploitation of known CVEs (2023-2025) |
| 116 | Supply Chain Auditor | Third-party dependency and library vulnerability scanning |
| 117 | PHP Object Injection | Unsafe PHP deserialization detection |
| 118 | Pickle Injection | Python pickle deserialization exploitation |

---

## 🔗 API & GraphQL (4 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 119 | GraphQL Endpoint Discovery | Finds exposed GraphQL endpoints |
| 120 | GraphQL Introspection | Dumps GraphQL schemas via introspection |
| 121 | API Swagger Discovery | Finds exposed API documentation (Swagger/OpenAPI) |
| 122 | Broken Link Hijacking | Discovers hijackable broken external links |

---

## 🔎 Source & Version Control (2 modules)

| # | Module | Description |
|:-:|--------|-------------|
| 123 | Git Exposure | Exposed `.git` directories and repository files |
| 124 | 403 Bypass | Bypasses 403 Forbidden responses using various techniques |

---

## 📊 OWASP Top 10 Coverage

| OWASP Category | Snakebite Modules |
|---|---|
| A01 - Broken Access Control | BOLA/BFLA, IDOR, 403 Bypass, Admin Panel Finder |
| A02 - Cryptographic Failures | JWT Analysis, TLS Detection, Email Security |
| A03 - Injection | SQLi, XSS, RCE, SSTI, LFI, XXE, NoSQL, LDAP, XPath, OS Cmd |
| A04 - Insecure Design | Race Conditions, Cache Deception, Prototype Pollution |
| A05 - Security Misconfiguration | CORS, Security Headers, Cloud Misconfig, Firebase, CMS |
| A06 - Vulnerable Components | CVE Engine, Supply Chain Auditor, Log4Shell, Spring4Shell |
| A07 - Auth Failures | JWT Forge, OAuth2, Session Fixation, Brute Force |
| A08 - Data Integrity Failures | Deserialization (PHP/Java/Python), SSTI |
| A09 - Logging Failures | Sensitive File Finder, Debug Mode Detection |
| A10 - SSRF | Cloud Metadata SSRF, SSRF Port Scanner |

---

[← Usage Guide](Usage-Guide) | [Next: Scan Profiles →](Scan-Profiles)
