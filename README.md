<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=30&duration=3500&pause=900&color=EF4444&center=true&vCenter=true&width=720&height=80&lines=Fast+React+Pizza+Co.;Order+pizzas+online+in+seconds;React+%2B+Redux+Toolkit+%2B+React+Router" alt="Fast React Pizza" />

### 🍕 A snappy pizza-ordering app built with modern React

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

<a href="https://pizza-five-virid.vercel.app">
  <img src="https://img.shields.io/badge/Live_Demo-pizza--five--virid.vercel.app-EF4444?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
</a>

</div>

---

## 🧭 Overview

**Fast React Pizza Co.** is an online pizza-ordering app. Browse the live menu, build a cart, place an order, and track it — all without signing up. It showcases **Redux Toolkit** for cart state and **React Router** data loaders & actions for fetching and mutating data right from the route layer.

## ✨ Features

- 🍕 **Live menu** — pizzas loaded from a REST API
- 🛒 **Cart management** — add items, change quantities, remove pizzas
- 🧾 **Place orders** — submit an order with delivery details
- 🔎 **Order lookup** — find any order by its ID
- ⚡ **Priority orders** — mark an order as priority after placing it
- 📍 **Geolocation** — auto-fill your address from your location
- 🎨 **Responsive UI** — styled with Tailwind CSS

## 🛠️ Tech Stack

| Area | Technologies |
| --- | --- |
| Core | React, Vite, JavaScript |
| State | Redux Toolkit, React Redux |
| Routing & Data | React Router (loaders & actions) |
| Styling | Tailwind CSS |

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Keshavkumar04/pizza.git
cd pizza

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open the printed local URL (usually [http://localhost:5173](http://localhost:5173)) in your browser.

## 📜 Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |

## 📁 Project Structure

```
pizza/
└── src/
    ├── features/
    │   ├── cart/    # Cart slice & components
    │   ├── menu/    # Menu listing
    │   ├── order/   # Create / view / update / search orders
    │   └── user/    # User name & geolocation
    ├── services/    # API calls (restaurant + geocoding)
    ├── ui/          # Shared UI: layout, header, buttons, loaders
    ├── utils/       # Helper functions
    └── store.js     # Redux store
```

<div align="center">

---

Built with ❤️ by [**Keshav Kumar**](https://github.com/Keshavkumar04)

</div>
