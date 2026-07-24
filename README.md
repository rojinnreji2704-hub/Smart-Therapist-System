# 🎙️ AI Voice Transcription Web Application

An AI-powered voice transcription web application built with **React**, **TypeScript**, **Vite**, **Tailwind CSS**, and **shadcn/ui**. The application allows users to record or upload audio, transcribe it using **OpenAI Whisper (via Hugging Face Inference API)**, and securely manage data using **Supabase**.

---

## 🚀 Features

- 🎤 Record audio directly from the browser
- 📁 Upload audio files
- 🤖 AI-powered speech-to-text transcription
- 🌐 Whisper model integration through Hugging Face API
- 🔐 User Authentication (Supabase Auth)
- ☁️ Secure cloud database (Supabase)
- 📱 Responsive UI
- ⚡ Fast development with Vite
- 🎨 Modern UI using Tailwind CSS & shadcn/ui

---

## 🛠 Tech Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui

### Backend

- Supabase
  - Authentication
  - PostgreSQL Database
  - Storage (optional)
  - Row Level Security (RLS)

### AI

- Hugging Face Inference API
- OpenAI Whisper Model

---

# 📂 Project Structure

```
src/
│
├── components/
├── pages/
├── hooks/
├── services/
│   ├── supabase.ts
│   ├── whisper.ts
│
├── utils/
├── lib/
├── assets/
└── App.tsx

public/
```

---

# ⚙️ Installation

## Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>

cd <PROJECT_NAME>
```

## Install Dependencies

```bash
npm install
```

## Start Development Server

```bash
npm run dev
```

Open:

```
http://localhost:5173
```

---

# 📦 Build

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

---

# 🌍 Environment Variables

Create a `.env` file in the root directory.

```env
# Supabase
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY

# Hugging Face
VITE_HUGGINGFACE_API_KEY=hf_xxxxxxxxxxxxxxxxxxxxxxxxx
```

Never commit your `.env` file.

---

# 🔐 Supabase Setup

## 1. Create a Supabase Project

Go to

https://supabase.com

Create a new project.

---

## 2. Enable Authentication

Authentication →

Enable:

- Email/Password
- Google (optional)
- GitHub (optional)

---

## 3. Create Database Tables

Example:

```sql
create table transcriptions (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  audio_url text,
  transcript text,
  created_at timestamp default now()
);
```

---

## 4. Enable Row Level Security

Enable RLS.

Example Policy:

```sql
create policy "Users can manage their own transcriptions"

on transcriptions

for all

using (auth.uid() = user_id);
```

---

# 🤖 Hugging Face Whisper Integration

Create a Hugging Face account.

https://huggingface.co

Generate an Access Token.

Go to:

Settings → Access Tokens

Create a Read Token.

Store it inside:

```env
VITE_HUGGINGFACE_API_KEY=hf_xxxxxxxxxxxxxx
```

Example Whisper Model:

```
openai/whisper-large-v3
```

Example API Endpoint:

```
https://api-inference.huggingface.co/models/openai/whisper-large-v3
```

---

# 🔄 AI Workflow

```
User Uploads Audio
          │
          ▼
Frontend
          │
          ▼
Hugging Face Whisper API
          │
          ▼
Receive Transcript
          │
          ▼
Store Transcript in Supabase
          │
          ▼
Display Results
```

---

# 📜 Available Scripts

Start development

```bash
npm run dev
```

Build

```bash
npm run build
```

Preview production

```bash
npm run preview
```

Lint

```bash
npm run lint
```

---

# 📡 Deployment

This project can be deployed on:

- Vercel
- Netlify
- GitHub Pages
- Cloudflare Pages

Remember to configure the environment variables in your deployment platform.

---

# 🔒 Security

- Never expose API keys publicly.
- Enable Supabase Row Level Security (RLS).
- Validate uploaded audio files.
- Restrict accepted audio formats.
- Store secrets in environment variables.

---

# 📸 Future Enhancements

- Speaker Identification
- Real-time Streaming Transcription
- Multiple Language Detection
- Translation
- AI Summary Generation
- Export as PDF
- Export as DOCX
- Transcript Search
- Chat with Transcript
- Audio History Dashboard

---

# 👨‍💻 Development Workflow

1. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

2. Commit changes.

```bash
git commit -m "Add new feature"
```

3. Push branch.

```bash
git push origin feature/new-feature
```

4. Open a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 🙌 Acknowledgements

- React
- Vite
- Tailwind CSS
- shadcn/ui
- Supabase
- Hugging Face
- OpenAI Whisper

---

## 🔗 Project Information

Lovable Project:

https://lovable.dev/projects/f27353a2-4df0-4ebd-9e9b-99b8de42872d

---

## ⭐ If you found this project useful

Give the repository a ⭐ on GitHub to support the project.
