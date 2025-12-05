# Content Studio

AI-powered SEO content creation tool with multiple specialized agents.

## Features

- 5 AI Agents: Writer, SEO Wizard, Plagiarism Checker, AI Detector, Editor
- Client management with voice/tone settings
- Keyword extraction from Google SERP results
- Beautiful Apple-inspired UI

## Deploy to Vercel (Easiest)

### Step 1: Get the code on GitHub

1. Create a new repo at github.com
2. Upload all these files to it

### Step 2: Deploy

1. Go to [vercel.com](https://vercel.com)
2. Sign up/Login with GitHub
3. Click "New Project"
4. Import your GitHub repo
5. Add Environment Variable:
   - Name: `ANTHROPIC_API_KEY`
   - Value: Your API key from [console.anthropic.com](https://console.anthropic.com)
6. Click Deploy

Done! You'll get a URL like `content-studio-xyz.vercel.app`

## Run Locally

```bash
npm install
cp .env.example .env.local
# Edit .env.local with your API key
npm run dev
```

Open http://localhost:3000

## Tech Stack

- Next.js 14
- React 18
- Tailwind CSS
- Lucide Icons
- Claude API (Sonnet)
