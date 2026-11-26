# 📊 Personal Metrics Frontend

![React](https://img.shields.io/badge/React-18+-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

A modern, cross-platform **personal activity and productivity tracking dashboard** built with **React**, **Tailwind CSS**, and **Recharts**, wrapped with **Capacitor** for native Android APK deployment. Log daily sessions across core focus areas, track progress against daily time goals, visualize trends in real time, and export portable backups in **CSV** or **JSON** format.

🔗 **Live Web App:** [personal-metrics-frontend.vercel.app](https://personal-metrics-frontend.vercel.app)

---

## ✨ Key Features

- **⚡ Quick Activity Logging:** Record daily sessions across core categories (`Fitness`, `Study`, `Coding`, `Gaming`, `Reading`) with duration in minutes.
- **🎯 Today's Goals Tracker:** Visual progress bars comparing daily logged time against category targets so you can see remaining goals at a glance.
- **📈 Real-Time Recharts Dashboard:** Interactive charts breaking down category distribution and daily activity trends.
- **💾 One-Click CSV & JSON Export:** Download complete activity history as `.csv` (for Excel/Google Sheets/pandas analysis) or `.json` backups.
- **🌓 Dark & Light Mode:** Adaptive, clean UI designed for comfortable viewing across desktop browsers and mobile screens.
- **📱 Web + Native Android Support:** Runs both as a hosted web app on Vercel and as a native Android APK built via Capacitor & Android Studio.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Framework** | React + Vite |
| **Styling** | Tailwind CSS, PostCSS |
| **Charts & Icons** | Recharts, Lucide React |
| **Mobile Wrapper** | Capacitor (Android) |
| **Backend API** | FastAPI REST Service (`personal-metrics-api` on Render) |
| **Web Hosting** | Vercel |

---

## 📂 Project Structure

```text
personal-metrics-frontend/
├── android/               # Native Android project generated via Capacitor
├── public/                # Static icons and public assets
├── src/                   # React components, state management, Recharts views & API calls
├── capacitor.config.json  # Capacitor app ID, app name, and webDir settings
├── eslint.config.js       # ESLint rules
├── index.html             # App entry HTML
├── package.json           # Scripts and dependencies
├── postcss.config.js      # PostCSS pipeline configuration
├── tailwind.config.js     # Tailwind CSS customization
└── vite.config.js         # Vite build configuration
```

---

## 🚀 Getting Started (Local Web Development)

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**

### Installation & Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/cyriljaiswal/personal-metrics-frontend.git
   cd personal-metrics-frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open the local URL shown in your terminal (typically `http://localhost:5173`).

---

## 📱 Building the Android APK

To bundle the latest React build into the Android project and generate an APK:

1. **Build the web assets and sync with Capacitor:**
   ```bash
   npm run build
   npx cap sync android
   ```

2. **Open in Android Studio:**
   ```bash
   npx cap open android
   ```

3. **Generate the APK:**
   - Ensure Gradle sync completes cleanly (JDK 21 / Gradle 8.13).
   - Navigate to **Build → Build Bundle(s) / APK(s) → Build APK(s)** to output `app-debug.apk`.

---

## 🔮 Future Improvements

- [ ] Backend-driven dynamic daily goal targets (`GET` / `PUT /api/goals`)
- [ ] User authentication (JWT login/signup) for multi-user isolation
- [ ] Offline local cache with automatic background sync when reconnected
