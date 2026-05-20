# Security Fundamentals Academic Labs

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

Configuration logs, shell scripts, terminal outputs, and study notes developed for the **Foundations of Information Security (FDSI)** course at **Escuela Colombiana de Ingeniería**.

This repository consolidates academic security labs and reports focused on applied cybersecurity practice. It brings together documentation for Linux administration, OSINT, threat modeling, web pentesting, vulnerable-app simulations, and red-team/blue-team exercises carried out in controlled learning environments.

## Table of Contents

- [Description](#description)
- [Features / Lab Topics Covered](#features--lab-topics-covered)
- [Repository Structure](#repository-structure)
- [Prerequisites & Installation](#prerequisites--installation)
- [Usage Examples](#usage-examples)
- [Technologies Used](#technologies-used)
- [Authors / Credits](#authors--credits)

## Description

This repository contains a curated set of academic deliverables developed for the Foundations of Information Security (FDSI) course at Escuela Colombiana de Ingeniería. The materials document hands-on security exercises, methodology notes, terminal outputs, and report-style analyses that explore how to identify, validate, and mitigate security risks in realistic but isolated lab environments.

The collection covers foundational Linux security concepts, open-source intelligence, attack surface analysis, vulnerable web application testing, defensive hardening, and structured threat modeling. Several labs compare offensive and defensive perspectives, showing how findings from a Red Team workflow can be translated into Blue Team mitigations.

## Features / Lab Topics Covered

- Linux fundamentals, system internals, file system hierarchy, and permission models.
- OverTheWire Bandit walkthroughs and command-line practice.
- OSINT target identification and visual analysis using public sources only.
- Threat modeling based on Shostack methodology and STRIDE analysis.
- Basic web application pentesting, reconnaissance, enumeration, and traffic inspection.
- DVWA-based vulnerability demonstrations, including SQL injection and XSS.
- WebGoat exercises aligned with OWASP Top 10 concepts.
- Red Team and Blue Team simulations with exploitation and mitigation phases.
- Security hardening activities such as authorization fixes, security headers, and safer input handling.
- Analysis of defensive controls, encryption, and secure transport mechanisms.
- Use of industry tools such as Nmap, Burp Suite, Wireshark, SQLMap, Hydra, Metasploit, Docker, Kali Linux, and pfSense.

## Repository Structure

```bash
.
├── artificial-intelligence-in-cybersecurity/
│   ├── artificial-intelligence-in-cybersecurity.docx
│   └── artificial-intelligence-in-cybersecurity.pdf
├── basic-pentesting-on-web-applications/
│   ├── basic-pentesting-on-web-applications.docx
│   └── basic-pentesting-on-web-applications.pdf
├── comprehensive-threat-modeling-based-on-shostack-methodology-stride/
│   ├── comprehensive-threat-modeling-based-on-shostack-methodology-stride.docx
│   └── comprehensive-threat-modeling-based-on-shostack-methodology-stride.pdf
├── implementation-of-dvwa-on-kali-linux/
│   ├── implementation-of-dvwa-on-kali-linux.docx
│   └── implementation-of-dvwa-on-kali-linux.pdf
├── linux-fundamentals-fhs-and-overthewire-bandit/
│   ├── linux-fundamentals-fhs-and-overthewire-bandit.docx
│   └── linux-fundamentals-fhs-and-overthewire-bandit.pdf
├── red-team-vs-blue-team/
│   ├── red-team-vs-blue-team.docx
│   └── red-team-vs-blue-team.pdf
├── target-identification-and-visual-analysis/
│   ├── target-identification-and-visual-analysis.docx
│   └── target-identification-and-visual-analysis.pdf
└── webgoat-simulation-and-owasp-top-10-application/
    ├── webgoat-simulation-and-owasp-top-10-application.docx
    └── webgoat-simulation-and-owasp-top-10-application.pdf
```

### Folder Notes

- `artificial-intelligence-in-cybersecurity/` documents an academic study on how AI concepts intersect with cybersecurity.
- `basic-pentesting-on-web-applications/` covers reconnaissance, enumeration, traffic interception, and OWASP Top 10 validation against a Spring Boot and PostgreSQL backend exposed through ngrok.
- `comprehensive-threat-modeling-based-on-shostack-methodology-stride/` captures threat modeling work using STRIDE and Shostack-inspired analysis.
- `implementation-of-dvwa-on-kali-linux/` documents the deployment and use of DVWA in a Kali-based lab environment.
- `linux-fundamentals-fhs-and-overthewire-bandit/` focuses on Linux internals, the FHS standard, permissions, and Bandit levels 0 through 15.
- `red-team-vs-blue-team/` shows offensive and defensive security activities around DVWA, including SQL injection, XSS, encryption, Wireshark analysis, and IPSec VPN protection.
- `target-identification-and-visual-analysis/` contains OSINT exercises for target identification, source correlation, and visual analysis.
- `webgoat-simulation-and-owasp-top-10-application/` documents WebGoat exercises and a security review of a Smart Trip backend with access-control and configuration findings.

## Prerequisites & Installation

This repository is documentation-first, so there is no build step or package installation required to read it. To review and reproduce the labs, you may need the following tools depending on the lab you want to study:

- Microsoft Word, LibreOffice, or another `.docx` viewer.
- A PDF reader for the rendered reports.
- Kali Linux for the Linux and pentesting exercises.
- Docker Desktop for labs that use WebGoat or containerized services.
- VirtualBox or a similar hypervisor for virtual-machine based scenarios.
- Tools commonly referenced in the reports: Nmap, Burp Suite, Wireshark, SQLMap, Hydra, Metasploit, CyberChef, pfSense, and ngrok.

If you want to open the material locally on Windows:

```bash
git clone https://github.com/LePeanutButter/infosec-practice-labs.git
cd Seguridad
code .
```

To install LibreOffice on Windows for viewing or editing the `.docx` files:

```bash
winget install --id TheDocumentFoundation.LibreOffice -e
```

## Usage Examples

Open any lab report directly from its folder:

```bash
Start-Process ".\linux-fundamentals-fhs-and-overthewire-bandit\linux-fundamentals-fhs-and-overthewire-bandit.pdf"
Start-Process ".\basic-pentesting-on-web-applications\basic-pentesting-on-web-applications.docx"
Start-Process ".\webgoat-simulation-and-owasp-top-10-application\webgoat-simulation-and-owasp-top-10-application.pdf"
```

Inspect the repository structure from PowerShell:

```bash
Get-ChildItem -Recurse
```

Typical lab reproduction commands referenced in the reports include:

```bash
docker run -it -p 127.0.0.1:8080:8080 webgoat/goatandwolf:v8.2.0
ngrok http 80
nmap -sV -Pn <target>
sqlmap -u "http://<target>/endpoint?id=1" --batch
```

## Technologies Used

- Bash and PowerShell for command-line practice and system inspection.
- Linux and Kali Linux for operational security labs.
- FHS, `/proc`, system internals, permissions, and UNIX file semantics.
- Docker and Docker Compose for local lab deployment.
- OpenSSL and CyberChef for cryptographic demonstrations.
- Wireshark for network traffic inspection.
- Nmap, Burp Suite Community Edition, HTTPX, Dirsearch, SQLMap, Hydra, and Metasploit Framework for web and network testing.
- DVWA and WebGoat as intentionally vulnerable training applications.
- pfSense and IPSec VPN concepts for defensive networking exercises.
- OSINT workflows and public-source correlation techniques.
- STRIDE and Shostack-style threat modeling.

## Authors / Credits

- [@lRicardol](https://github.com/lRicardol)
- [@LePeanutButter](https://github.com/LePeanutButter)
