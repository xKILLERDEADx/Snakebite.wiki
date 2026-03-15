# 🔌 Plugin Development

Build your own custom security modules for Snakebite. This guide covers the plugin architecture, development workflow, and best practices.

---

## 🏗️ Architecture Overview

Snakebite uses a **modular plugin architecture** where each security module is an independent unit that:
- Receives target information (URL, headers, cookies)
- Performs its specific security test
- Returns structured results (severity, description, evidence)

```
┌─────────────────────────────────────────┐
│            Snakebite Core               │
│                                         │
│  ┌─────────┐  ┌─────────┐  ┌────────┐   │
│  │  Recon  │  │ Inject  │  │  CMS   │   │
│  │ Modules │  │ Modules │  │ Modules│   │
│  └─────────┘  └─────────┘  └────────┘   │
│                                         │
│  ┌─────────┐  ┌─────────┐  ┌────────┐   │
│  │  Cloud  │  │  Auth   │  │ Custom │   │
│  │ Modules │  │ Modules │  │ Plugins│   │
│  └─────────┘  └─────────┘  └────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

---

## 📝 Plugin Structure

Every Snakebite plugin follows this standard structure:

```python
"""
Module: Custom Module Name
Category: recon | injection | web | auth | cloud | cms | advanced
Author: Your Name
"""

import asyncio
import aiohttp

# Module metadata
MODULE_NAME = "Custom Module Name"
MODULE_CATEGORY = "recon"
MODULE_SEVERITY = "medium"       # info, low, medium, high, critical
MODULE_DESCRIPTION = "What this module does"

async def run(target_url, session, options=None):
    """
    Main entry point for the module.
    
    Args:
        target_url (str): The target URL to test
        session (aiohttp.ClientSession): Shared HTTP session
        options (dict): Additional options (cookies, headers, proxy, etc.)
    
    Returns:
        list: List of finding dictionaries
    """
    findings = []
    
    try:
        # Your security testing logic here
        async with session.get(target_url) as response:
            body = await response.text()
            
            # Example: Check for sensitive information
            if "DEBUG = True" in body:
                findings.append({
                    "type": MODULE_NAME,
                    "severity": "high",
                    "url": target_url,
                    "description": "Debug mode is enabled in production",
                    "evidence": "DEBUG = True found in response",
                    "remediation": "Disable debug mode in production settings",
                    "cve": None
                })
    
    except asyncio.TimeoutError:
        pass  # Handle timeout gracefully
    except Exception as e:
        pass  # Handle errors gracefully
    
    return findings
```

---

## 📦 Finding Object Format

Each finding returned by your plugin should be a dictionary with these fields:

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `type` | string | ✅ | Module/vulnerability name |
| `severity` | string | ✅ | `info`, `low`, `medium`, `high`, `critical` |
| `url` | string | ✅ | Affected URL |
| `description` | string | ✅ | Human-readable description of the finding |
| `evidence` | string | ✅ | Proof/evidence of the vulnerability |
| `remediation` | string | ❌ | Suggested fix |
| `cve` | string | ❌ | CVE identifier (e.g. `CVE-2024-1234`) |

### Severity Guidelines

| Severity | When to Use | Examples |
|:--------:|-------------|---------|
| **Critical** | RCE, authentication bypass, data breach | SQLi, RCE, Admin bypass |
| **High** | Significant data exposure, privilege escalation | XSS (stored), IDOR, LFI |
| **Medium** | Moderate risk, requires specific conditions | CORS, Clickjacking, CSRF |
| **Low** | Information disclosure, minor issues | Version disclosure, missing headers |
| **Info** | Informational, no direct security impact | Technology detected, DNS records |

---

## 🛠️ Development Examples

### Example 1: Header Security Checker

```python
"""
Module: Custom Header Checker
Category: web
Author: Your Name
"""

MODULE_NAME = "Custom Header Checker"
MODULE_CATEGORY = "web"

SECURITY_HEADERS = {
    "Strict-Transport-Security": "high",
    "Content-Security-Policy": "medium",
    "X-Content-Type-Options": "low",
    "X-Frame-Options": "medium",
    "Referrer-Policy": "low",
    "Permissions-Policy": "low"
}

