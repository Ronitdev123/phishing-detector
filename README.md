# 🛡️ Phishing Website Detector

A web app that analyzes URLs and website content to detect phishing attempts using heuristics, domain intelligence, and content analysis.

## Features
- URL structure analysis (IP hosts, @ tricks, suspicious TLDs)
- Brand impersonation detection
- WHOIS domain age + TLS certificate checks
- Off-domain password form detection
- Urgency language detection

## Tech Stack
- Python 3.10+ / Flask
- BeautifulSoup4, tldextract, python-whois
- Vanilla HTML/CSS/JS frontend

## Run Locally
\`\`\`bash
git clone https://github.com/YOUR_USERNAME/phishing-detector.git
cd phishing-detector
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
\`\`\`

Open http://localhost:5000

## How It Works
Score 0–100 based on weighted findings:
- 0–34 → ✅ Safe
- 35–69 → ⚠️ Suspicious
- 70+ → 🚨 Phishing

## License
MIT
