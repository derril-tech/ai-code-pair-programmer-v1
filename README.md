# 🤖 AI Code Pair Programmer
**with AutoGen Multi-Agent Framework**

🌐 **See the Live Application**: [https://ai-code-pair-programmer.vercel.app/](https://ai-code-pair-programmer.vercel.app/)

> **Ship faster with an AI pair programmer that plans, codes & critiques with you. Watch Planner, Coder, and Critic agents collaborate in a live graph to propose patches, explain them, and iterate with you.** ⚡

---

## ✨ Features

### 🎯 **Core Functionality**
- 🤖 **Multi-Agent Collaboration** - Watch Planner, Coder, and Critic agents work together to solve coding tasks
- 📝 **GitHub Context Integration** - Attach GitHub issues, file paths, PRs, commits, or branches to provide real repo context
- 🔍 **Transparent Agent Timeline** - Inspect the full agent conversation with reasoning, code snippets, and decision flow
- 📋 **Patch-Ready Code Output** - View summarized patches with syntax highlighting and copy code directly into your editor
- 📊 **Project & Session Management** - Organize conversations into projects and revisit previous sessions
- 💬 **Real-Time Updates** - Server-Sent Events (SSE) for live agent progress streaming

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Clean, professional interface with gradient accents
- 🌙 **Dark Mode First** - Beautiful dark theme optimized for coding sessions (light mode supported)
- 📱 **Fully Responsive** - Optimized for desktop, tablet, and mobile with touch-friendly targets
- ♿ **Accessible** - WCAG AA compliant with keyboard navigation and screen reader support
- 🎯 **Intuitive Interface** - 3-column playground layout (Input | Timeline | Results)

### 📊 **Dashboard Features**
- 📈 **Job History** - View all agent runs with status badges and timestamps
- 🔍 **Project Organization** - Create and manage multiple projects
- 📝 **Session Details** - Quick access to previous conversations
- 👁️ **Full Message History** - Complete agent conversation log for each session

### 🚀 **Advanced Features**
- 🔄 **Real-Time Streaming** - SSE for instant agent progress updates
- 💾 **Persistent Storage** - All conversations saved to Supabase PostgreSQL
- ⚡ **Fast Response** - Adaptive polling and optimistic UI updates
- 🎨 **Code Syntax Highlighting** - Beautiful code formatting with theme-aware highlighting
- 📤 **Export Conversations** - Download conversations as markdown files
- 🔗 **Advanced GitHub Context** - Support for issues, files, PRs, commits, and branch listings

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework with async support
- **AutoGen** - Multi-agent orchestration framework
- **OpenAI API** - GPT-4.1-mini for agent intelligence
- **Python 3.11+** - Latest features and performance

### **Frontend** ⚛️
- **Next.js 15** - React 19 with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Beautiful component library
- **Lucide React** - Modern icon set
- **react-syntax-highlighter** - Code syntax highlighting

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with schema `autogen_paircoder`
- **Upstash Redis** - Serverless job queue & caching with prefix `autogen_paircoder`

### **External APIs** 🔌
- **GitHub REST API** - Fetch issues, files, PRs, commits, and branches
- **OpenAI API** - GPT-4.1-mini for agent responses

### **Deployment** 🚀
- **Railway** - Backend API deployment
- **Vercel** - Frontend deployment (also Railway-ready)

---



### 🏠 Homepage
![Homepage](web/public/opengraph-image.png)
*Beautiful landing page with hero video background, feature grid, and clear value proposition*

### 🎮 Playground
*Interactive 3-column interface: Task input (left), Agent timeline (center), Results panel (right)*

### 📊 Dashboard
*Comprehensive dashboard with job history, project management, and session overview*

---

## 📖 User Guide

### 🎮 Using the Playground

1. **Describe Your Task**
   - Enter your coding task in the left panel
   - Example: *"Extract a reusable useAgent hook and update all components to use it"*

2. **Add GitHub Context (Optional)**
   - Paste a GitHub issue URL: `https://github.com/owner/repo/issues/123`
   - Or provide a file path: `src/hooks/useAgent.ts`
   - Or reference a PR, commit, or branch

3. **Select Project**
   - Choose an existing project or create a new one
   - Projects help organize your conversations

4. **Run AutoGen**
   - Click **"Run with AutoGen"** button
   - Watch agents collaborate in real-time

5. **View Results**
   - **Agent Timeline** (center): See Planner → Coder → Critic conversation flow
   - **Results Panel** (right): View summary and patch-style code suggestions
   - **Export**: Download conversation as markdown or copy code directly

### 📊 Using the Dashboard

1. **View Job History**
   - Browse all your agent sessions
   - See status badges (Running, Completed)
   - Check timestamps and agent participation

2. **Manage Projects**
   - Navigate to **Projects** page
   - Create new projects for organization
   - Delete projects when no longer needed

3. **Review Sessions**
   - Click any job card to view full conversation
   - See complete agent reasoning and code suggestions
   - Re-run or extend previous sessions

---

## 🚀 Getting Started

### Prerequisites

- **Node.js 20+** and **pnpm** (or npm)
- **Python 3.11+**
- Accounts for:
  - **Railway** (API deployment) or local development
  - **Vercel** (frontend deployment) or local development
  - **Supabase** (database)
  - **Upstash** (Redis)
  - **OpenAI** (API key)
  - **GitHub** (personal access token - optional, for GitHub context)

---

## 🎨 Customization

### Theme Options
- 🌙 **Dark Mode** - Default theme optimized for coding (set in `layout.tsx`)
- ☀️ **Light Mode** - Bright, clean interface
- 🖥️ **System** - Follows OS preference (if enabled)


---

## 📝 Notes & Limitations

- **Agent Rounds**: Maximum 3 rounds of Planner ↔ Coder ↔ Critic collaboration for deterministic termination
- **GitHub Context**: Supports issues, files, PRs, commits, and branch listings with Redis caching (TTL 60-300 seconds)
- **Rate Limits**: GitHub API calls are cached in Redis to respect rate limits
- **File Size**: Large files may be truncated for context limits
- **Session Persistence**: All conversations are stored in Supabase PostgreSQL
- **Mobile Optimized**: Full responsive design with touch-friendly targets (44px minimum)

---

## 👨‍💻 Creator

**Created by [Derril Filemon](https://github.com/derril-tech)**

- 🌐 **Website**: [derril-tech.github.io](https://derril-tech.github.io)
- 💼 **LinkedIn**: [Derril Filemon](https://www.linkedin.com/in/derril-filemon-a31715319)
- 🐙 **GitHub**: [@derril-tech](https://github.com/derril-tech)

---

## 🙏 Acknowledgments

- **OpenAI** - For GPT-4.1-mini API
- **Microsoft AutoGen** - For multi-agent orchestration framework
- **Supabase** - For PostgreSQL database & infrastructure
- **Upstash** - For serverless Redis caching
- **Railway** - For backend deployment platform
- **Vercel** - For frontend deployment platform
- **Next.js Team** - For the amazing React framework
- **shadcn/ui** - For beautiful, accessible components

---

## 📞 Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/derril-tech/ai-code-pair-programmer/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/derril-tech/ai-code-pair-programmer/discussions)

---

<div align="center">


Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

[Live App](https://ai-code-pair-programmer.vercel.app/) • [Documentation](./ARCH.md) • [Contributing](./CONTRIBUTING.md)

</div>
