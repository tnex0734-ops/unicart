# 🛒 UniCart

A modern, feature-rich e-commerce web application built with React and Firebase. UniCart offers a premium shopping experience across 5 product categories with an AI-powered shopping assistant.

## ✨ Features

- **Multi-Category Shopping** — Clothing, Electronics, Pharmacy, Cosmetics, Grocery
- **AI Shopping Assistant** — Local rule-based chatbot for product search, cart management, and navigation
- **User Authentication** — Secure sign-up/login with Firebase Auth and password strength validation
- **Smart Cart System** — Add/remove items, quantity control, variant selection, promo codes
- **Multi-Step Checkout** — Shipping → Payment → Review with full form validation
- **Order Management** — Order history and tracking with protected routes
- **Express Delivery** — 10-minute delivery for grocery and pharmacy items
- **Responsive Design** — Fully responsive with mobile-first approach

## 🛠️ Tech Stack

- **Frontend**: React 18 + React Router v6
- **Styling**: Tailwind CSS 3
- **Build Tool**: Vite 8
- **Auth & Backend**: Firebase (Authentication)
- **Icons**: Lucide React
- **AI Engine**: Fully local (no external API calls)

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm
- A Firebase project ([create one here](https://console.firebase.google.com))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/unicart.git
   cd unicart
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` with your Firebase project credentials. See `.env.example` for required variables.

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open** [http://localhost:5173](http://localhost:5173) in your browser.

## 🔒 Security

- All API keys and secrets are stored in `.env` (excluded from version control)
- Firebase error messages are sanitized before displaying to users
- Password strength validation enforces: 8+ characters, uppercase, lowercase, and numbers
- Protected routes require authentication for checkout and order management
- No external API keys exposed in frontend code

## 📁 Project Structure

```
src/
├── components/       # Reusable UI components (Header, Footer, ProductCard, etc.)
├── context/          # React Context providers (Auth, Cart, Chat)
├── data/             # Product catalog (JSON)
├── pages/            # Route pages (Home, Category, Cart, Checkout, etc.)
├── services/         # AI shopping assistant engine
├── firebase.js       # Firebase initialization (uses env vars)
├── App.jsx           # Root component with routing
└── main.jsx          # Entry point
```

## 📄 License

This project is for educational and personal use.
