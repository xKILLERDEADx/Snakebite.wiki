# 🔧 Installation Guide

Snakebite ships as a **standalone executable** — no Python, no dependencies, no setup required. Just download and run.

---

## 📥 Download

| Platform | File | Size | Link |
|:--------:|:----:|:----:|:----:|
| 🪟 Windows x64 | `Snakebite.exe` | ~17 MB | [Download](https://github.com/xKILLERDEADx/snakebite/releases/latest) |
| 🐧 Linux x64 | `snakebite-linux` | ~28 MB | [Download](https://github.com/xKILLERDEADx/snakebite/releases/latest) |

---

## 🪟 Windows Installation

### Step 1: Download
1. Go to the [Releases Page](https://github.com/xKILLERDEADx/snakebite/releases/latest)
2. Download **`Snakebite.exe`**
3. Save it to any folder (e.g. `C:\Tools\Snakebite\`)

### Step 2: (Optional) Add to PATH
To run Snakebite from anywhere in your terminal:

1. Press `Win + S` → Search **"Environment Variables"**
2. Click **"Edit the system environment variables"**
3. Click **"Environment Variables"** button
4. Under **"User variables"**, select `Path` → Click **Edit**
5. Click **New** → Add the folder path where `Snakebite.exe` is located
6. Click **OK** on all dialogs

### Step 3: Run
```powershell
# Navigate to the folder
cd C:\Tools\Snakebite

# Run a scan
.\Snakebite.exe -u https://target.com

# Or if added to PATH, run from anywhere:
Snakebite.exe -u https://target.com
```

### Step 4: Verify
```powershell
.\Snakebite.exe --help
```
You should see the full help menu with all available flags and options.

---

## 🐧 Linux Installation (Ubuntu / Kali / Parrot / Debian)

### Step 1: Download
```bash
# Download the latest release
wget https://github.com/xKILLERDEADx/snakebite/releases/latest/download/snakebite-linux

# Or use curl
curl -LO https://github.com/xKILLERDEADx/snakebite/releases/latest/download/snakebite-linux
```

### Step 2: Make Executable
```bash
chmod +x snakebite-linux
```

### Step 3: (Optional) Install System-Wide
```bash
sudo mv snakebite-linux /usr/local/bin/snakebite
```
Now you can run `snakebite` from any directory.

### Step 4: Run
```bash
# From download directory
./snakebite-linux -u https://target.com

# Or if installed system-wide
snakebite -u https://target.com
```

### Step 5: Verify
```bash
./snakebite-linux --help
```

---

## 📱 Android (Termux)

### Step 1: Install Termux
Download [Termux from F-Droid](https://f-droid.org/en/packages/com.termux/) (recommended over Play Store version).

### Step 2: Setup
```bash
# Update packages
pkg update && pkg upgrade

# Install required tools
pkg install wget
```

### Step 3: Download Snakebite
```bash
wget https://github.com/xKILLERDEADx/snakebite/releases/latest/download/snakebite-linux
chmod +x snakebite-linux
```

### Step 4: Run
```bash
./snakebite-linux -u https://target.com
```

> ⚠️ **Note:** Some advanced modules may have limited functionality on Termux due to Android's sandboxed environment.

---

## 🍎 macOS Installation

### Step 1: Download
```bash
curl -LO https://github.com/xKILLERDEADx/snakebite/releases/latest/download/snakebite-linux
chmod +x snakebite-linux
```

### Step 2: Allow Execution
macOS may block unsigned binaries. To allow:

1. Try running: `./snakebite-linux -u https://target.com`
2. If blocked, go to **System Preferences → Security & Privacy → General**
3. Click **"Allow Anyway"** next to the Snakebite warning
4. Run again

### Step 3: (Optional) Rename for convenience
```bash
mv snakebite-linux snakebite
sudo mv snakebite /usr/local/bin/
```

---

## ✅ Verify Installation

On any platform, run:
```
snakebite --help
```

**Expected output:**
```
Snakebite.exe [OPTIONS]

Options:
  -u, --url URL           Target URL
  -t, --threads N         Concurrent connections (default: 50)
  -o, --output FILE       Output file name
  -v, --verbose           Enable debug logging
  --proxy PROXY           HTTP/SOCKS proxy
  --timeout SEC           Request timeout (default: 15)
  --profile PROFILE       Scan profile: light, standard, full, stealth
  --cookie COOKIE         Authentication cookie
  --header HEADER         Custom header
  --wordlist FILE         Custom wordlist for fuzzing
  --webhook URL           Callback URL for blind XSS/SSRF
  --telegram-token TOKEN  Telegram alerts
  --discord-webhook URL   Discord alerts
  --shodan-key KEY        Shodan API key
  --vt-key KEY            VirusTotal API key
  --github-token TOKEN    GitHub leak scanning
  --diff OLD NEW          Compare two scan reports
```

If you see this, Snakebite is ready! 🎉

---

## 🔥 Windows Defender / Antivirus Notice

Some antivirus programs may flag Snakebite because it contains security scanning capabilities. This is a **false positive**.

**To whitelist:**

1. Open **Windows Security** → **Virus & threat protection**
2. Click **"Manage settings"** under Virus & threat protection settings
3. Scroll to **"Exclusions"** → Click **"Add or remove exclusions"**
4. Click **"Add an exclusion"** → Select **Folder**
5. Choose the folder containing `Snakebite.exe`

---

[← Back to Home](Home) | [Next: Usage Guide →](Usage-Guide)