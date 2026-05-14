# 🛡️ SENTINEL — Cyber Operations Platform

> **A browser-based Home SOC Lab** built for students, blue teamers, and cybersecurity enthusiasts learning Digital Forensics, Incident Response, and Threat Analysis.

![Version](https://img.shields.io/badge/version-4.0-blue)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)
![Built With](https://img.shields.io/badge/built%20with-HTML%20%2F%20JS%20%2F%20Claude%20AI-cyan)

---

## 📸 Preview

> Dashboard · Analysis · Investigation Workspace · Intel · Terminal

```
┌──────────────────────────────────────────────────────────┐
│  SENTINEL  [Dashboard] [Analysis] [Investigate] [Intel]  │
├──┬─────────────────────────────────────┬─────────────────┤
│  │  Scans  Threats  Clean  Rules  IOCs  │  Live Feed ●   │
│  ├─────────────────────────────────────┤  12:31 CRIT ... │
│  │  Global Threat Map (animated)       │  12:32 HIGH ... │
│  ├─────────────────────────────────────┤  12:33 MED  ... │
│  │  MITRE ATT&CK Kill Chain →→→→→→→→  │─────────────────│
│  ├─────────────────────────────────────┤  Severity Split │
│  │  Session Activity Log               │  Donut Chart    │
└──┴─────────────────────────────────────┴─────────────────┘
```

---

## ✨ Features

### 🔍 Analysis Modules
| Module | Description |
|--------|-------------|
| **Network Logs** | Analyze firewall rules, IDS alerts, tcpdump / PCAP output |
| **IP / URL Reputation** | Threat intelligence on any IP address or URL |
| **Event Log Analyzer** | Parse Windows Event IDs, syslog, auth.log, journalctl |
| **File Hash Checker** | MD5 / SHA1 / SHA256 malware analysis + investigation steps |
| **Terminal** | Command-line interface with SOC commands |

### ⚡ Detection Engine (Runs BEFORE AI)
- **IOC Auto-Extractor** — regex engine pulls IPs, domains, URLs, hashes, CVEs from raw input
- **10 Built-in Detection Rules** — fires locally before any API call:
  - Port Scan (T1046)
  - Brute Force (T1110)
  - C2 Beacon — port 4444 / 1337 / 6666 (T1071)
  - Privilege Escalation — SeDebugPrivilege (T1068)
  - Brute Force + Success chain (T1078)
  - Suspicious DNS — `.xyz`, `.onion`, `.tk` (T1071.004)
  - Encoded PowerShell command (T1059.001)
  - LOLBin abuse — certutil, mshta, rundll32 (T1218)
  - Reverse Shell pattern (T1059)
  - mDNS Flood (T1498)

### 🧠 AI-Powered Analysis (Claude API)
- Structured JSON response — severity, confidence, false positive probability
- MITRE ATT&CK technique mapping
- Attack narrative (story of what happened)
- IOC extraction with context
- Actionable recommendations
- Verification steps with free tools (VirusTotal, AbuseIPDB, Shodan)

### 🗂️ Investigation Workspace
Click **"Open Investigation →"** after any analysis to get:
- 📅 Incident Timeline
- 🧠 AI Assessment + Confidence Bar
- 🏷️ IOC Table (auto-extracted + AI detected)
- 📄 Raw Evidence Viewer
- 🔗 Kill Chain Stage Tracker
- 📝 Analyst Notes (freeform)
- 📦 Export Case as JSON

### 🌍 Dashboard
- Animated World Threat Map (Canvas)
- Live Threat Feed (auto-scrolling, real-time)
- MITRE ATT&CK Kill Chain (lights up on analysis)
- Severity Distribution Chart
- Module Activity Metrics

### 🎨 UI / UX
- 3 Themes: **SOC Dark** · **Matrix Green** · **Red Team**
- Collapsible sidebar (icon-only or labeled)
- Command Palette (`Ctrl + K`)
- File drag-and-drop (`.log`, `.txt`, `.csv`, `.json`, `.evtx`)
- JSON export for every analysis
- Case export for full investigations

---

## 🚀 Quick Start

### Option 1 — Use Directly in Claude.ai (Recommended)

1. Go to [claude.ai](https://claude.ai)
2. Start a new conversation
3. Paste the full HTML source code
4. The tool runs directly in the chat — no setup needed

> ⚠️ **Note:** When running inside Claude.ai, the Anthropic API proxy handles authentication securely. No API key is exposed.

---

### Option 2 — Run Locally with Backend (Secure)

> **This is the recommended approach for sharing with others or hosting.**  
> Running the HTML file directly exposes your API key in the browser. Always use a backend proxy.

#### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- An [Anthropic API Key](https://console.anthropic.com/)

#### Step 1 — Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/sentinel-soc-lab.git
cd sentinel-soc-lab
```

#### Step 2 — Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file:

```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
PORT=3001
```

Start the server:

```bash
node server.js
```

#### Step 3 — Open the frontend

```bash
# From project root
open index.html
# or just double-click index.html in your file explorer
```

The frontend calls `http://localhost:3001/analyze` — your API key stays on the server.

---

### Option 3 — Docker (Coming Soon)

```bash
docker-compose up
```

---

## 📁 Project Structure

```
sentinel-soc-lab/
├── index.html              # Main frontend (single file app)
├── README.md               # This file
├── backend/
│   ├── server.js           # Node.js proxy server
│   ├── package.json
│   └── .env.example        # Copy to .env and add your key
├── samples/
│   ├── network-logs.txt    # Sample firewall logs
│   ├── event-logs.txt      # Sample Windows event logs
│   └── hashes.txt          # Sample file hashes
└── screenshots/
    └── dashboard.png
```

---

## 🔧 Backend Setup (Node.js Example)

```js
// backend/server.js
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

app.post('/analyze', async (req, res) => {
  const { system, content } = req.body;
  try {
    const response = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-api-key': process.env.ANTHROPIC_API_KEY,
        'anthropic-version': '2023-06-01'
      },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system,
        messages: [{ role: 'user', content }]
      })
    });
    const data = await response.json();
    res.json(data);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.listen(process.env.PORT || 3001, () =>
  console.log(`SENTINEL backend running on port ${process.env.PORT || 3001}`)
);
```

```json
// backend/package.json
{
  "name": "sentinel-backend",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "dotenv": "^16.0.3"
  }
}
```

---

## 🧪 Sample Data

### Network Log Sample
```
2024-01-15 10:23:45 DENY TCP 192.168.1.105:52341 -> 10.0.0.1:22 [SYN]
2024-01-15 10:23:46 DENY TCP 192.168.1.105:52342 -> 10.0.0.1:23 [SYN]
2024-01-15 10:23:47 DENY TCP 192.168.1.105:52343 -> 10.0.0.1:3389 [SYN]
2024-01-15 10:24:02 ALLOW TCP 10.0.0.50:3456 -> 185.220.101.45:4444 [ESTABLISHED]
2024-01-15 10:24:15 ALLOW DNS 10.0.0.22 -> 8.8.8.8 QUERY: malicious-c2-domain.xyz
```

### Windows Event Log Sample
```
Event ID: 4625 - An account failed to logon
Account Name: Administrator
Source Network Address: 185.220.101.89
Failure Reason: Bad Password
Timestamp: 2024-01-15 02:15:33

Event ID: 4624 - Successful Logon
Account Name: svc_backup
Logon Type: 3 (Network)
Timestamp: 2024-01-15 02:16:02

Event ID: 4672 - Special privileges assigned to new logon
Account Name: svc_backup
Privileges: SeDebugPrivilege, SeImpersonatePrivilege
```

### Hash Samples
```
# EICAR test file (MD5)
44d88612fea8a8f36de82e1278abb02f

# EICAR test file (SHA256)
275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f
```

---

## 🗺️ Roadmap

| Feature | Status |
|---------|--------|
| Network Log Analyzer | ✅ Done |
| IP / URL Reputation | ✅ Done |
| Event Log Analyzer | ✅ Done |
| File Hash Checker | ✅ Done |
| IOC Auto-Extractor | ✅ Done |
| Detection Rule Engine | ✅ Done |
| MITRE ATT&CK Mapping | ✅ Done |
| World Threat Map | ✅ Done |
| Investigation Workspace | ✅ Done |
| Case Export (JSON) | ✅ Done |
| Command Palette | ✅ Done |
| Backend Proxy (Node.js) | 🔄 In Progress |
| Real Threat Intel APIs (VirusTotal, AbuseIPDB) | 🔜 Planned |
| File Upload (.evtx, .pcap) | 🔜 Planned |
| PDF Report Export | 🔜 Planned |
| User Authentication | 🔜 Planned |
| Wazuh / Elastic Integration | 🔜 Future |

---

## 📚 Learning Resources

This tool is designed to help you learn:

| Topic | Resource |
|-------|----------|
| MITRE ATT&CK Framework | [attack.mitre.org](https://attack.mitre.org) |
| Windows Event IDs | [ultimatewindowssecurity.com](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/) |
| File Hash Lookup | [VirusTotal](https://www.virustotal.com) |
| IP Reputation | [AbuseIPDB](https://www.abuseipdb.com) |
| Network Scanning | [Shodan](https://www.shodan.io) |
| URL Analysis | [URLScan.io](https://urlscan.io) |
| Malware Sandbox | [Any.Run](https://app.any.run) |
| CTF / Practice | [TryHackMe](https://tryhackme.com) · [HackTheBox](https://hackthebox.com) |

---

## ⚙️ Terminal Commands

Open the Terminal tab or press `Ctrl+K` and try:

```
$ help           → List all commands
$ stats          → Show current session statistics
$ rules-list     → Show all 10 detection rules
$ analyze-logs   → Navigate to Network Analyzer
$ check-ip       → Navigate to IP/URL Lookup
$ hash-lookup    → Navigate to Hash Checker
$ intel          → Navigate to IOC Database
$ cases          → Navigate to Investigation Workspace
$ clear          → Clear terminal output
```

---

## ⚠️ Security Notice

> **IMPORTANT — Never expose your API key in frontend code.**

When running locally as a plain HTML file, the API call goes directly from your browser to Anthropic. This is **only safe for personal use on your own machine**.

For any public deployment:
1. Use the Node.js / Flask / FastAPI backend in this repo
2. Store your key in `.env` — never in `index.html`
3. Add rate limiting to your backend endpoint
4. Consider adding authentication if multiple users will access it

---

## 🙌 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m 'Add your feature'`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 👤 Author

**Your Name**
- GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)
- LinkedIn: [Your LinkedIn](https://linkedin.com)

> 📌 Built as a portfolio project while learning **Digital Forensics & Ethical Hacking**.  
> Inspired by enterprise SOC platforms: Splunk, Elastic Security, Wazuh, CrowdStrike Falcon.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**⭐ Star this repo if it helped you learn cybersecurity!**

`SENTINEL` · Built with ❤️ for the blue team community

</div>
