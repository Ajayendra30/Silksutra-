# SilkSutra — Luxury Assamese Silk Boutique & Couture Handloom

**Full-Stack Luxury E-Commerce & Atelier Management: React 19 Frontend + Express 5 Backend + Supabase PostgreSQL**

[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-black?logo=vercel&logoColor=white)](https://silksutra-eight.vercel.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Silksutra-181717?logo=github&logoColor=white)](https://github.com/Ajayendra30/Silksutra-)
[![React 19](https://img.shields.io/badge/React-19-blue?logo=react&logoColor=white)](https://react.dev)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)

> A modern, editorial, luxury fashion boutique and private atelier console for **SilkSutra**, celebrating six hundred years of Assamese handloom silks (Muga, Eri Ahimsa, Paat Silk, Bridal Couture, Occasion Wear, and Ready-to-Wear) handwoven in Sualkuchi, Assam.

---

## Luxury Design System

- **Color Palette**:
  - **Warm Ivory**: `#F8F5EF` (Primary background, soft unbleached silk)
  - **Deep Charcoal**: `#24211D` (Refined text and architectural framing)
  - **Muga Gold**: `#B69A62` (Accent color inspired by wild *Antheraea assamensis*)
  - **Muted Beige**: `#E8DFD1` (Hairline borders and soft pill backdrops)
  - **White**: `#FFFFFF` (Product card containers and editorial blocks)
- **Typography**:
  - **Headings**: *Cormorant Garamond* & *Playfair Display* (Regal serif with classical poise)
  - **Body & Navigation**: *Montserrat* & sans-serif with spacious letter-tracking
- **Visual Style**:
  - Full-width hero campaigns with subtle gradient overlays
  - Editorial asymmetry and generous whitespace
  - Minimal sticky navigation with expandable mega-menu
  - Clean product cards without excessive drop-shadows
  - Fully responsive across mobile, tablet, laptop, and desktop

---

## Key Features

- **Editorial Storefront**: Multi-page React experience (`Home`, `Shop`, `ProductDetails`, `Collections`, `Bridal`, `Lookbook`, `OurCraft`, `About`, `Contact`, `Cart`).
- **Shopping & Concierge UX**: Slide-over Cart and Wishlist drawers, Context API state management, Bridal Consultation booking modal, and WhatsApp Concierge integration.
- **Subdomain-Aware Admin Portal**: Dedicated `AdminSubdomainApp` routing for catalog CRUD, order status tracking, and bridal consultation management.
- **Backend & Persistence**: Express 5 REST API backed by Supabase PostgreSQL with automatic local JSON-file fallback (`server/data/`).
- **Automated Emails**: Nodemailer integration for customer account confirmation emails.

---

## Tech Stack

- **Frontend**: React 19, Vite, Tailwind CSS v4, React Router DOM, Lucide React
- **Backend**: Node.js, Express 5, CORS, Nodemailer
- **Database**: Supabase (`@supabase/supabase-js`) with local JSON fallback
- **Deployment**: Vercel

---

## Getting Started

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   Copy `.env.example` to `.env` and fill in your Supabase and email credentials as needed:
   ```bash
   cp .env.example .env
   ```

3. **Run the backend API server**
   ```bash
   npm run server
   ```

4. **Run the frontend dev server**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```
