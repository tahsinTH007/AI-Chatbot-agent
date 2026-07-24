<div align="center">

# 🤖 AI ChatBot

### An intelligent, context-aware conversational assistant powered by modern LLMs

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Demo](#-demo) • [Features](#-features) • [Getting Started](#-getting-started) • [Tech Stack](#-tech-stack) • [Contributing](#-contributing)

</div>

---

## 📖 Overview

**AI ChatBot** is a full-stack conversational assistant that lets users chat naturally with an AI model, complete with streaming responses, conversation history, and a clean, responsive UI. Built to be easy to self-host, extend, and plug into your own LLM provider.

## 🎬 Demo

<div align="center">
  <img src="docs/demo.gif" alt="AI ChatBot Demo" width="700"/>
</div>

> Replace `docs/demo.gif` with a real screen recording or screenshot of your app.

## ✨ Features

- 💬 **Real-time streaming responses** — token-by-token output, no waiting for the full reply
- 🧠 **Context-aware conversations** — maintains chat history and memory across turns
- 🔌 **Pluggable model backend** — swap in OpenAI, Anthropic, or a self-hosted model
- 🎨 **Modern, responsive UI** — works seamlessly across desktop and mobile
- 🔐 **Auth-ready** — session/user support out of the box
- 📝 **Markdown & code rendering** — syntax-highlighted code blocks in responses
- 🌗 **Light/Dark mode**
- 💾 **Persistent chat history** — stored per user in a database

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Node.js / NestJS |
| Database | PostgreSQL |
| AI Provider | Anthropic / OpenAI API |
| Deployment | Vercel / Docker |

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm / yarn / pnpm
- An API key from your chosen LLM provider

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/ai-chatbot.git
cd ai-chatbot

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
```

### Environment Variables

Create a `.env.local` file in the root directory:

```env
AI_API_KEY=your_api_key_here
DATABASE_URL=your_database_url_here
NEXTAUTH_SECRET=your_secret_here
```

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

## 📁 Project Structure

```
ai-chatbot/
├── app/                # App routes & pages
├── components/         # Reusable UI components
├── lib/                # API clients, helpers, utilities
├── prisma/             # Database schema & migrations
├── public/              # Static assets
├── styles/             # Global styles
└── README.md
```

## 🗺 Roadmap

- [ ] Multi-model support (switch providers on the fly)
- [ ] Voice input/output
- [ ] File & image uploads in chat
- [ ] Plugin/tool-calling support
- [ ] Team/workspace collaboration

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 📬 Contact

Have questions or feedback? Open an issue or reach out.

---

<div align="center">
Made with ❤️ using AI
</div>
