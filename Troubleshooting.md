# ❓ Troubleshooting

Common issues and how to fix them. If your issue isn't listed here, [open an issue](https://github.com/xKILLERDEADx/Snakebite/issues).

---

## 🪟 Windows Issues

### Snakebite.exe won't run / "Windows protected your PC"

**Cause:** Windows SmartScreen blocks unsigned executables.

**Fix:**
1. Click **"More info"** on the SmartScreen popup
2. Click **"Run anyway"**

Or permanently whitelist:
1. Right-click `Snakebite.exe` → **Properties**
2. At the bottom, check ✅ **"Unblock"**
3. Click **Apply** → **OK**

---

### Windows Defender deletes Snakebite.exe

**Cause:** Antivirus false positive — security tools commonly get flagged because they contain scanning/exploitation capabilities.

**Fix:**
1. Open **Windows Security** → **Virus & threat protection**
2. Click **"Protection history"** → Find the Snakebite detection
3. Click **Actions** → **Allow on device**

Or add a folder exclusion:
1. **Virus & threat protection** → **Manage settings**
2. Scroll to **Exclusions** → **Add or remove exclusions**
3. **Add an exclusion** → **Folder** → Select your Snakebite folder

---

### PowerShell says "not recognized as a cmdlet"

**Cause:** You're not in the correct directory, or Snakebite isn't in your PATH.

**Fix:**
```powershell
# Navigate to the folder first
cd C:\Tools\Snakebite

# Use .\ prefix to run from current directory
.\Snakebite.exe -u https://target.com
```

Or double-check your PATH:
```powershell
# Check if snakebite is in PATH
where.exe Snakebite.exe
```

---

### "Access Denied" errors

**Cause:** Insufficient permissions or Windows Firewall blocking outbound connections.

**Fix:**
1. Run PowerShell as **Administrator**
2. Check Windows Firewall isn't blocking Snakebite:
   - **Windows Security** → **Firewall** → **Allow an app through firewall**
   - Add `Snakebite.exe` and allow for Private + Public networks

---

## 🐧 Linux Issues

### "Permission denied" when running

**Cause:** Binary doesn't have execute permission.

**Fix:**
```bash
chmod +x snakebite-linux
./snakebite-linux -u https://target.com
```

---

### "bash: ./snakebite-linux: cannot execute binary file"

**Cause:** Wrong architecture (e.g., running x64 binary on ARM).

**Fix:**
Check your architecture:
```bash
uname -m
# Should show: x86_64
```

If you're on ARM (Raspberry Pi, etc.), the binary won't work natively. You'll need an x64 system or use QEMU emulation.

---

### "GLIBC_2.XX not found"

**Cause:** Your Linux distribution has an older version of glibc than what Snakebite was compiled with.

**Fix:**
```bash
# Check your glibc version
ldd --version

# Update your system
sudo apt update && sudo apt upgrade

# If still not working, try running on a newer distro (Ubuntu 22.04+, Kali 2023+)
```

---

## 📱 Termux Issues

### "pkg: command not found"

**Cause:** Termux is not set up properly.

