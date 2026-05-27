# 🎮 Nexus Gaming — Premium Full-Stack E-commerce Platform

[![Vite](https://img.shields.io/badge/Vite-6495ED?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)

**Nexus Gaming** is a high-end, immersive E-commerce web application specifically designed for gaming hardware, accessories, and gear. It features a stunning, state-of-the-art modern visual aesthetic with glassmorphic cards, smooth animations, fluid particle backdrops, and interactive UI components.

The project is built as a robust **Full-Stack Application** featuring an interactive React + TypeScript frontend and a Node.js + Express backend that automates order processing and email confirmations.

---

## ✨ Features

- **🌌 Ultra-Premium UI/UX:** Responsive grid layouts, custom glassmorphism components, custom scrollbars, and dynamic glowing effects.
- **✨ Particle Backdrop:** Fluid interactive animated canvas particles reacting to the user.
- **🛍️ Complete Product Catalog:** Categorized hardware, live filters (by category, price range, stock status, sorting by price/rating).
- **🔎 Quick View Modal:** Click on any product to instantly open an interactive detailed product details preview modal.
- **🛒 Dynamic Cart System:** Sidebar sliding cart drawer supporting live item additions, quantities adjustment, subtotals calculation, and clear animations.
- **💳 Fully-Functional Checkout:** 
  - Dual-step checkout form (shipping information & payment details validation).
  - Integrates with the backend API to place orders and send HTML email invoices.
  - **Demo Mode Fallback**: If the server is offline or not deployed (static deployment), it gracefully simulates a successful checkout, showing order number and full receipt!
- **📧 Order Receipt E-mails:** Custom rich HTML formatted receipts automatically generated and sent to customers upon order confirmation.
- **🌗 Custom Dark/Light Theme:** Integrated theme switcher with HSL-tailored premium gaming colors.

---

## 🛠️ Technology Stack

### Frontend
- **Framework:** React 19 (Vite)
- **Language:** TypeScript
- **Styling:** Tailwind CSS (Vanilla custom tokens, dynamic hover animations, Tailwind CSS transitions)
- **Icons:** React Icons / Lucide React
- **Animations:** Custom CSS animations, Framer Motion transitions

### Backend
- **Server:** Node.js + Express
- **Email Service:** Nodemailer (configured with App Password secure mail sender)
- **Cross-Origin Requests:** CORS integration

---

## 📁 Repository Structure

```text
├── backend/                   # Node.js + Express Server API
│   ├── .env.example           # Example server environment configuration
│   ├── package.json           # Backend dependency configuration
│   └── server.js              # Server entry point & Email dispatch API
├── src/                       # React frontend source files
│   ├── components/            # Reusable UI component modules
│   │   ├── cart/              # Slide-out Shopping Cart drawer
│   │   ├── layout/            # Common Navbar and Footer layout
│   │   ├── product/           # Catalog grid, Card & QuickView modal
│   │   └── ui/                # Glassmorphic controls, ScrollToTop, Canvas particles
│   ├── context/               # Global state (Cart, Toast alerts, Dark theme)
│   ├── pages/                 # Full pages: Home, Catalog, Checkout, NotFound
│   ├── services/              # API connections & Checkout client
│   ├── App.tsx                # App root, Routing map, Provider wrapping
│   └── main.tsx               # DOM mounting entry
├── public/                    # Static mock data & images assets
├── LOCAL_SETUP_GUIDE.md       # Multi-computer migration and local runs guide
├── deployment_guide.md        # Static deployment instructions
└── vercel.json                # Vercel SPA routing configurations
```

---

## 🚀 Quick Launch (How to Run Locally)

The project requires both the backend and frontend to be run in parallel for the complete full-stack experience (including email receipts). 

### 1. Run the Backend API Server
```bash
# Navigate into the backend directory
cd backend

# Install dependencies
npm install

# Create a .env file inside backend/ and configure your email sender:
# EMAIL_USER=your_email@gmail.com
# EMAIL_APP_PASSWORD=your_gmail_app_password

# Start the server
node server.js
```
*The server will run on `http://localhost:5000`.*

### 2. Run the Frontend Website
```bash
# Make sure you are in the root directory (E-commerce-Gaming-site)
npm install

# Start the dev server
npm run dev
```
*The website will launch locally, usually at `http://localhost:5173`.*

---

## 🌐 Free Production Hosting (Deployment)

This project is optimized to run smoothly on **Vercel** with fully-configured SPA routing rewriting (`vercel.json`):

1. **Sign Up**: Register on [Vercel.com](https://vercel.com/signup) using your **GitHub** account.
2. **Import Repo**: Select `Add New... -> Project` and select the `E-commerce-Gaming-site` repository.
3. **Deploy**: Leave Vite presets as default and click **Deploy**.
4. **Enjoy**: Once deployment finishes, Vercel will give you a public, live URL. Because we configured **Demo Mode**, the checkout flow will work flawlessly on your live link without requiring a server!

---

## 📌 Displaying This on Your Profile

To launch this project directly onto your main **GitHub Profile** so recruiters and visitors see it first:
1. Go to your **GitHub Profile Page** (`https://github.com/Vivek-Gupta18`).
2. Under the **Popular repositories** or **Pinned** section, click **"Customize your pins"**.
3. Select `E-commerce-Gaming-site` and save.
4. Add the Vercel deployed link in the **"About"** section of this repository so people can test it with one click!

*Created with passion for immersive gaming design.* 🎮
