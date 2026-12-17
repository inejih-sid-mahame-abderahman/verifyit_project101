# 🛡️ VerifyIt — AI-Powered Scam Detection & Digital Trust

**Check before you trust. Stay safe online.**

VerifyIt is a digital safety platform that helps people identify suspicious messages, understand potential scam indicators, and make more informed decisions before responding. It focuses on everyday digital threats such as phishing messages, fake account alerts, fraudulent job offers, fake prizes, and mobile-money scams.

🌐 **Live Demo:** https://verifyitplatform101.vercel.app/

---

## 📌 The Problem

Scammers use SMS, WhatsApp, email, and other communication channels to impersonate trusted organizations, create urgency, and trick people into revealing sensitive information or transferring money.

Many people struggle to distinguish legitimate communications from convincing scams, especially when messages imitate familiar services or use urgent warnings.

VerifyIt aims to make scam awareness more accessible by explaining suspicious patterns in clear language and offering practical safety recommendations.

## 💡 Our Solution

VerifyIt combines automated message analysis, warning-phrase highlighting, safety guidance, and community reporting in one web platform.

Instead of simply presenting a verdict, the platform helps users understand *why* a message may be suspicious and what precautions they can take.

## ✨ Features

### 🔍 1. Suspicious Message Analysis
- Check SMS, WhatsApp messages, and emails.
- Identify potentially suspicious phrases and patterns.
- Present an analysis with explanations and practical recommendations.
- Help users recognize common phishing tactics.

### 🚩 2. Explainable Warning Signs
Highlight potential red flags, including:
- Urgent demands to act within a short deadline.
- Threats of account suspension or service interruption.
- Requests for sensitive personal or account information.
- Suspicious or unverified external links.

### 📸 3. Private Evidence Vault
- Upload screenshots of suspicious messages.
- Use Supabase Authentication for account access.
- Store evidence using Supabase Storage.
- Encourage users to redact personal information before uploading.

**Privacy note:** Storage privacy depends on the bucket configuration and access controls. Configure and verify these before storing sensitive evidence.

### 🌍 4. Community Scam Reporting
- Explore reported scam patterns.
- Share suspicious messages to raise awareness.
- Help others recognize recurring fraud tactics.

Community reporting is intended to support awareness, not to guarantee that every submitted report is verified.

### 🌐 5. Multilingual Interface
The platform provides language options for:
- English
- French
- Arabic

Our goal is to make digital safety information more accessible to diverse communities, including people in Mauritania.

### 🛡️ 6. Safety-First Guidance
VerifyIt encourages users to:
- Avoid clicking suspicious links.
- Verify messages through independently trusted channels.
- Never disclose PINs, passwords, or one-time verification codes.
- Treat automated results as guidance rather than absolute proof.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application programming |
| Django | Backend framework and server-side application |
| Supabase Auth | User authentication |
| Supabase Storage | Screenshot and evidence uploads |
| Google Gemini API | Optional AI-powered message analysis |
| SQLite | Local Django framework sessions |
| HTML, CSS, JavaScript | Web interface |
| Vercel | Publicly deployed frontend/application entry point |

**Architecture note:** The starter implementation uses local Django SQLite for framework sessions; it does not currently provide Supabase Database-based verification history. Gemini analysis is optional, and the application can use an explicitly labelled heuristic fallback when AI analysis is unavailable.

The deployed application and the local starter configuration may differ. Refer to the actual deployment and repository configuration when verifying individual components.

---

## 🏗️ How It Works

1. **Submit a message:** The user pastes a suspicious message into the checker.
2. **Analyze potential risks:** The application evaluates the message using its configured analysis method.
3. **Review warning signs:** Suspicious phrases and possible phishing indicators are presented to the user.
4. **Read the recommendations:** The user receives practical precautions for handling the message.
5. **Protect and report:** Where supported, users can upload evidence or contribute to community awareness.

The system is designed to assist human judgment, not replace it. False positives and false negatives are possible.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or another version supported by the project's dependencies.
- pip
- A Supabase project for authentication and storage.
- An optional Gemini API key for AI-powered analysis.

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

Replace the placeholders with your actual repository URL and directory.

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Linux or macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy the example configuration:

```powershell
Copy-Item .env.example .env
```

On Linux or macOS:

```bash
cp .env.example .env
```

Add the required Supabase project URL and keys to `.env`. Configure the Gemini API key if you want to enable AI analysis.

Never commit `.env` or expose service-role keys in frontend code or public repositories.

### 4. Configure Supabase Storage

Create a private bucket named:

```text
verification-uploads
```

Configure and test the necessary access policies so users can access only the evidence they are authorized to view.

### 5. Run Django checks and migrations

```bash
python manage.py check
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open the application at:

http://127.0.0.1:8000/

**Note:** These instructions describe the local Django starter. The public deployment may use a different hosting and runtime configuration.

---

## 🔐 Security and Privacy

Digital safety is central to VerifyIt's purpose.

- Never commit API keys, passwords, or private credentials.
- Redact names, phone numbers, financial details, and verification codes from screenshots.
- Keep evidence storage private and test access controls.
- Use HTTPS in production.
- Verify authentication, authorization, upload validation, and storage policies before handling sensitive data.
- Avoid treating user-submitted reports as verified facts without an appropriate review process.

VerifyIt provides automated assistance, not a guarantee that a message is safe or fraudulent.

---

## 🗺️ Roadmap

Potential areas for future development include:

- Improved detection accuracy and fewer false positives.
- Stronger support for Arabic and Mauritanian scam patterns.
- Better coverage of local mobile-money fraud scenarios.
- Expanded community reporting and moderation.
- Optional verification history backed by a database.
- Additional digital-safety education and awareness resources.

These are development goals, not claims that every capability is already implemented.

---

## 🌍 Our Mission

We believe everyone deserves the knowledge and tools to navigate the digital world more safely.

VerifyIt aims to make scam awareness practical, accessible, and understandable—helping individuals pause, recognize warning signs, and verify suspicious messages before taking action.

**Check before you click. Think before you trust.**

🌐 **Try the live application:** https://verifyitplatform101.vercel.app/

---

## ⚠️ Disclaimer

VerifyIt is an informational digital-safety tool. Its results may be incomplete or inaccurate and should not be treated as definitive proof of fraud or legitimacy. Always verify important communications through official channels.

