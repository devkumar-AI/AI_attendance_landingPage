# 🎓 SnapClass — AI Attendance Landing Page

A responsive marketing landing page for **SnapClass**, an AI-powered attendance system for classrooms that uses computer vision and voice biometrics to automate attendance tracking.

🔗 **Live App:** [ai-snapclass.streamlit.app](https://ai-snapclass.streamlit.app/)
🌐 **Landing Page:** [ai-attendance-landing-page.vercel.app](https://ai-attendance-landing-page.vercel.app/)

---

## About

This repo contains the **promotional landing page** for the SnapClass platform, built with Flask and vanilla HTML/CSS/JS. It showcases the product's features, the teacher and student workflows, and the underlying tech stack.

---

## Project Structure

```
├── app.py                  # Minimal Flask server
├── requirements.txt        # Dependencies (flask)
├── templates/
│   └── index.html          # Landing page template
└── static/
    ├── css/styles.css       # All page styles
    ├── js/script.js         # JS interactions
    └── img/
        ├── app_logo.png     # Brand logo
        └── demo/            # Product screenshots
```

---

## Features Showcased

- **AI Face Analysis** — Recognizes students from a single class photo using neural networks
- **Sequential Voice ID** — Matches student voices against stored biometric embeddings in real-time
- **QR-Driven Roster** — Auto-generates QR codes for instant student enrollment via course codes

---

## Page Sections

| Section | Description |
|---|---|
| Hero | Headline, CTA, and floating demo screenshots |
| Features | Three core AI capabilities |
| Teacher's Journey | 6-step workflow walkthrough with screenshots |
| Tech Stack | Platform, Vision AI, Audio AI, and Storage technologies |

---

## Tech Stack (of the SnapClass app itself)

- **Platform** — Streamlit & Flask
- **Vision AI** — Face recognition & registration
- **Audio AI** — Voice embeddings for biometric ID
- **Storage** — Supabase Cloud

---

## Setup

```bash
pip install flask
python app.py
```

Visit `http://localhost:5002`

---

> This repo is the **landing page only**, deployed at [ai-attendance-landing-page.vercel.app](https://ai-attendance-landing-page.vercel.app/). The core AI attendance application is hosted separately at [ai-snapclass.streamlit.app](https://ai-snapclass.streamlit.app/).
