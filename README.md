# Zeeshan Academy 🎓

AI English learning app for Urdu-speaking students (Class 5–12).
Built with React + Vite. AI teacher powered by Claude.

## Deploy (GitHub → Vercel)

1. Upload this whole folder to a GitHub repository.
2. Go to vercel.com → Add New Project → Import your repository.
3. Vercel auto-detects Vite. Click Deploy.
4. In Vercel: Project → Settings → Environment Variables, add:
   - Name: ANTHROPIC_API_KEY
   - Value: your key from console.anthropic.com
5. Redeploy. Done — AI chat, AI questions and writing correction now work.

## Run locally

npm install
npm run dev        (app runs, but AI needs Vercel — use `npx vercel dev` for full local AI)
