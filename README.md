# Hi there, I'm ShaydZ 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/zachary-mason-96805190)
[![GitHub](https://img.shields.io/badge/GitHub-shaydz93-black?logo=github)](https://github.com/shaydz93)

---

## 👨‍💻 About Me

I'm a **Tier 2 IT Support & Cybersecurity Specialist** based in Georgia, USA. I build security tools that combine AI-powered threat detection, network monitoring, and automated defense systems.

- 🔭 Working on **Super Monitor v3** — a Rust rewrite of my network defense platform
- 🛡️ My security stack: Suricata IDS, YARA malware scanning, threat intel feeds
- 🤖 Integrating local LLMs (Ollama/kimi-k2.5) for real-time threat analysis
- 🌱 Deep into OSINT, digital forensics, and purple team operations
- 💬 Ask me about: Rust, Python, network defense, threat intelligence, OSINT, Proxmox homelabs
- ⚡ Fun fact: I run a multi-device network with full packet mirroring and AI-driven anomaly detection

---

## 🛠️ Featured Projects

### 🚀 Super Monitor v3 (Rust Rewrite)
I'm rewriting my network defense and threat intelligence platform in Rust.

**Under the hood:**
- ✅ Async/await architecture (Tokio + Axum)
- ✅ Argon2 + JWT authentication
- ✅ Askama templating
- ✅ Security hardening in progress

**Features:**
- 🤖 AI-powered anomaly detection with self-learning baselines
- 📊 System monitoring (CPU, RAM, disk, network)
- 🔍 Threat intelligence from CISA, KrebsOnSecurity, BleepingComputer
- 🔔 Automated responses: firewall blocking, temperature shutdowns
- 🌐 Interactive web dashboard with charts

**Tech Stack:** Rust, Tokio, Axum, Askama  
🔗 https://github.com/shaydz93/super-monitor-v3

---

### 🤖 AI Trading Bots
Both n8n workflows use TAAPI RSI readings for TSLA and send them to OpenAI for trading decisions. Orders go to Alpaca for paper trading.

- **cs4**: I'm bringing this workflow back.
- **q3**: Retired in favor of cs4.

**Security Features:**
- API keys stored in n8n encrypted credential vault
- No hardcoded secrets (environment variable only)
- Docker containerized deployment

🔗 https://github.com/shaydz93/ai-trading-bot-cs4 (private)  
🔗 https://github.com/shaydz93/ai-trading-bot-q3 (private)

---

### 📱 ShaydZ-AVMo
Virtual mobile infrastructure with an iOS client, a Node.js API gateway and a Python/Flask VM orchestrator. The Supabase project for the iOS client is offline. A local replacement is planned.

**Tech Stack:** Swift, SwiftUI, Node.js, Python, Flask, MongoDB, Docker  
🔗 https://github.com/shaydz93/ShaydZ-AVMo

---

### 🧰 MigrationTool
Offline migration tool for Mac and Windows. It exports user data to removable media and restores it in stages with verification.

🔗 https://github.com/shaydz93/MigrationTool

---

## 🔧 Tech Stack & Tools

**Languages:**
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)

**Security & Defense:**
- **IDS/IPS:** Suricata with threat intelligence feeds
- **Malware Scanning:** ClamAV + YARA rules
- **Network Monitoring:** Full packet capture, real-time alerting
- **OSINT Toolkit:** theHarvester, Sherlock, Recon-ng, Shodan CLI
- **Forensics:** exiftool, binwalk, foremost, steghide

**Infrastructure:**
- **Virtualization:** Type 1 and 2 hypervisors with multiple VMs
- **Network:** Multi-device network with mirrored port monitoring
- **Security Stack:** UFW, Fail2ban, rkhunter, unattended-upgrades
- **AI/LLM:** Ollama with kimi-k2.5 for local threat analysis

**DevOps:**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

---

## 🛡️ Current Security Stack

```
┌─────────────────────────────────────────────────┐
│         AI Threat Analysis (Ollama)            │
│    Daily 8 AM reports → Telegram alerts        │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│         Suricata IDS (Real-time)              │
│   Threat IOCs | IDS alerts | Full mirror       │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│      Active Malware Protection                  │
│   ClamAV daemon + YARA rules                  │
│   Real-time file monitoring on /home, /tmp      │
└─────────────────────────────────────────────────┘
```

**Alerting:** Telegram notifications for critical events  
**Monitoring:** 24/7 automated with cron jobs and systemd services  
**Location:** Hypervisor homelab

---

## 🏠 Homelab Setup

**Host:** Debian 13 rolling, x86_64  
**Network:** Tailscale mesh VPN  
**Virtualization:** Type 1 and 2 Hypervisor

---

## 🎯 OSINT & Cybersecurity Focus

**Active Projects:**
- Digital forensics toolkit development
- Threat intelligence feed automation
- AI-powered log analysis for C2 detection
- Network anomaly detection with local LLMs

**Certifications:**
- CompTIA A+ (In progress 1201/1202)
- CompTIA Network+ (Planned)
- CompTIA Security+ (Planned)
- And more

---

## 🖤💜 Dark Purple Team

We don't just defend — we hunt.

- Code reviews in hex `#663399`
- Midnight threat hunts fueled by purple tea
- Ultra Dark Purple Mode: activated
- "A bug turned purple on sight of our CI pipeline — and never returned"

---

## 📫 Connect with Me

- 🌐 **LinkedIn:** [Zachary Mason](https://www.linkedin.com/in/zachary-mason-96805190)
- 📧 **Email:** zacharym@shaydznet.com

---

> "Monitor smarter. Secure better. Deploy with confidence."  
> — The Dark Purple Team 🖤💜
