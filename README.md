# Personal Metrics Frontend

A responsive daily activity and productivity tracker built with **React**, **Tailwind CSS**, and **Recharts**, packaged for both web (**Vercel**) and native Android (**Capacitor**). Track time spent across core categories, monitor daily goal progress, visualize trends, and export backups in CSV or JSON format.

**Live Web App:** [personal-metrics-frontend.vercel.app](https://personal-metrics-frontend.vercel.app)

## Features

- **Activity Logging:** Log daily sessions across categories (`Fitness`, `Study`, `Coding`, `Gaming`, `Reading`) with duration tracking.
- **Today's Goals Progress:** Visual progress bars comparing logged minutes against daily targets.
- **Real-Time Analytics Dashboard:** Interactive **Recharts** visualizations showing category distribution and activity trends.
- **Data Backup & Export:** One-click **CSV** and **JSON** export for local backups and external analysis.
- **Dark / Light Theme Toggle:** Clean, distraction-free UI adapted for both desktop browsers and mobile screens.
- **Cross-Platform Android Build:** Wrapped with **Capacitor** (`android/`) to run smoothly as an Android APK alongside the web deployment.

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS
- **Charts & Icons:** Recharts, Lucide React
- **Mobile Packaging:** Capacitor (Android)
- **Backend API:** FastAPI REST service hosted on Render (`personal-metrics-api`)
- **Deployment:** Vercel

## Project Structure

```text
personal-metrics-frontend/
├── android/               # Capacitor native Android project
├── public/                # Static assets
├── src/                   # React components, dashboard charts & API integration
├── capacitor.config.json  # Capacitor app & webDir configuration
├── tailwind.config.js     # Tailwind CSS theme configuration
├── vite.config.js         # Vite bundler configuration
└── package.json           # Project scripts and dependencies
