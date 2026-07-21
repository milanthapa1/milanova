# Milanova

> A modern digital agency website built with Next.js, TypeScript, and Tailwind CSS.

Milanova is a production-ready digital agency website designed to showcase web development, eCommerce, and SaaS solutions. It features a modern user interface, responsive design, SEO optimization, authentication, email integration, and an admin dashboard for content management.

## ✨ Features

- Modern, responsive user interface
- Case studies and project portfolio
- Services pages
- Blog management system
- Contact form with email integration
- Google Authentication
- Admin dashboard
- SEO optimized
- Image upload support
- Mobile-first design

## 🛠 Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Authentication:** NextAuth.js
- **Email:** Resend
- **Image Storage:** Cloudinary
- **Deployment:** Vercel

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/your-username/milanova.git
cd milanova
```

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create a `.env` file from `.env.example` and update the required values.

### Generate Prisma Client

```bash
npx prisma generate
```

### Apply database schema

```bash
npx prisma db push
```

### Start the development server

```bash
npm run dev
```

Open **http://localhost:3000** in your browser.

## 📂 Project Structure

```
app/
components/
lib/
prisma/
public/
types/
```

## 📜 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## 🔐 Environment Variables

All required environment variables are documented in **`.env.example`**.

## 🚀 Deployment

The application is optimized for deployment on **Vercel**. Configure the required environment variables before deploying.

## 📄 License

This project is proprietary and confidential. All rights reserved.