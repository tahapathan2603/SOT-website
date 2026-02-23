# 🎓 Woxsen Ignite — School of Technology Website

A modern, responsive web application for **Woxsen University's School of Technology**, built with React, TypeScript, and Tailwind CSS. Features an AI-powered chatbot, interactive campus tour integration, and seamless admissions forms backed by Supabase.

![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?logo=vite&logoColor=white)
![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?logo=supabase&logoColor=white)

---

## ✨ Features

### 🏠 Landing Page Sections
| Section | Description |
|---------|-------------|
| **Hero** | Full-screen YouTube video background with animated text, stats counters, and CTA buttons |
| **Stats** | Animated statistics showcasing student count, placement rates, and program offerings |
| **About** | University overview with core value propositions and differentiators |
| **Programs** | Interactive cards for all B.Tech specializations (CSE, AI & ML, Data Science, IoT & Blockchain, ECE) |
| **Virtual Labs** | Showcase of world-class lab facilities (Bloomberg Finance Lab, AI Research Centre, Robotics Studio) |
| **Research** | Research highlights with publication metrics, citations, and H-Index |
| **Achievements** | Rankings, accreditations, and recognitions |
| **Events** | Upcoming university events and activities |

### 🤖 AI Chatbot
- Powered by **Groq API** with **Meta's Llama 3.3 70B** (open-source LLM)
- Context-aware — trained on comprehensive data scraped from [woxsen.edu.in](https://woxsen.edu.in)
- Covers: programs, admissions, fees, scholarships, campus life, placements, and more
- Rich markdown rendering: bold text, bullet points, and clickable links
- Typing animation effect for natural conversational feel
- Suggested quick-action questions for new users
- Automatic retry with exponential backoff for rate limiting

### 📋 Application Forms
- **Apply Now** — Student application form collecting personal details, program preferences, and academic background. Data stored in Supabase.
- **Schedule Campus Visit** — Visit scheduling form with preferred date/time, visitor count, and downloadable visit confirmation.

### 🎨 Design & UX
- Fully responsive (mobile, tablet, desktop)
- Smooth scroll animations with Framer Motion
- Glassmorphic UI elements with backdrop blur effects
- Dark theme with vibrant accent colors
- YouTube video background in hero section
- Floating navigation with scroll-aware styling

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | React 18 + TypeScript |
| **Build Tool** | Vite 5 |
| **Styling** | Tailwind CSS 3 + shadcn/ui components |
| **Animations** | Framer Motion |
| **Icons** | Lucide React |
| **Database** | Supabase (PostgreSQL) |
| **AI Chatbot** | Groq API (Llama 3.3 70B) |
| **Forms** | React Hook Form + Zod validation |
| **Routing** | React Router DOM v6 |
| **State Management** | TanStack React Query |

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ 
- **npm** or **yarn**

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd woxsen-ignite

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:8080`

### Environment Variables

Create a `.env` file in the `woxsen-ignite/` directory:

```env
# Supabase Configuration
VITE_SUPABASE_PROJECT_ID=your_supabase_project_id
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
VITE_SUPABASE_URL=https://your-project.supabase.co

# Groq API (for AI Chatbot)
VITE_GROQ_API_KEY=your_groq_api_key
```

#### Getting API Keys

| Service | How to Get |
|---------|------------|
| **Groq API** | Sign up free at [console.groq.com/keys](https://console.groq.com/keys) |
| **Supabase** | Create a project at [supabase.com](https://supabase.com) |

---

## 📁 Project Structure

```
woxsen-ignite/
├── public/                     # Static assets
├── src/
│   ├── components/
│   │   ├── chat/
│   │   │   └── AIChatbot.tsx           # AI chatbot with Groq/Llama integration
│   │   ├── forms/
│   │   │   ├── ApplyNowDialog.tsx      # Student application form
│   │   │   └── ScheduleVisitDialog.tsx # Campus visit scheduler
│   │   ├── layout/
│   │   │   ├── Navbar.tsx              # Responsive navigation bar
│   │   │   └── Footer.tsx              # Site footer
│   │   ├── sections/
│   │   │   ├── HeroSection.tsx         # Hero with video background
│   │   │   ├── StatsSection.tsx        # Animated statistics
│   │   │   ├── AboutSection.tsx        # University overview
│   │   │   ├── ProgramsSection.tsx     # Academic programs
│   │   │   ├── VirtualLabsSection.tsx  # Lab facilities
│   │   │   ├── ResearchSection.tsx     # Research highlights
│   │   │   ├── AchievementsSection.tsx # Rankings & awards
│   │   │   └── EventsSection.tsx       # Upcoming events
│   │   └── ui/                         # shadcn/ui components
│   ├── hooks/                  # Custom React hooks
│   ├── integrations/           # Supabase client & types
│   ├── lib/                    # Utility functions
│   ├── pages/
│   │   ├── Index.tsx           # Main landing page
│   │   └── NotFound.tsx        # 404 page
│   ├── App.tsx                 # Root component with routing
│   └── main.tsx                # Application entry point
├── .env                        # Environment variables
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── vite.config.ts
```

---

## 📜 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |
| `npm run test` | Run tests with Vitest |

---

## 🤖 AI Chatbot Details

The chatbot is a key feature of this application, designed to assist prospective students with information about Woxsen University.

**How it works:**
1. User opens the chat widget (bottom-right floating button)
2. Messages are sent to **Groq's API** with a comprehensive system prompt containing Woxsen University data
3. The LLM (**Llama 3.3 70B**) generates context-aware responses
4. Responses are rendered with markdown formatting (bold, bullets, clickable links)
5. A typing animation simulates natural conversation

**Knowledge base includes:**
- All academic programs (UG, PG, Ph.D.) with specializations
- Admissions process, eligibility, and accepted entrance exams
- Fee structure, scholarships (up to 50%), and financial aid
- Campus life: housing, 26 student clubs, sports arena, dining
- Placement statistics and recruiter information
- Research metrics and lab facilities
- Contact information and social media links

---

## 📄 License

This project is developed for **Woxsen University, School of Technology**.

---

## 👥 Contributors

Built with ❤️ for Woxsen University's School of Technology.
