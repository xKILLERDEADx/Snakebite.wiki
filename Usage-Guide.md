# 🚀 Usage Guide

This guide covers everything you need to know about running Snakebite scans effectively.

---

## 📋 Command Syntax

```
Snakebite.exe [OPTIONS]
```

> 💡 On Linux, replace `Snakebite.exe` with `./snakebite-linux` (or `snakebite` if installed system-wide).

---

## ⚙️ All Available Options

| Flag | Short | Description | Default |
|------|:-----:|-------------|:-------:|
| `--url` | `-u` | Target URL to scan | *Required* |
| `--threads` | `-t` | Number of concurrent connections | `50` |
| `--output` | `-o` | Custom output filename | Auto-generated |
| `--verbose` | `-v` | Enable detailed debug logging | Off |
| `--proxy` | — | Route traffic through HTTP/SOCKS proxy | None |
| `--timeout` | — | Request timeout in seconds | `15` |
| `--profile` | — | Scan profile: `light`, `standard`, `full`, `stealth` | `standard` |
| `--cookie` | — | Authentication cookie string | None |
| `--header` | — | Custom HTTP header | None |
| `--wordlist` | — | Custom wordlist file for fuzzing | Built-in |
| `--webhook` | — | Callback URL for blind XSS/SSRF detection | None |
| `--telegram-token` | — | Telegram bot token for real-time alerts | None |
| `--discord-webhook` | — | Discord webhook URL for notifications | None |
| `--shodan-key` | — | Shodan API key for enhanced recon | None |
| `--vt-key` | — | VirusTotal API key for malware checks | None |
| `--github-token` | — | GitHub token for secret/leak scanning | None |
| `--diff` | — | Compare two previous scan reports | None |

---

## 🎯 Basic Scans

### Simple Target Scan
```powershell
.\Snakebite.exe -u https://target.com
```
Runs a **standard** profile scan with default settings (50 threads, 15s timeout).

### Scan with Verbose Output
```powershell
.\Snakebite.exe -u https://target.com -v
```
Shows detailed module-by-module progress and debug information.

### Custom Output Filename
```powershell
.\Snakebite.exe -u https://target.com -o my_report
```
Saves reports as `my_report.json`, `my_report.html`, and `my_report.txt`.

---

## 🔧 Advanced Scans

### Authenticated Scanning
Scan behind login using session cookies:
```powershell
.\Snakebite.exe -u https://target.com --cookie "session=abc123; token=xyz789"
```

### Custom Headers
Add authorization or custom headers:
```powershell
.\Snakebite.exe -u https://target.com --header "Authorization: Bearer eyJhbGciOi..."
```

### Through a Proxy (Burp Suite)
Route all traffic through Burp Suite or any HTTP proxy:
```powershell
.\Snakebite.exe -u https://target.com --proxy http://127.0.0.1:8080
```

### SOCKS Proxy (Tor Network)
```powershell
.\Snakebite.exe -u https://target.com --proxy socks5://127.0.0.1:9050
```

### Custom Timeout
Increase timeout for slow targets:
```powershell
.\Snakebite.exe -u https://target.com --timeout 30
```

### Custom Thread Count
Reduce threads for stealth or increase for speed:
```powershell
# Fewer threads (stealthier)
.\Snakebite.exe -u https://target.com -t 10

# More threads (faster, noisier)
.\Snakebite.exe -u https://target.com -t 100
```

### Custom Wordlist
Use your own wordlist for directory/file fuzzing:
```powershell
.\Snakebite.exe -u https://target.com --wordlist C:\wordlists\dirbuster.txt
```

---

## 🔔 Real-Time Alerts

### Telegram Notifications
Get scan findings delivered to your Telegram:
```powershell
.\Snakebite.exe -u https://target.com --telegram-token "BOT_TOKEN:CHAT_ID"
```

### Discord Notifications
Send findings to a Discord channel:
```powershell
.\Snakebite.exe -u https://target.com --discord-webhook "https://discord.com/api/webhooks/..."
```

### Blind Callback (XSS/SSRF)
Set up a webhook URL to detect blind vulnerabilities:
```powershell
.\Snakebite.exe -u https://target.com --webhook "https://your-callback.burpcollaborator.net"
```

---

## 🔍 API-Enhanced Scanning

### Shodan Integration
Enrich reconnaissance with Shodan data:
```powershell
.\Snakebite.exe -u https://target.com --shodan-key "YOUR_SHODAN_API_KEY"
```

### VirusTotal Integration
Check target reputation and malware status:
```powershell
.\Snakebite.exe -u https://target.com --vt-key "YOUR_VT_API_KEY"
```

### GitHub Token (Secret Scanning)
Scan for leaked credentials in public repos:
```powershell
.\Snakebite.exe -u https://target.com --github-token "ghp_YOUR_TOKEN"
```

### All APIs Combined
```powershell
.\Snakebite.exe -u https://target.com --shodan-key "SHODAN_KEY" --vt-key "VT_KEY" --github-token "ghp_TOKEN"
```

---

## 📊 Scan Profiles

```powershell
# Stealth — passive only, avoids detection
.\Snakebite.exe -u https://target.com --profile stealth

# Light — quick assessment, core modules only
.\Snakebite.exe -u https://target.com --profile light

# Standard — balanced coverage (default)
.\Snakebite.exe -u https://target.com --profile standard

# Aggressive — maximum coverage, full pentest mode
.\Snakebite.exe -u https://target.com --profile aggressive
```

> 📖 See [Scan Profiles](Scan-Profiles) for detailed breakdown of each profile.

---

## 📝 Report Formats

Every scan automatically generates reports in **three formats**:

| Format | File | Use Case |
|:------:|:----:|----------|
| 📄 **JSON** | `report_target_timestamp.json` | Automation, CI/CD integration, parsing |
| 🌐 **HTML** | `dashboard_target_timestamp.html` | Interactive browser-based dashboard with severity filters |
| 📃 **TXT** | `report_target_timestamp.txt` | Quick plaintext overview of all findings |

### Report Contents
Each report includes:
- **Reconnaissance data** — IP, Server, WAF detection, open ports
- **Vulnerability summary** — Counts by severity (Critical / High / Medium / Low)
- **Security grade** — Overall security rating
- **Detailed findings** — Each vulnerability with module name, type, affected URL, and CVE reference
- **CMS analysis** — Detected content management systems

### Comparing Reports
Compare two scan reports to track changes over time:
```powershell
.\Snakebite.exe --diff report_old.json report_new.json
```

---

## 🎯 Real-World Examples

### Bug Bounty Quick Scan
```powershell
.\Snakebite.exe -u https://target.com --profile light -v
```

### Full Penetration Test
```powershell
.\Snakebite.exe -u https://target.com --profile aggressive --timeout 30 -t 100 -o pentest_report
```

### Stealth Recon (Avoid WAF/IDS)
```powershell
.\Snakebite.exe -u https://target.com --profile stealth -t 5 --timeout 30 --proxy socks5://127.0.0.1:9050
```

### Authenticated API Scan
```powershell
.\Snakebite.exe -u https://api.target.com --header "Authorization: Bearer TOKEN" --cookie "session=abc" --profile full
```

### CI/CD Integration Scan
```powershell
.\Snakebite.exe -u https://staging.target.com --profile light -o ci_scan --discord-webhook "https://discord.com/api/webhooks/..."
```

---

[← Installation Guide](Installation-Guide) | [Next: Module Reference →](Module-Reference)
