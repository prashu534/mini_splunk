# 🛡️ Splunk-Based Real-Time Security Logs & Threat Monitoring System

![Status](https://img.shields.io/badge/Patent%20Application-Published-blue)
![Application No](https://img.shields.io/badge/App.%20No.-202641115843-informational)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity%20%2F%20SOC-red)

A browser-based, real-time security monitoring platform. It receives security logs, enriches and stores them, and streams them live to an interactive dashboard where administrators can watch threats, block IPs, and respond, all in one place.

> 📄 **Patent Application Published** in the Patent Office Journal of India, No. 41/2026 (09 Oct 2026).
> **Application No.:** 202641115843 | **Status:** Patent Pending
> **Applicant:** Kalasalingam Academy of Research and Education
> **Inventors:** Prasanna Kumar Reddy K, Nithin T, Manideep Ch, Yagna Chenna Reddy S, Dr. K. Venkatesh, N. Subbulakshmi

---

## 📸 Demo

<!-- Add screenshots to a /docs folder and update these paths -->
| Live security feed | Traffic visualization |
|---|---|
| ![Live feed](docs/live-feed.png) | ![Traffic](docs/traffic.png) |

| Firewall control | Threat simulator |
|---|---|
| ![Firewall](docs/firewall.png) | ![Simulator](docs/simulator.png) |

---

## 🎯 Problem

Security teams often work with logs scattered across tools, with no single live view of what is being attacked, which IPs are involved, and what has already been blocked. Reacting means switching between a log viewer, a firewall console, and an email inbox.

## 💡 Solution

This system brings monitoring, visualization, mitigation, and alerting into a single unified dashboard, with a built-in simulator so the whole detection and response workflow can be tested safely.

---

## ✨ Features

| # | Module | What it does |
|---|---|---|
| 1 | **Real-time log streaming** | Receives security logs through an Express backend and broadcasts them to all connected clients via WebSockets |
| 2 | **Clean IP resolution middleware** | Filters out loopback IP addresses so analytics show only meaningful sources |
| 3 | **Severity-based visualization** | Color-coded visual cues by event severity (Critical, High, and lower levels) |
| 4 | **Interactive firewall control** | Administrators apply firewall rules directly from the dashboard |
| 5 | **Live network traffic visualization** | Inbound and outbound traffic displayed in real time |
| 6 | **Active Threat Simulator 1.0** | Generates controlled SQL injection, brute-force, and DDoS events to validate the workflow |
| 7 | **Responsive dashboard** | Active threat statistics, blocked IP information, and online device information in the browser |
| 8 | **Automatic email alerts** | Critical and High severity events trigger email notifications |

---

## 🏗️ Architecture

```
 Log sources / Threat Simulator
            │
            ▼
   Express backend (log ingestion)
            │
            ▼
   IP resolution middleware (filters loopback IPs)
            │
      ┌─────┴─────────────┐
      ▼                   ▼
 Storage for         WebSocket broadcast
 analytics                │
                          ▼
              Browser dashboard
   (live feed · severity view · threats · blocked IPs ·
    online devices · traffic charts · firewall controls)
            │
            ▼
 Email alert module (Critical / High events)
```

---

## 🧰 Tech Stack

- **Backend:** Node.js, Express
- **Real-time:** WebSockets
- **Frontend:** HTML, CSS, JavaScript (responsive dashboard)
- **Alerts:** Email (SMTP)
- **Concepts:** SIEM-style log monitoring, SOC workflows, threat simulation

<!-- Edit this list to match the code in your repo exactly. -->

---

## 🚀 Getting Started

> ⚠️ Adjust file names and commands below to match your repository.

### Prerequisites
- Node.js (LTS) and npm
- An SMTP account for email alerts (optional)

### Installation

```bash
git clone https://github.com/prashu534/mini_splunk.git
cd mini_splunk
npm install
```

### Configuration

Create a `.env` file (never commit it):

```env
PORT=3000
EMAIL_USER=your_email@example.com
EMAIL_PASS=your_app_password
ALERT_RECIPIENT=security-team@example.com
```

### Run

```bash
npm start
```

Open `http://localhost:3000` in your browser.

---

## 🧪 Using the Threat Simulator

The simulator produces **controlled test events** so you can see how the dashboard reacts:

| Simulated event | Expected result |
|---|---|
| SQL injection | Event appears in the live feed with a severity color |
| Brute-force | Repeated failures raise threat statistics |
| DDoS | Traffic spike on the visualization, High/Critical alert |

When a Critical or High event is raised, an email alert is sent, and you can respond by blocking the source IP from the firewall panel.

---

## 🔐 Responsible Use

- The simulator is for **your own lab or systems only**.
- Never run attack simulations against systems you do not own or have written permission to test.
- Keep credentials in `.env` and out of version control.

---

## 🗺️ Roadmap

- [ ] User authentication and role-based access for admins
- [ ] Persistent database for long-term log retention
- [ ] Search and filtering of historical events
- [ ] Integration with real Splunk (HEC) ingestion
- [ ] Docker support for one-command setup

---

## 📚 What I Learned

- Designing a real-time pipeline from ingestion to live visualization
- How SOC dashboards prioritize events by severity
- Mapping common attacks (SQLi, brute-force, DDoS) to detectable log signatures
- Turning a project into a documented, patent-published system as a team

---

## 👥 Team

- Prasanna Kumar Reddy K ([@prashu534](https://github.com/prashu534))
- Nithin T
- Manideep Ch
- Yagna Chenna Reddy S
- Guides: Dr. K. Venkatesh, N. Subbulakshmi

## 📫 Contact

**Prasanna Kumar Reddy K**
[LinkedIn](https://www.linkedin.com/in/kovvuru-prasanna-kumar-reddy-971783335/) · [GitHub](https://github.com/prashu534)

---

## 📜 License & IP Notice

The system described here is the subject of a published patent application (India, No. 202641115843). Check with your institution before choosing a license, since it is the applicant.
