# Setup your MacOS to pentesting

There's several apps or tools we must installed.

- Xcode
- Brew
- Git
- Pyenv
- Pip


### Xcode

We can install the Xcode Command Line Tools use command :

```sh
xcode-select install
```

Xcode CLI are essential for compiling, building, and running many developer tools on macOS.

### Brew

Homebrew (brew) is a package manager for macOS that makes it easy to install, update, and manage software via the command line. To install homebrew, we can run this command on your terminal:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

This was needed for installing some pentesting tools like nmap.

### Git

When we already install xcode-cli, git is already installed too. You can check

```sh
git --version
```

Git is needed because tools like LinPEAS, PEASS-ng, Pwndbg, Ghidra install scripts, AutoRecon, etc. are often distributed via Git repositories.

### Python, Pyenv, and Pip

#### Python
Python is one of the most important tools for penetration testing (pentesting) on macOS and other platforms. Many popular pentesting frameworks and scripts (e.g., pwntools, impacket, scapy, exploit scripts) are Python-based. By default, when we already install the Xcode CLI, the python is already installed too. You can check by running

```sh
python3 --version
```

Or if you want to get the latest python version, you can download it via homebrew.

```sh
brew install python
```

#### Pyenv

Pyenv is useful when different tools require specific Python versions. It allows you to install and manage multiple versions of Python, ensuring each tool uses the correct one without causing conflicts. This makes your environment more stable and easier to manage.

```sh
brew install pyenv
```

### Pip
Pip is the official package manager for Python, used to install, upgrade, and manage Python libraries and tools from the Python Package Index (PyPI). It simplifies the process of adding external modules to your Python environment, which is especially useful for tasks like penetration testing, automation, and development. For example, tools such as pwntools, scapy, or impacket can be installed easily using pip without needing manual downloads or complex setup. By default, modern Python installations (via Homebrew or pyenv) include pip3, which should be used instead of the legacy pip for Python 2. You can also use pip with requirements.txt files to install all dependencies of a project in one step, making environment setup fast and consistent.

```sh
pip3 --version
```

# Another tools essential for pentesting

## 1. Network Scanning & Enumeration
- **Nmap** – Network discovery and security auditing
  `brew install nmap`
- **Masscan** – High-speed network scanner
  `brew install masscan`
- **Netcat (ncat)** – Networking utility for reading/writing network connections
  `brew install nmap` (includes `ncat`)

---

## 2. Proxy & Traffic Analysis
- **Burp Suite** – Web vulnerability scanner and proxy
  Download from [PortSwigger](https://portswigger.net/burp)
- **OWASP ZAP** – Free alternative to Burp Suite
  `brew install --cask owasp-zap`

---

## 3. Exploitation Frameworks
- **Metasploit Framework** – Penetration testing platform
  `brew install metasploit`
- **Exploit Database & searchsploit** – Exploit search tool
  `brew install exploitdb`

---

## 4. Wordlists & Password Attacks
- **SecLists** – Common wordlists for security assessments
  `brew install seclists`
- **John the Ripper** – Password cracker
  `brew install john`
- **Hashcat** – Advanced password recovery
  `brew install hashcat`

---

## 5. Web Application Pentesting
- **SQLmap** – Automated SQL injection tool
  `brew install sqlmap`
- **Nikto** – Web server scanner
  `brew install nikto`

---

## 6. Reverse Engineering & Binary Analysis
- **Ghidra** – Software reverse engineering framework
  Download from [NSA](https://ghidra-sre.org/)
- **radare2** – Reverse engineering toolkit
  `brew install radare2`
- **binwalk** – Analyze firmware images
  `brew install binwalk`

---

## 7. Network & Packet Analysis
- **Wireshark** – Network protocol analyzer
  `brew install wireshark`
- **tcpdump** – CLI packet analyzer
  Comes preinstalled on macOS, or update via `brew install tcpdump`

---

## 8. Container & Cloud Pentesting
- **Docker** – Container management (useful for lab setups)
  `brew install --cask docker`
- **kubectl** – Kubernetes CLI tool
  `brew install kubectl`

---

## 9. Scripting & Automation Enhancements
- **Python libraries** (for pentesting scripts):
  `pip install requests scapy pwntools paramiko`
- **Go** (many pentest tools are written in Go)
  `brew install go`
- **Rust** (for compiling some security tools)
  `brew install rust`

---

## 10. Miscellaneous Tools
- **Amass** – Subdomain enumeration
  `brew install amass`
- **ffuf** – Web fuzzer for directory and file discovery
  `brew install ffuf`
- **Gobuster** – Directory and DNS brute-forcing
  `brew install gobuster`
