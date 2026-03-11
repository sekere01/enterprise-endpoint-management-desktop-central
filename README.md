<div align="center">

# 🖥️ Enterprise Endpoint Management & Patch Deployment Lab

![Type](https://img.shields.io/badge/Type-Endpoint%20Management-blue?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-ManageEngine%20Desktop%20Central-orange?style=for-the-badge)
![Endpoints](https://img.shields.io/badge/Endpoints-3%20Managed-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> A hands-on enterprise endpoint management lab using ManageEngine Desktop Central — covering server installation, agent deployment, device enrollment, patch scanning, and real-world troubleshooting of communication issues across Windows and Linux endpoints.

</div>

---

## 📌 Project Overview

This project documents the installation, configuration, and deployment of **ManageEngine Desktop Central (Endpoint Central)** for centralized endpoint management and patch administration — simulating real enterprise workflows across multiple operating systems.

| Field | Details |
|---|---|
| **Platform** | ManageEngine Desktop Central (Trial) |
| **Endpoints Managed** | Windows PC, Kali Linux VM, Host System |
| **Console Access** | `https://localhost:8020` |
| **Environment** | Isolated local lab — personally owned systems |

---

## 🏗️ Lab Environment

| Component | Role |
|---|---|
| **Host Machine** | Desktop Central server |
| **Windows PC** | Managed endpoint |
| **Kali Linux VM** | Managed endpoint |
| **Network** | Isolated lab network |

---

## 📋 Deployment Phases

### Phase 1 — Installation & Configuration

**Installation:**
- Downloaded ManageEngine Desktop Central trial
- Installed on host machine via setup wizard:
  - Application service
  - Embedded database
  - Web console
- Accessed console at `https://localhost:8020`

**Initial Configuration:**
- Set administrator credentials
- Configured network communication settings
- Enabled secure agent-server communication

📸 Evidence: Dashboard screenshot · Server configuration screen

---

### Phase 2 — Agent Deployment & Enrollment

**Endpoints Enrolled:**
- Windows PC
- Kali Linux VM
- Host system

Agents installed manually on each endpoint.

**Verification — all devices appeared under "Managed Computers" with status: Managed**

Automatic inventory reporting included:

| Data Collected | Details |
|---|---|
| OS Version | Detected and logged per device |
| Hardware Inventory | CPU, RAM, disk automatically reported |
| Installed Software | Full software list per endpoint |
| System Configuration | Network, user, and config details |

📸 Evidence: Managed devices dashboard · Inventory detail screenshots

---

### Phase 3 — Patch Management

**Patch Scanning:**
- Initiated scan from console
- Identified missing security and system updates across enrolled endpoints

**Patch Deployment:**
- Selected patches deployed to Windows endpoint
- Deployment logs monitored in real time via console dashboard

**Client-Side Verification:**
- Confirmed patch installation in Windows Update history
- Verified timestamps matched console deployment logs — end-to-end validation confirmed

📸 Evidence: Patch dashboard with timestamps · Windows Update history screenshot

---

## 🛠️ Challenges & Troubleshooting

| Challenge | Cause | Resolution |
|---|---|---|
| **Agent communication failure** | Firewall blocking agent ports | Adjusted firewall rules and port settings |
| **Enrollment delays** | Agent sync timing | Manual refresh and agent reinstallation |
| **Patch sync lag** | Windows Update synchronization delay | Resolved through repeated sync cycles |

---

## 📄 Report

| File | Description |
|---|---|
| [`manageengine-report.pdf`](manageengine-report.pdf) | Full lab report with configuration details and evidence |

> **Note:** PDF files will download rather than preview directly on GitHub.

---

## 🧠 Security & Enterprise Concepts Demonstrated

- Centralized endpoint management and agent-based monitoring
- Patch lifecycle management — scan, deploy, verify
- Vulnerability reduction through enforced update management
- Secure agent-server communication configuration
- Log-based validation of patch deployment (server + client confirmation)
- Enterprise troubleshooting methodology

---

## 📈 Professional Relevance

This project demonstrates practical knowledge directly relevant to:

| Role | Skills Applied |
|---|---|
| **SOC Analyst** | Endpoint visibility, patch status monitoring |
| **IT Security Analyst** | Vulnerability reduction, compliance tracking |
| **Endpoint Security Engineer** | Agent deployment, patch governance |
| **Systems Administrator** | Server setup, device enrollment, troubleshooting |
| **Infrastructure Security Engineer** | Network communication, firewall configuration |

---

## 🎯 Key Takeaways

- Centralized patch management **significantly reduces vulnerability exposure** across an enterprise fleet
- Agent-based monitoring enables **real-time device visibility** without manual intervention
- Proper **firewall and port configuration** is critical for reliable endpoint communication
- Deployment validation must include **both server-side logs and client-side confirmation** — one alone is insufficient

---

## ⚖️ Ethical Statement

> All installations and deployments were performed within a **controlled lab environment** on personally owned systems for educational and professional development purposes only.
>
> No production systems or real organizational infrastructure were accessed or modified at any point during this project.