async def run(target_url, session, options=None):
    findings = []
    
    try:
        async with session.get(target_url) as response:
            for header, severity in SECURITY_HEADERS.items():
                if header.lower() not in [h.lower() for h in response.headers]:
                    findings.append({
                        "type": MODULE_NAME,
                        "severity": severity,
                        "url": target_url,
                        "description": f"Missing security header: {header}",
                        "evidence": f"Header '{header}' not found in response",
                        "remediation": f"Add the '{header}' header to your server configuration"
                    })
    except Exception:
        pass
    
    return findings
```

### Example 2: Exposed Environment File Scanner

```python
"""
Module: Env File Scanner
Category: recon
Author: Your Name
"""

MODULE_NAME = "Env File Scanner"
MODULE_CATEGORY = "recon"

ENV_PATHS = [
    "/.env",
    "/.env.backup",
    "/.env.local",
    "/.env.production",
    "/.env.staging",
    "/env.js",
    "/config.json",
    "/config.yml",
    "/.aws/credentials",
    "/wp-config.php.bak"
]

async def run(target_url, session, options=None):
    findings = []
    base_url = target_url.rstrip("/")
    
    for path in ENV_PATHS:
        try:
            async with session.get(f"{base_url}{path}") as response:
                if response.status == 200:
                    body = await response.text()
                    # Check if it looks like actual config data
                    indicators = ["DB_", "API_KEY", "SECRET", "PASSWORD", "TOKEN", "AWS_"]
                    if any(ind in body.upper() for ind in indicators):
                        findings.append({
                            "type": MODULE_NAME,
                            "severity": "critical",
                            "url": f"{base_url}{path}",
                            "description": f"Exposed configuration file: {path}",
                            "evidence": f"File accessible at {path} with sensitive data indicators",
                            "remediation": "Block access to configuration files via web server rules"
                        })
        except Exception:
            continue
    
    return findings
```

### Example 3: Technology Version Checker

```python
"""
Module: Version Disclosure Scanner
Category: recon
Author: Your Name
"""

import re

MODULE_NAME = "Version Disclosure"
MODULE_CATEGORY = "recon"

async def run(target_url, session, options=None):
    findings = []
    
    try:
        async with session.get(target_url) as response:
            # Check Server header
            server = response.headers.get("Server", "")
            if re.search(r"\d+\.\d+", server):
                findings.append({
                    "type": MODULE_NAME,
                    "severity": "low",
                    "url": target_url,
                    "description": "Server version disclosed in headers",
                    "evidence": f"Server: {server}",
                    "remediation": "Remove version information from the Server header"
                })
            
            # Check X-Powered-By header
            powered_by = response.headers.get("X-Powered-By", "")
            if powered_by:
                findings.append({
                    "type": MODULE_NAME,
                    "severity": "low",
                    "url": target_url,
                    "description": "Technology stack disclosed via X-Powered-By header",
                    "evidence": f"X-Powered-By: {powered_by}",
                    "remediation": "Remove the X-Powered-By header from server responses"
                })
    except Exception:
        pass
    
    return findings
```

---

## ✅ Best Practices

### Do's ✅
- **Handle errors gracefully** — never let your plugin crash the entire scan
- **Use async/await** — Snakebite's async architecture depends on non-blocking code
- **Set appropriate severity** — don't inflate severity for attention
- **Include remediation** — help users fix what you find
- **Respect timeouts** — use the session timeout, don't override it
- **Return empty list** if nothing found — never return `None`

### Don'ts ❌
- **Don't use `requests`** — use `aiohttp` (`session` is already provided)
- **Don't make excessive requests** — keep request count reasonable
- **Don't store sensitive data** — findings should have evidence, not full leaked data
- **Don't ignore the proxy setting** — the shared session already handles this
- **Don't use `print()`** — use the verbose logging mechanism instead

---

## 🧪 Testing Your Plugin

1. **Test with a known-vulnerable target** (like DVWA or HackTheBox):
   ```powershell
   .\Snakebite.exe -u http://localhost:8080 -v
   ```

2. **Check the output reports** — verify your findings appear correctly in JSON, HTML, and TXT reports

3. **Test error handling** — try against targets that timeout, return errors, or have WAFs

---

## 🤝 Contributing Plugins

Want to contribute your plugin to the official Snakebite repository?

1. Ensure it follows the standard structure above
2. Test thoroughly against multiple targets
3. Write clear module metadata (name, category, author)
4. Open a [Pull Request](https://github.com/xKILLERDEADx/Snakebite/pulls) with:
   - Plugin file
   - Brief description of what it tests
   - Example output

---

[← API Integration](API-Integration) | [Next: Troubleshooting →](Troubleshooting)