**Fix:**
Make sure you installed Termux from [F-Droid](https://f-droid.org/en/packages/com.termux/) (not Google Play Store — the Play Store version is outdated and broken).

```bash
pkg update && pkg upgrade
```

---

### Scan hangs or is extremely slow

**Cause:** Termux has limited resources. Android's sandboxed environment restrict some operations.

**Fix:**
```bash
# Use fewer threads
./snakebite-linux -u https://target.com -t 10

# Use light profile
./snakebite-linux -u https://target.com --profile light -t 5
```

---

## 🌐 Scanning Issues

### Scan shows 0 results / all N/A

**Possible causes:**
1. **Target is down** — verify the URL is accessible in your browser
2. **Target blocks automated scanners** — try with a proxy or stealth profile
3. **DNS resolution failure** — check if you can ping the target
4. **SSL/TLS issues** — try `http://` instead of `https://` or vice versa

**Fixes:**
```powershell
# Verify target is reachable
ping target.com

# Try stealth mode
.\Snakebite.exe -u https://target.com --profile stealth

# Try through a proxy
.\Snakebite.exe -u https://target.com --proxy http://127.0.0.1:8080

# Increase timeout for slow targets
.\Snakebite.exe -u https://target.com --timeout 30

# Use verbose to see what's happening
.\Snakebite.exe -u https://target.com -v
```

---

### Scan gets blocked by WAF

**Cause:** Web Application Firewall is detecting and blocking Snakebite's requests.

**Fix:**
```powershell
# Use stealth profile with low threads
.\Snakebite.exe -u https://target.com --profile stealth -t 3 --timeout 30

# Route through a proxy
.\Snakebite.exe -u https://target.com --proxy socks5://127.0.0.1:9050

# Use aggressive profile with WAF ML bypass (authorized targets only!)
.\Snakebite.exe -u https://target.com --profile aggressive
```

---

### Connection timeout errors

**Cause:** Target is slow, network issues, or too many concurrent threads.

**Fix:**
```powershell
# Increase timeout
.\Snakebite.exe -u https://target.com --timeout 30

# Reduce threads
.\Snakebite.exe -u https://target.com -t 10

# Both together
.\Snakebite.exe -u https://target.com --timeout 30 -t 10
```

---

### SSL Certificate errors

**Cause:** Target has self-signed or expired SSL certificate.

**Fix:**
Try scanning with `http://` instead of `https://`, or ensure system certificates are up to date:

```bash
# Linux: Update CA certificates
sudo apt install ca-certificates
sudo update-ca-certificates
```

---

## 📊 Report Issues

### Reports not being generated

**Cause:** Write permission issue or disk space.

**Fix:**
1. Make sure the current directory is writable
2. Check available disk space
3. Try specifying an output path:
   ```powershell
   .\Snakebite.exe -u https://target.com -o C:\Users\YourName\Desktop\report
   ```

---

### HTML report shows blank page

**Cause:** Browser security settings blocking local JavaScript execution.

**Fix:**
- Open the HTML file in a different browser
- Or host it locally:
  ```bash
  # Python simple server
  python -m http.server 8000
  # Then open http://localhost:8000/report.html
  ```

---

## 🔑 API Issues

### Shodan: "Invalid API key"

**Fix:**
1. Verify your key at [account.shodan.io](https://account.shodan.io/)
2. Make sure there are no extra spaces:
   ```powershell
   .\Snakebite.exe -u https://target.com --shodan-key "EXACT_KEY_NO_SPACES"
   ```

---

### VirusTotal: "Rate limit exceeded"

**Cause:** Free tier allows only 4 requests per minute.

**Fix:**
Wait 60 seconds and try again. Snakebite handles rate limiting automatically, but multiple rapid scans can exhaust your quota.

---

### GitHub: "API rate limit exceeded"

**Cause:** Unauthenticated requests are limited to 60/hour.

**Fix:**
Use a personal access token:
```powershell
.\Snakebite.exe -u https://target.com --github-token "ghp_YOUR_TOKEN"
```
This increases the limit to 5,000 requests/hour.

---

## ⚡ Performance Issues

### Scan takes too long

**Fixes:**
```powershell
# Use light profile for quick scan
.\Snakebite.exe -u https://target.com --profile light

# Increase threads for faster scanning
.\Snakebite.exe -u https://target.com -t 100

# Decrease timeout to skip slow endpoints
.\Snakebite.exe -u https://target.com --timeout 10
```

---

### High CPU / Memory usage

**Cause:** Too many concurrent threads on a low-spec machine.

**Fix:**
```powershell
# Reduce threads
.\Snakebite.exe -u https://target.com -t 10
```

---

## 📞 Still Need Help?

If your issue isn't listed here:

1. 🐛 [Open an Issue](https://github.com/xKILLERDEADx/Snakebite/issues) with:
   - Your OS and version
   - The exact command you ran
   - The error message (screenshot or text)
   - Verbose output (`-v` flag)

2. 💬 Check [Discussions](https://github.com/xKILLERDEADx/Snakebite/discussions) for community solutions

3. 🌐 Contact the developer at [muhammadabid.com](https://muhammadabid.com)

---

[← Plugin Development](Plugin-Development) | [Back to Home →](Home)
