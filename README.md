# Brand Website

## Project Overview

This project is a modern brand website built with Next.js and TypeScript.  
It renders a multi-section landing page with reusable UI components, including:

- Navbar
- Hero section
- About section
- Solutions section
- Science section
- Sustainability section
- News section
- Call-to-action section
- Footer

## Tech Stack

- Next.js (App Router)
- React
- TypeScript
- Tailwind CSS
- ESLint

## Setup Instructions

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd brand-website
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Open your browser and visit:
   `http://localhost:3000`

## Folder Structure

```text
brand-website/
+-- app/                 # Next.js App Router pages and layouts
+-- components/          # Reusable React UI components
+-- lib/                 # Utilities and shared helpers
+-- public/              # Static assets (images, icons, etc.)
+-- package.json
+-- tsconfig.json
`-- README.md
```

## Deployment Instructions

1. Create a production build:
   ```bash
   npm run build
   ```
2. Start the production server locally:
   ```bash
   npm run start
   ```
3. Deploy to your preferred hosting provider (recommended: Vercel for Next.js).
4. For Vercel deployment:
   - Push your code to GitHub/GitLab/Bitbucket.
   - Import the repository in Vercel.
   - Use default Next.js build settings and deploy.
