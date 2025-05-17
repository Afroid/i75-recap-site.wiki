# 🏈 I75 League

<div align="center">
  
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Framer%20Motion-EF008F?style=for-the-badge&logo=framer&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  
</div>

---

🏈 **I75 League** is a Fantasy Football recap website built with Next.js, TypeScript, and TailwindCSS.  
It organizes weekly league recaps, highlights, and stats into a clean, mobile-responsive design, blending text commentary with GIFs and screenshots.  
The project is fully statically generated for performance and scalability, with future plans for dynamic league management, admin logins, and live stat integration.

---
### _If only your roster looked as good as my recaps._
---

## Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```
git clone https://github.com/your-username/i75league.git
cd i75league
```
### 2. Install Dependencies
```
npm install
```
### 3. Set Up Husky (Git Hooks)
```
npm run prepare
```
### 4. Run the Development Server
```
npm run dev
```
Open http://localhost:3000/ to see the app.
### 5. Lint Your Code
```
npm run lint
```
This will automatically fix basic formatting issues.
### 6. Project Structure
```
├── components/            # Reusable components (Header, Logo, MobileDrawer, DesktopNavbar, etc.)
├── data/                  # Static JSON recap data
├── lib/                   # Helper functions (e.g., getRecaps.ts)
├── pages/                 # Next.js pages
│   ├── recaps/            # Dynamic recap routes [year]/[week].tsx and [year]/index.tsx
├── public/                # Static assets
├── styles/                # Tailwind globals
├── .husky/                # Git hooks
├── .vscode/               # VS Code project settings
├── eslint.config.mjs      # ESLint Flat Config
├── lint-staged.config.js  # lint-staged config for pre-commit checks
└── package.json
```
### 7. Technologies Used
* Next.js 15 — App Router, Static Site Generation (SSG)
* TypeScript — Type safety across the entire project
* Tailwind CSS — Utility-first styling
* Framer Motion — Animations
* ESLint Flat Config — Code quality and consistency
* Husky + lint-staged — Pre-commit Git hooks
* Vercel — Hosting (production build)
* Node.js 20 — Runtime

✅ Future Enhancements:

* Admin login system for private leagues
* Image uploads and GIF management
* League-specific permissions
* Dark mode
* Improved mobile drawer experience
* Dynamic playoff recaps