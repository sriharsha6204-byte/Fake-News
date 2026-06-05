# 🔍 AI Fake News Detector

Real-Time News Verification System powered by **BERT + NLP + 4 Live APIs**

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js + Vite |
| Backend | Python Flask |
| AI Model | BERT (facebook/bart-large-mnli) |
| NLP Engine | Rule-based pattern matching |
| Fact Check | Google Fact Check Tools API |
| News | NewsAPI.org + MediaStack |
| Reference | Wikipedia REST API |

## Quick Start

### 1. Backend
```bash
cd backend
cp .env.example .env        # add your API keys
pip install -r requirements.txt
python app.py               # runs on http://localhost:5000
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev                 # runs on http://localhost:5173
```

## API Keys Needed (all FREE)
- **Google Fact Check** → https://console.cloud.google.com
- **NewsAPI** → https://newsapi.org/register
- **MediaStack** → https://mediastack.com/signup/free
- **Wikipedia** → No key needed!

## Features
- BERT zero-shot classification (fake/real/misleading/propaganda/satire)
- NLP rule-based analysis (30+ signal patterns)
- Score fusion: 60% BERT + 40% NLP
- Google Fact Check real verdicts
- Live news headlines from NewsAPI + MediaStack
- Wikipedia verified summaries
- 19 language auto-detection
- Confidence meter + threat score
- Suspicious phrase detection
- Propaganda technique identification

## Project Structure
```
fake-news-detector/
├── backend/
│   ├── app.py              ← Flask server + BERT + NLP + 4 APIs
│   ├── requirements.txt
│   ├── .env.example
│   ├── gunicorn_config.py  ← for Render.com deployment
│   ├── start.bat           ← Windows one-click start
│   └── start.sh            ← Mac/Linux one-click start
├── frontend/
│   ├── src/
│   │   ├── App.jsx         ← Main React component
│   │   ├── App.css         ← Styles
│   │   └── main.jsx        ← Entry point
│   ├── public/
│   │   └── index.html
│   ├── package.json
│   └── vite.config.js
├── SETUP.md                ← Detailed setup guide
└── README.md               ← This file
```

## Deployment (Free)
- **Backend** → Render.com (use gunicorn_config.py)
- **Frontend** → Vercel or Netlify
- See SETUP.md for full deployment instructions
