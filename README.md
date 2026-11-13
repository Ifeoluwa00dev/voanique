
# VOANIQUÉ — Luxury Beauty Pre-Launch Experience

### Next.js 16 • TypeScript • Tailwind CSS v4 • GSAP • Resend

VOANIQUÉ is a luxury lip plumper brand preparing to launch in Nigeria.

This project is a responsive pre-launch website designed to introduce the brand, create an engaging digital experience, and capture early-access registrations.

Built as a single Next.js application, it combines refined visual design, purposeful animations, and a server-integrated waitlist workflow.

---

## ✨ Key Features

### Luxury Brand Experience
- Responsive, brand-focused landing page
- Carefully structured visual hierarchy
- Modern typography and product presentation
- Mobile-friendly layouts

### GSAP Animations
- GSAP and ScrollTrigger integration
- Purposeful scroll-based interactions
- Restrained animation approach that supports the brand identity

### Early-Access Waitlist
- Email registration for interested customers
- Direct integration with the Resend Audiences API
- Duplicate signup handling with a custom user-facing message
- No separate database required

### Unified Application Architecture
- Next.js 16 App Router
- Frontend and server-side functionality within one application
- Environment-based configuration for external services

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Application framework and App Router |
| React | Component-based user interface |
| TypeScript | Type-safe development |
| Tailwind CSS v4 | Responsive styling |
| GSAP | Interface animations |
| ScrollTrigger | Scroll-based animation |
| Resend Audiences API | Waitlist registration |
| Vercel | Deployment platform |
| Cloudflare DNS | Domain configuration |

---

## 👨‍💻 My Contributions

I worked on the frontend design and development of the VOANIQUÉ pre-launch experience.

My work included:

- Translating the brand's visual direction into a responsive website
- Building the interface using Next.js and TypeScript
- Implementing animations with GSAP and ScrollTrigger
- Integrating the early-access registration form with Resend
- Handling duplicate registrations gracefully
- Structuring the application for deployment through Vercel

---

## 🏗 Architecture

The application uses a unified Next.js architecture.

```text
Visitor
   |
   v
Next.js Landing Page
   |
   v
Early Access Form
   |
   v
Next.js Server-Side Handler
   |
   v
Resend Audiences API
   |
   v
Early Access Contact List
```

Resend acts as the source of truth for registrations. There is no separate database or standalone backend service.

---

## 🚀 Getting Started

### Prerequisites

- Node.js compatible with Next.js 16
- npm
- Resend account with API access

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Ifeoluwa00dev/Voanique.git
   cd Voanique
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create your local environment configuration:

   ```bash
   cp .env.example .env.local
   ```

4. Add your Resend credentials:

   ```env
   RESEND_API_KEY=your_resend_api_key
   RESEND_AUDIENCE_ID=your_resend_audience_id
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Visit http://localhost:3000

> Keep API credentials private. Never commit `.env.local` or production secrets.

---

## 🌍 Deployment

The application is configured for deployment on Vercel.

1. Import the GitHub repository into Vercel.
2. Configure the required Resend environment variables.
3. Deploy the Next.js application.
4. Verify the waitlist form and signup behavior.
5. Configure the custom domain through Cloudflare DNS when ready.

---

## 💡 Engineering Decisions

### Why Next.js?

Next.js provides frontend rendering and server-side functionality in one application, eliminating the need for a separately deployed backend.

### Why Resend Audiences?

Resend provides a direct destination for early-access registrations without requiring a separate database.

### Why GSAP?

GSAP provides precise control over animations, supporting a more deliberate and polished brand experience.

### Why Minimal Animation?

The visual direction prioritizes clarity and restraint. Animations are used selectively to support the experience rather than distract from the content.

---

## 👨‍💻 Developer

**Ifeoluwa (Jay) Adelegan**

Frontend Engineer | React • TypeScript • Next.js

- [Portfolio](https://ifeoluwa-dev.netlify.app/)
- [GitHub](https://github.com/Ifeoluwa00dev)
- [LinkedIn](https://www.linkedin.com/in/joshua-ifeoluwapo-adelegan-2a751b281)

---

*Commercial frontend development project for VOANIQUÉ.*
