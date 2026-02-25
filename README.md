# 🖥 Enterprise Endpoint Management & Patch Deployment Lab  
(ManageEngine Desktop Central)

## 📌 Project Overview

This project documents the installation, configuration, and deployment of ManageEngine Desktop Central (Endpoint Central) for centralized endpoint management and patch administration.

The lab simulates enterprise endpoint management workflows, including:

- Server installation
- Agent deployment
- Device enrollment
- Inventory monitoring
- Patch scanning and deployment
- Troubleshooting communication issues

All activities were conducted in a controlled lab environment.

---

# 🏗 Lab Environment

| Component | Role |
|------------|--------|
| Host Machine | Desktop Central Server |
| Windows PC | Managed Endpoint |
| Kali Linux VM | Managed Endpoint |
| Network | Isolated lab network |

---

# 🔹 Phase 1 – Installation & Configuration

## Installation

- Downloaded trial version from ManageEngine
- Installed Desktop Central on host machine
- Setup wizard configured:
  - Application service
  - Embedded database
  - Web console

Accessed console via:

```
https://localhost:8020
```

## Initial Configuration

- Set administrator credentials
- Configured network communication settings
- Enabled secure communication between server and agents

📸 Evidence:
- Dashboard screenshot
- Server configuration screen

---

# 🔹 Phase 2 – Agent Deployment & Enrollment

## Enrollment Process

Enrolled:

- One Windows PC
- One Kali Linux VM
- Host system

Agent installed manually on endpoints.

## Verification

- Devices appeared under “Managed Computers”
- Status updated to **Managed**
- Automatic reporting included:
  - OS version
  - Hardware inventory
  - Installed software
  - System configuration details

📸 Evidence:
- Managed devices dashboard
- Inventory detail screenshots

---

# 🔹 Phase 3 – Patch Management

## Patch Scanning

- Initiated patch scan from console
- Identified missing security and system updates

## Patch Deployment

- Selected patches deployed to Windows endpoint
- Deployment logs monitored in real time
- Status updates tracked via console dashboard

## Client Verification

- Confirmed installation in Windows Update history
- Verified timestamps matched console logs

📸 Evidence:
- Patch dashboard with timestamps
- Windows Update history screenshot

---

# 🔹 Challenges & Troubleshooting

## Network Communication Issues

- Agents initially failed secure communication
- Resolved by adjusting firewall rules and port settings

## Enrollment Delays

- Some endpoints delayed in appearing as managed
- Resolved via manual refresh and agent reinstallation

## Patch Synchronization Delays

- Windows Update synchronization lag observed
- Resolved through repeated sync cycles

---

# 🧠 Security & Enterprise Concepts Demonstrated

- Centralized endpoint management
- Agent-based monitoring architecture
- Patch lifecycle management
- Vulnerability reduction via update enforcement
- Enterprise troubleshooting methodology
- Log-based validation of update deployment
- Secure agent-server communication

---

# 📈 Professional Relevance

This project demonstrates practical knowledge of:

- Enterprise endpoint administration
- Patch governance workflows
- Security compliance through update management
- Infrastructure troubleshooting
- Operational monitoring

Relevant to roles such as:

- SOC Analyst
- IT Security Analyst
- Endpoint Security Engineer
- Systems Administrator
- Infrastructure Security Engineer

---

# 🎯 Key Takeaways

- Centralized patch management significantly reduces vulnerability exposure.
- Agent-based monitoring enables real-time device visibility.
- Proper firewall and port configuration is critical for endpoint communication.
- Validation of deployment must include both server-side logs and client-side confirmation.

---

# 🔐 Ethical Statement

All installations and deployments were performed within a controlled lab environment on personally owned systems for educational and professional development purposes.
