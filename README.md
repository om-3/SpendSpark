<div align="center">

# 💸 SpendSpark

### Smart Expense & Subscription Tracker Desktop App
**Track. Analyze. Save Smarter.**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Electron](https://img.shields.io/badge/Electron-Desktop_App-47848F?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

---

## 📌 About
**SpendSpark** is a modern, high-performance desktop application built to simplify personal finance. Whether you are a student budgeting your monthly allowance or an individual tracking complex subscriptions, SpendSpark provides the visual insights you need to take control of your wallet.

<!--## 🖼️ Preview
*(Add a screenshot or a short GIF here to show off the UI!)*

--- -->

## ✨ Key Features
- **📊 Unified Tracking:** Effortlessly log daily expenses and recurring subscriptions in one dashboard.
- **📈 Insightful Analytics:** Visualize your spending patterns with interactive charts powered by Recharts.
- **🖥️ Native Experience:** Built with Electron for a seamless Windows desktop experience.
- **🚀 High Performance:** Powered by the speed of Next.js 15 and React 19.
- **🌙 Modern Interface:** A sleek, dark-mode focused UI built with Tailwind CSS and shadcn/ui.

---

## 🛠 Tech Stack
| Category | Technology |
|---|---|
| **Core** | Next.js 15, React 19, TypeScript |
| **Desktop** | Electron |
| **Styling** | Tailwind CSS, shadcn/ui |
| **Backend** | Firebase (Cloud Firestore/Auth) |
| **Visualization**| Recharts |

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or later)
- [Git](https://git-scm.com/)

### Installation
```bash
# Clone the repository
git clone [https://github.com/om-3/SpendSpark.git](https://github.com/om-3/SpendSpark.git)

# Navigate to the project folder
cd SpendSpark

# Install dependencies
npm install
```

### Running the App
To start the development environment (Next.js + Electron):
```bash
npm run dev
```

### Building for Production
To generate an installable Windows `.exe` file:
```bash
npm run dist
```
*Your setup file will be generated in the `dist/` folder.*

---

## 📂 Project Structure
```bash
SpendSpark/
├── electron/      # Electron main process & IPC handlers
├── src/
│   ├── app/       # Next.js App Router (Frontend)
│   ├── components/# Reusable UI components
│   ├── hooks/     # Custom React hooks for business logic
│   ├── lib/       # Firebase & utility helpers
│   └── ai/        # AI-driven financial modules
├── public/        # Static assets
└── package.json
```

---

## 🤝 Contributing
Contributions are welcome! If you have a feature request or find a bug, please:
1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes.
4. Push to the branch and open a Pull Request.

---

## ⚠️ Known Limitations
- Currently, the app relies on a live internet connection for Firebase synchronization. 
- Local-first offline support and SQLite integration are currently in active development.

---

## 👨‍💻 Author
**OM YERPUDE**
[GitHub](https://github.com/om-3) | [Instagram](https://www.instagram.com/_om_3.y/)

---

## ⭐ Support
If you find this project useful, please consider starring the repository! It helps others find the tool and encourages further development.

<div align="center">

*Made with ☕, React, Electron, and late-night debugging.*
</div>
```
