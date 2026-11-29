# 🛡️ SiteWatch — Website Security & Certificate Analyzer

SiteWatch is a modular website **security configuration assessment** tool. Give it a domain or URL and it passively inspects the publicly observable **DNS, TLS and HTTP/HTTPS** settings, then turns the observations into an evidence-based report with a **0–100 score, a letter grade, severity-rated findings and mitigation plans**.

> **Course:** CySE 228 — Network and Internet Security Sessional
> **Department of Cyber Security Engineering, University of Frontier Technology, Bangladesh**
> **Supervisor:** Md Masud Rana, Lecturer · **Group 13** · Session 2023-24

![SiteWatch dashboard](docs/screenshots/06-dashboard-results.png)

---

## 📑 Table of Contents

- [Why SiteWatch?](#-why-sitewatch)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [How It Works](#-how-it-works)
- [Scoring Model](#-scoring-model)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Sample Results](#-sample-results)
- [Testing](#-testing)
- [Limitations](#-limitations)
- [Responsible Use](#-responsible-use)
- [Future Work](#-future-work)
- [Team](#-team)

---

## 🎯 Why SiteWatch?

Website security checks are usually scattered across different tools: one for TLS certificates, one for DNS records, one for HTTP headers. Each uses its own terminology, which makes problems easy to miss and hard to explain to non-specialists.

SiteWatch brings these checks into **one consolidated, evidence-based report**, and is deliberately honest about what its signals do and do not prove.

---

## ✨ Features

| Analyzer | What it checks |
| --- | --- |
| **TLS Analyzer** | Certificate metadata, hostname/SAN matching, expiry (30-day warning), certificate-chain validation, revocation status (OCSP/CRL), supported protocol versions, weak keys and weak cipher suites |
| **DNS Analyzer** | DNSSEC-related records, CAA, resolver consistency (Google 8.8.8.8, Cloudflare 1.1.1.1, Quad9 9.9.9.9), SPF and DMARC |
| **HTTP Analyzer** | HTTPS redirection, security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy), cookie flags (Secure / HttpOnly / SameSite), basic mixed-content indicators |
| **Compliance Analyzer** | Trust and privacy signals (GDPR/cookie consent, PCI DSS payment indicators, ISO 27001/SOC 2 references, EV certificate OID, `security.txt`, accessibility markup, …). **Signals only, not certification.** |

**Platform features**

- 🔐 User accounts with login and registration
- 🔎 Single-target and **bulk scanning** (up to 20 sites per job, paste or CSV import)
- 📊 Dashboard with score ring, severity breakdown and 7-day scan activity
- 🕸️ **Attack Surface Graph** that visualizes DNS / TLS / HTTP / Compliance results per target
- 🧩 Server banner correlation against NVD CPE data
- 🗂️ Scan history with one-click **HTML, PDF and JSON** exports
- ⏰ Optional recurring scans
- 🔔 Slack / Discord webhook alerts for high and critical findings
- 🧾 Every finding includes **observed evidence**, a **mitigation plan** and reference links

---

## 🖼️ Screenshots

### Authentication

| Login | Create account | Account created |
| --- | --- | --- |
| ![Login](docs/screenshots/01-login.png) | ![Register](docs/screenshots/02-register.png) | ![Account created](docs/screenshots/03-account-created.png) |

### Dashboard & scanning

| Empty dashboard | Live scan in progress |
| --- | --- |
| ![Empty dashboard](docs/screenshots/04-dashboard-empty.png) | ![Scan in progress](docs/screenshots/05-scan-in-progress.png) |

**Dashboard with results**

![Dashboard with results](docs/screenshots/06-dashboard-results.png)

### Analysis results

**Attack Surface Graph**

![Attack surface graph](docs/screenshots/08-attack-surface-graph.png)

**Findings & mitigation plans**

![Findings and mitigation plans](docs/screenshots/10-findings-mitigation.png)

**Compliance & Trust indicators**

![Compliance indicators](docs/screenshots/07-compliance-indicators.png)

**Server banner correlation**

![Vulnerable software versions](docs/screenshots/09-vulnerable-software.png)

**Severity breakdown and scan activity**

![Severity and activity](docs/screenshots/11-severity-activity.png)

### Bulk scanning

| Enter targets | Scan running |
| --- | --- |
| ![Bulk scan input](docs/screenshots/12-bulk-scan-input.png) | ![Bulk scan running](docs/screenshots/13-bulk-scan-running.png) |

### History, reports & profile

**Scan history**

![Scan history](docs/screenshots/14-scan-history.png)

**Exported HTML report**

<img src="docs/screenshots/16-html-report.png" alt="HTML report" width="520">

**Profile & webhook settings**

![Profile](docs/screenshots/15-profile.png)

---

## ⚙️ How It Works

SiteWatch uses an **orchestrator-based** architecture:

```
User / API
    │  POST /api/v1/analyze
    ▼
Input validation & normalization  (SSRF guard, hostname checks)
    │
    ▼
Orchestrator ──► TLS Analyzer ─┐
              ├► DNS Analyzer ─┤──► Findings (title, evidence, severity, recommendation)
              ├► HTTP Analyzer ┤
              └► Compliance   ─┘
                                   │
                                   ▼
                         Scoring engine ──► Report generator ──► JSON / HTML / PDF
                                   │
                                   ▼
                            SQLite (scan history)
```

Analyzers are independent, run concurrently where safe, and a failure in one (for example a DNS timeout) is recorded without crashing the whole scan. A failed check is never silently shown as a pass.

---

## 📐 Scoring Model

The score starts at **100** and deducts points per finding:

| Severity | Deduction |
| --- | --- |
| CRITICAL | −25 |
| HIGH | −15 |
| MEDIUM | −8 |
| LOW | −3 |
| INFO | 0 |

`Score = max(0, 100 − total deductions)`

| Score | Grade |
| --- | --- |
| 90–100 | **A** |
| 75–89 | **B** |
| 60–74 | **C** |
| 40–59 | **D** |
| < 40 | **F** |

> The score is a **project-defined prioritization aid**, not an industry standard or a security guarantee.

---

## 🧰 Tech Stack

| Purpose | Technology |
| --- | --- |
| Language | Python 3.11+ |
| API | FastAPI + Uvicorn |
| Database | SQLite + SQLModel |
| TLS / certificates | `cryptography`, `pyOpenSSL` |
| DNS | `dnspython` |
| HTTP client | `httpx` (async) |
| Reports | Jinja2 (HTML), WeasyPrint (optional PDF) |
| Testing | `pytest` |
| Deployment | Docker + docker-compose |
| Environment | Ubuntu 22.04 LTS |

<!-- EDIT: add your frontend framework here if the dashboard uses one (e.g. React, Vite, Bootstrap) -->

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or newer
- Git
- (Optional) Docker and docker-compose

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

### 2. Create a virtual environment and install dependencies

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file (this file is git-ignored, so never commit it):

```env
# EDIT: use the variable names your project actually reads
SCAN_ACCESS_KEY=choose-a-strong-secret
SECRET_KEY=choose-another-strong-secret
DATABASE_URL=sqlite:///./sitewatch.db
```

The **scan access key** is required by the dashboard for every scan.

### 4. Run the backend

```bash
# EDIT: change "app.main:app" to your real module path
uvicorn app.main:app --reload --port 8000
```

API docs (FastAPI): `http://localhost:8000/docs`

### 5. Open the dashboard

<!-- EDIT: replace with how your frontend is started, e.g. "cd frontend && npm install && npm run dev" -->

Open the dashboard in your browser, register an account and sign in.

### Run with Docker (optional)

```bash
docker-compose up --build
```

---

## 🕹️ Usage

1. **Register** an account and **sign in**. Email verification is not enabled yet.
2. On the **Dashboard**, enter a public domain or URL (e.g. `https://example.com/`).
3. Enter your **scan access key** and click **Start assessment**.
4. Watch the live progress, then review the **score, findings, evidence and mitigation plans**.
5. Open **Scan History** to re-open past assessments or export them as **HTML / PDF / JSON**.
6. For many sites, switch to **Bulk Scan**, paste up to 20 targets (one per line) or import a CSV, then click **Start bulk scan**.
7. In **My Profile**, optionally add a Slack/Discord webhook to be alerted about high and critical findings.

### API example

```bash
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d '{"target": "example.com"}'
```

<!-- EDIT: add any auth header your API requires -->

---

## 📈 Sample Results

Passive scans run during development:

| Target | Score | Grade | Findings |
| --- | --- | --- | --- |
| www.w3schools.com | 84/100 | B | 3 |
| www.ministryoftesting.com | 77/100 | B | 3 |
| academybugs.com | 67/100 | C | 6 |
| demoqa.com | 67/100 | C | 7 |

Typical findings include missing clickjacking protection (no `X-Frame-Options` / CSP `frame-ancestors`), session cookies lacking `Secure` or `HttpOnly`, missing HSTS/CSP headers, and missing CAA/SPF/DMARC records.

---

## 🧪 Testing

```bash
pytest
```

The test plan covers input validation, certificate expiry and hostname mismatch, chain-validation failures, revocation "unknown" handling, legacy TLS versions, DNSSEC record-vs-validation, CAA absence, resolver mismatches, missing headers, cookie flags, deterministic scoring and partial analyzer failures.

---

## ⚠️ Limitations

- SiteWatch is a **configuration assessment** tool, **not** a penetration-testing platform. It does not test for SQL injection, XSS, CSRF, authentication bypass or access-control flaws.
- DNSSEC record detection is not full cryptographic validation.
- Resolver differences are an indicator to investigate, not proof of cache poisoning.
- OCSP/CRL lookups can be unavailable, so revocation may be reported as *unknown*.
- EV/OV indicators and trust seals **do not prove** PCI DSS, ISO 27001 or any other compliance.
- "No identifiable server version disclosed" does **not** mean the server has no vulnerable software.
- A good score does **not** guarantee a website is secure.

---

## 🔒 Responsible Use

SiteWatch sends network requests to the target. **Only scan domains you own or have explicit permission to assess.** Keep scan frequency reasonable. The author(s) accept no responsibility for misuse.

The tool validates targets and guards against SSRF by rejecting loopback, private, link-local and multicast ranges, and by revalidating redirect destinations.

---

## 🔮 Future Work

- Authenticated assessment profiles with owner-supplied test accounts
- Stronger DNSSEC validation using a validating resolver or full chain-of-trust check
- Historical trend charts
- Scheduled scans with expiry and change notifications
- Certificate Transparency and load-balancer endpoint comparison
- Smarter crawling for mixed-content and policy analysis

---

## 👥 Team

| Name | Role |
| --- | --- |
| **Tahmid Ezaz** | Group 13 member |
| **Saydi Hasan Parash** | Group 13 member |
| **Md. Firoz Hasan** | Group 13 member |

Submitted to **Md Masud Rana**, Lecturer, Department of Cyber Security Engineering, University of Frontier Technology, Bangladesh.

---

## 📄 License

<!-- EDIT: choose a license (e.g. MIT) and add a LICENSE file, or remove this section -->
This project was developed for academic purposes.
