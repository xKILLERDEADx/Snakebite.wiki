# Installation Guide

## Requirements

| Requirement | Minimum Version |
|-------------|-----------------|
| **Python** | 3.8+ |
| **pip** | Latest |
| **OS** | Windows / Linux / macOS / Android (Termux) |

## Windows Installation

```bash
git clone https://github.com/xKILLERDEADx/Snakebite.git
cd Snakebite
pip install -r requirements.txt
python snakebite.py --help
```

**One-Click Setup:**
```bash
setup.bat
run.bat
```

## Linux / Kali / Parrot Installation

```bash
sudo apt update && sudo apt install python3 python3-pip git
git clone https://github.com/xKILLERDEADx/Snakebite.git
cd Snakebite
pip3 install -r requirements.txt
python3 snakebite.py -u https://target.com
```

## Android (Termux)

```bash
pkg update && pkg upgrade
pkg install python git
git clone https://github.com/xKILLERDEADx/Snakebite.git
cd Snakebite
pip install -r requirements.txt
python snakebite.py -u https://target.com
```

## macOS Installation

```bash
brew install python3 git
git clone https://github.com/xKILLERDEADx/Snakebite.git
cd Snakebite
pip3 install -r requirements.txt
python3 snakebite.py --help
```

## Verify Installation

```bash
python snakebite.py --help
```

If you see the help menu with all available options, Snakebite is ready!

## Troubleshooting

- **ModuleNotFoundError**: Run `pip install -r requirements.txt` again
- **Permission denied**: Use `sudo` on Linux/macOS
- **Python not found**: Make sure Python 3.8+ is in your PATH