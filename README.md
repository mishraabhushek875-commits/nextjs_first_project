# ✈️ Travel Guide

A modern travel guide web application built with **Next.js 16**, **React 19**, and **Tailwind CSS 4**.

---

## 🚀 Tech Stack

| Technology | Version |
|------------|---------|
| Next.js | 16.2.0 |
| React | 19.2.4 |
| React DOM | 19.2.4 |
| Tailwind CSS | ^4 |
| ESLint | ^9 |

---

## 📁 Project Structure

```
src/
  app/
    page.jsx              # Home page
    layout.js             # Root layout
    destinations/
      page.jsx            # Destinations list
      [city]/
        page.jsx          # Dynamic city page
        layout.jsx        # City layout
        @info/
          page.jsx        # Parallel route - city info
    contact/
      page.jsx            # Contact page
  components/
    Navbar.jsx            # Navigation bar
```

---

## ✨ Features

- 🏠 **Home Page** - Beautiful landing page with city cards
- 🌍 **Destinations** - Browse cities (Paris, Tokyo, New York)
- 📍 **Dynamic Routes** - Individual page for each city `[city]`
- 🔀 **Parallel Routes** - City info shown alongside main content using `@info` slot
- 📬 **Contact Page** - Contact form with glassmorphism design
- 📱 **Responsive** - Works on all screen sizes

---

## 🛠️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/travel-guide.git
cd travel-guide
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run development server

```bash
npm run dev
```

### 4. Open in browser

```
http://localhost:3000
```

---

## 📜 Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| Dev | `npm run dev` | Start development server |
| Build | `npm run build` | Build for production |
| Start | `npm run start` | Start production server |
| Lint | `npm run lint` | Run ESLint |

---

## 📚 Next.js Concepts Used

- ✅ **App Router** - `src/app` directory structure
- ✅ **Dynamic Routes** - `[city]` folder
- ✅ **Parallel Routes** - `@info` slot
- ✅ **Layouts** - Shared layouts per route segment
- ✅ **Client Components** - `'use client'` directive
- ✅ **`useRouter`** - from `next/navigation`
- ✅ **`useParams`** - for dynamic route params
- ✅ **`usePathname`** - for active nav links

---

## 🎨 UI Highlights

- Dark gradient background (blue → purple → black)
- Glassmorphism cards with `backdrop-blur`
- Smooth hover animations with Tailwind
- Fully responsive Navbar with active link highlight

---

## 👨‍💻 Author
Abhishek Mishra

Made with ❤️ while learning Next.js