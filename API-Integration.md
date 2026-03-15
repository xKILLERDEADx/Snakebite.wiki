# 🔑 API Integration

Snakebite supports integration with external APIs to enhance reconnaissance, threat intelligence, and secret scanning. All API keys are passed via command-line flags.

---

## 📋 Supported APIs

| API | Flag | Purpose | Free Tier |
|-----|------|---------|:---------:|
| Shodan | `--shodan-key` | Open ports, services, CVE data | ✅ Limited |
| VirusTotal | `--vt-key` | Malware, reputation, domain analysis | ✅ 4 req/min |
| GitHub | `--github-token` | Leaked secrets in public repos | ✅ 5000 req/hr |

---

## 🔍 Shodan Integration

[Shodan](https://www.shodan.io) is the world's first search engine for internet-connected devices. When integrated, Snakebite uses Shodan to:
- Discover open ports and services
- Identify running software versions
- Find known CVEs for detected services
- Map the target's internet-facing infrastructure

### Getting Your API Key
1. Create a free account at [shodan.io](https://account.shodan.io/register)
2. Go to [My Account](https://account.shodan.io/)
3. Copy your **API Key**

### Usage
```powershell
.\Snakebite.exe -u https://target.com --shodan-key "YOUR_SHODAN_API_KEY"
```

### What You Get
| Without Shodan | With Shodan |
|:-:|:-:|
| Basic port scan | Comprehensive port + service map |
| No CVE data | Known CVEs for detected services |
| Manual recon | Automated infrastructure mapping |
| Limited banner info | Full service banners and versions |

### Free vs Paid
| Feature | Free | Membership ($49/mo) |
|---------|:----:|:-------------------:|
| API Queries | 100/month | Unlimited |
| Scan Credits | 0 | 5000+ |
| Results | Limited | Full |
| Filters | Basic | Advanced |

> 💡 **Tip:** The free tier is usually enough for individual bug bounty hunters. Get a paid plan if you do professional pentesting.

---

## 🛡️ VirusTotal Integration

[VirusTotal](https://www.virustotal.com) analyzes files and URLs for malware and malicious content. When integrated, Snakebite uses VirusTotal to:
- Check the target domain's reputation across 70+ antivirus engines
- Detect known malware hosting
- Analyze SSL certificates
- Discover related domains and IPs

### Getting Your API Key
1. Create a free account at [virustotal.com](https://www.virustotal.com/gui/join-us)
2. Go to your [API Key page](https://www.virustotal.com/gui/my-apikey)
3. Copy your **API Key**

### Usage
```powershell
.\Snakebite.exe -u https://target.com --vt-key "YOUR_VIRUSTOTAL_API_KEY"
```

### What You Get
| Without VirusTotal | With VirusTotal |
|:-:|:-:|
| No malware checks | 70+ AV engine analysis |
| No reputation data | Domain reputation score |
| Basic recon | Enhanced threat intelligence |
| No certificate analysis | SSL/TLS certificate details |

### Rate Limits
| Plan | Requests/Minute | Requests/Day |
|------|:---:|:---:|
| Free | 4 | 500 |
| Premium | 30 | 10,000+ |

> 💡 **Tip:** Free tier is sufficient for most scans. Snakebite handles rate limiting automatically.

---

## 🔐 GitHub Token Integration

Snakebite uses GitHub's API to scan for leaked secrets, API keys, and sensitive data in public repositories associated with the target.

### What It Scans For
- AWS Access Keys and Secrets
- Private SSH/PGP Keys
- Database connection strings
- API tokens (Stripe, SendGrid, Twilio, etc.)
- OAuth tokens and client secrets
- Hardcoded passwords
- Internal URLs and endpoints

### Getting Your Token
1. Go to [GitHub Settings → Developer Settings → Personal Access Tokens](https://github.com/settings/tokens)
2. Click **"Generate new token (classic)"**
3. Select scopes: `public_repo` (read-only access to public repos is sufficient)
4. Click **Generate token**
5. Copy the token (starts with `ghp_`)

### Usage
```powershell
.\Snakebite.exe -u https://target.com --github-token "ghp_YOUR_GITHUB_TOKEN"
```

### What You Get
| Without GitHub Token | With GitHub Token |
|:-:|:-:|
| No secret scanning | Leaked API keys detection |
| No code analysis | Source code leak discovery |
| API rate limited (60/hr) | Higher rate limit (5000/hr) |
| No commit history | Exposed secrets in commit history |

> ⚠️ **Note:** Without a token, GitHub API allows only 60 unauthenticated requests per hour. With a token, you get 5,000 requests per hour.

---

## 🔔 Notification Webhooks

### Telegram Bot Setup

1. Open Telegram and message [@BotFather](https://t.me/BotFather)
2. Send `/newbot` and follow the prompts
3. Copy the **Bot Token** (e.g. `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)
4. Start a chat with your bot and send any message
5. Get your Chat ID: `https://api.telegram.org/bot<TOKEN>/getUpdates`

```powershell
.\Snakebite.exe -u https://target.com --telegram-token "BOT_TOKEN:CHAT_ID"
```

### Discord Webhook Setup

1. Open Discord → Go to your server
2. **Server Settings → Integrations → Webhooks**
3. Click **New Webhook**
4. Choose the channel and copy the **Webhook URL**

```powershell
.\Snakebite.exe -u https://target.com --discord-webhook "https://discord.com/api/webhooks/1234/abcdef"
```

### Blind Callback Webhook

For detecting blind XSS, SSRF, and out-of-band vulnerabilities:

1. Use a callback server like:
   - [Burp Collaborator](https://portswigger.net/burp/documentation/collaborator)
   - [Interactsh](https://app.interactsh.com)
   - Your own server

```powershell
.\Snakebite.exe -u https://target.com --webhook "https://your-callback-server.com/endpoint"
```

---

## 🚀 Using All APIs Together

For maximum coverage, combine all available APIs:

```powershell
.\Snakebite.exe -u https://target.com ^
  --shodan-key "SHODAN_KEY" ^
  --vt-key "VIRUSTOTAL_KEY" ^
  --github-token "ghp_GITHUB_TOKEN" ^
  --telegram-token "BOT_TOKEN:CHAT_ID" ^
  --discord-webhook "https://discord.com/api/webhooks/..." ^
  --webhook "https://callback-server.com" ^
  --profile aggressive
```

> 💡 **Linux version** — use `\` instead of `^` for line continuation:
> ```bash
> ./snakebite-linux -u https://target.com \
>   --shodan-key "SHODAN_KEY" \
>   --vt-key "VIRUSTOTAL_KEY" \
>   --github-token "ghp_GITHUB_TOKEN" \
>   --profile aggressive
> ```

---

## 🔒 API Key Security Best Practices

1. **Never commit API keys** to version control
2. **Use environment variables** when possible:
   ```powershell
   $env:SHODAN_KEY = "your_key"
   .\Snakebite.exe -u https://target.com --shodan-key $env:SHODAN_KEY
   ```
3. **Rotate keys regularly** — especially if you share your terminal/scan logs
4. **Use minimal scopes** — GitHub token only needs `public_repo`
5. **Monitor API usage** — Check your dashboards for unauthorized usage

---

[← Scan Profiles](Scan-Profiles) | [Next: Plugin Development →](Plugin-Development)
