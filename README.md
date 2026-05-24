# HYTRIX Website — Vercel Deployment

## Project Structure
```
├── api/
│   └── chat.js        ← Serverless function (AI proxy using Groq - FREE)
├── public/
│   └── index.html     ← Your website
├── vercel.json        ← Routing config
├── .gitignore
└── README.md
```

## Deploy Steps

### 1. Push to GitHub
Upload all files maintaining this folder structure.

### 2. Import to Vercel
- Go to https://vercel.com → Add New Project
- Import your GitHub repository
- Leave all build settings as default
- Click Deploy

### 3. Add Environment Variable ⚠️ Required
Get your FREE Groq API key from: https://console.groq.com
(No credit card required)

In Vercel Dashboard → Settings → Environment Variables:

| Name           | Value                    |
|----------------|--------------------------|
| `GROQ_API_KEY` | `gsk_your-key-here`      |

### 4. Redeploy
After adding the environment variable:
Vercel Dashboard → Deployments → Redeploy

## Notes
- AI chat uses Groq (llama-3.1-8b-instant) — completely FREE
- No credit card needed
- API key stored securely in Vercel — never in your code
