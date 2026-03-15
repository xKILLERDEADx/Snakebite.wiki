# ⚙️ Scan Profiles

Snakebite includes **4 scan profiles** to balance speed, coverage, and stealth based on your use case.

---

## 📊 Profile Comparison

| Feature | 🥷 Stealth | ⚡ Light | 🎯 Standard | 💀 Aggressive |
|---------|:--------:|:------:|:---------:|:-----------:|
| **Speed** | 🐢 Slow | 🚀 Fast | ⚖️ Balanced | 🔥 Maximum |
| **Coverage** | Passive Only | Core Modules | All Modules | Everything + Brute Force |
| **Detection Risk** | 🟢 Minimal | 🟡 Low | 🟠 Medium | 🔴 High |
| **Default Threads** | 5 | 25 | 50 | 100 |
| **Recon** | ✅ Passive | ✅ Full | ✅ Full | ✅ Full + Deep |
| **Injection Tests** | ❌ | ✅ Basic | ✅ Full | ✅ Full + Aggressive |
| **CMS Scanning** | ❌ | ✅ Detection | ✅ Full | ✅ Full + Exploits |
| **CVE Exploits** | ❌ | ❌ | ✅ Detection | ✅ Active Exploitation |
| **WAF Bypass** | ❌ | ❌ | ✅ Detection | ✅ ML Bypass |
| **Brute Force** | ❌ | ❌ | ❌ | ✅ Enabled |
| **Use Case** | Avoid IDS/WAF | Quick Check | Daily Scanning | Full Pentest |

---

## 🥷 Stealth Profile

**Command:**
```powershell
.\Snakebite.exe -u https://target.com --profile stealth
```

**What it does:**
- Only runs **passive reconnaissance** modules
- No active injection testing or exploit attempts
- Minimal HTTP requests to avoid WAF/IDS detection
- Uses slow, randomized request timing
- No brute force or aggressive scanning

**Best for:**
- 🕵️ Initial reconnaissance on sensitive targets
- 🛡️ Targets with aggressive WAF/IDS
- 📋 Passive information gathering
- 🏢 Corporate environments where you need to stay under the radar

**Modules included:**
- DNS Records, GeoIP, Reverse IP
- Subdomain Enumeration (CT only, no brute force)
- Technology Fingerprinting
- Wayback Machine
- Security Headers Audit
- Certificate Analysis

**Pro tip:** Combine with Tor for maximum anonymity:
```powershell
.\Snakebite.exe -u https://target.com --profile stealth --proxy socks5://127.0.0.1:9050 -t 3
```

---

## ⚡ Light Profile

**Command:**
```powershell
.\Snakebite.exe -u https://target.com --profile light
```

**What it does:**
- Runs full reconnaissance + core vulnerability tests
- Tests for the most common and critical vulnerabilities
- Skips advanced exploits and brute force
- Fast turnaround for quick assessments

**Best for:**
- 🐛 Bug bounty hunting (quick wins)
- ✅ Pre-deployment security checks
- ⏱️ Time-limited assessments
- 🔄 CI/CD pipeline integration

**Modules included:**
- All Recon modules
- SQL Injection (Error + Blind)
- Cross-Site Scripting (Reflected + DOM)
- CORS, Clickjacking, Open Redirect
- CMS Detection (WordPress, Drupal, Joomla)
- Sensitive File Finder
- JS Secret Scanner
- Security Headers

**Estimated scan time:** 2-5 minutes per target

---

## 🎯 Standard Profile (Default)

**Command:**
```powershell
.\Snakebite.exe -u https://target.com --profile standard
# or simply (standard is the default)
.\Snakebite.exe -u https://target.com
```

**What it does:**
- Runs **all modules** except brute force
- Comprehensive vulnerability assessment
- Tests for all OWASP Top 10 categories
- CVE detection (passive, no active exploitation)
- WAF detection without bypass attempts

**Best for:**
- 🎯 Daily vulnerability scanning
- 📊 Professional security assessments
- 🏆 Thorough bug bounty hunting
- 📝 Compliance checking

**Modules included:**
- Everything from Light profile, plus:
- All injection types (SQLi, RCE, SSTI, LFI, XXE, etc.)
- All web application tests (Smuggling, Race Conditions, etc.)
- JWT/OAuth2 analysis
- Cloud security scanning
- All CMS + Enterprise scanning
- AI vulnerability prediction
- Supply chain auditing

**Estimated scan time:** 10-20 minutes per target

---

## 💀 Aggressive Profile

**Command:**
```powershell
.\Snakebite.exe -u https://target.com --profile aggressive
```

**What it does:**
- Runs **every single module** at maximum intensity
- Active CVE exploitation (2023-2025)
- WAF ML bypass attempts
- Brute force enabled (admin panels, S3 buckets, subdomains)
- Maximum concurrent threads
- Deep crawling and fuzzing

**Best for:**
- 💀 Full penetration testing (authorized targets only)
- 🔴 Red team engagements
- 🔍 Comprehensive security audits
- 🧪 Lab/CTF environments

**Modules included:**
- All 122+ modules
- Auto CVE Exploit Engine (active exploitation)
- WAF ML Bypass
- Password Spray & Brute Force
- S3 Bucket Brute Force
- Subdomain Brute Force
- Ultra Admin Discovery (500+ paths)
- Ghost RCE (time-based)
- Zero-Day Pattern Detection

**Estimated scan time:** 30-60+ minutes per target

> ⚠️ **WARNING:** This profile is **extremely noisy**. Use only on targets where you have explicit written authorization. It **will** trigger WAF/IDS alerts.

---

## 🔧 Custom Combinations

You can combine profiles with other flags for fine-tuned control:

### Stealth + Proxy
```powershell
.\Snakebite.exe -u https://target.com --profile stealth --proxy socks5://127.0.0.1:9050 -t 3 --timeout 30
```

### Light + Authenticated
```powershell
.\Snakebite.exe -u https://target.com --profile light --cookie "session=abc123" --header "Authorization: Bearer TOKEN"
```

### Aggressive + All APIs
```powershell
.\Snakebite.exe -u https://target.com --profile aggressive --shodan-key "KEY" --vt-key "KEY" --github-token "TOKEN" --discord-webhook "URL"
```

### Standard + Custom Wordlist
```powershell
.\Snakebite.exe -u https://target.com --profile standard --wordlist custom_paths.txt -t 75
```

---

## 📋 Choosing the Right Profile

```
┌─────────────────────────────────────────────┐
│          Which profile should I use?         │
├─────────────────────────────────────────────┤
│                                             │
│  Need to stay hidden?                       │
│  └── YES → 🥷 stealth                       │
│                                             │
│  Quick check / CI-CD?                       │
│  └── YES → ⚡ light                         │
│                                             │
│  Regular security scan?                     │
│  └── YES → 🎯 standard                      │
│                                             │
│  Full pentest with auth?                    │
│  └── YES → 💀 aggressive                    │
│                                             │
└─────────────────────────────────────────────┘
```

---

[← Module Reference](Module-Reference) | [Next: API Integration →](API-Integration)
