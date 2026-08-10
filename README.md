# POD Tracker — Rapid Fleet (Standalone)

A lightweight, single-file web app for tracking Proof of Delivery (POD) documents for a trucking/logistics fleet. Built as a **fully client-side, standalone HTML application** — no server, database, or installation required. Just open the file in a browser.

## ✨ Features

- **📊 Dashboard** — At-a-glance stats on pending, verified, and received PODs, with a visual breakdown chart.
- **📥 POD Entry** — Log new PODs by LR number, docket number, collection date, source, and courier.
- **📤 Upload Trips** — Import trip data from an Excel/CSV export (e.g. Digitify), auto-matching LR numbers and marking matching PODs as received.
- **🚚 Trips** — View and filter all trips, cross-referenced with POD status.
- **🟡 Pending PODs** — Track outstanding PODs, with ageing indicators for overdue items and bulk "verify" actions.
- **🟢 Approved PODs** — View all verified/received PODs.
- **📁 Dockets** — Grouped docket-level view of PODs.
- **💾 Backup & Restore** — Export/import all data as JSON, or export PODs as CSV/Excel.

## 🛠️ Tech Stack

- Vanilla HTML, CSS, and JavaScript — zero build step, zero dependencies to install
- [SheetJS (xlsx.js)](https://github.com/SheetJS/sheetjs) via CDN, for reading `.xlsx` trip uploads
- No backend, no database — all data is stored locally in the browser via `localStorage`

## 📦 Data & Storage

All data (PODs, trips, login credentials) is stored **entirely in the browser's `localStorage`**. Nothing is sent to a server. This means:
- Data is private to the device/browser it's used on
- Data does **not** sync across devices
- Data can be lost if browser storage is cleared — use the built-in **Backup** tab regularly to export a `.json` snapshot

## 🔐 Login

The app includes a simple login gate (default `admin` / `admin`, changeable in-app) for basic access control. This is **client-side only** and not a substitute for real authentication — do not rely on it to protect sensitive data.

## 🚀 Usage

1. Download `POD-Tracker-Standalone.html`
2. Open it directly in any modern browser (Chrome, Edge, Firefox)
3. Log in and start tracking PODs

No installation, server, or internet connection required after the initial load (aside from the CDN-hosted Excel library).

## 📌 Roadmap Ideas

- Connect to a real backend (e.g. Spring Boot + MySQL) for persistent, multi-device, multi-user access
- Replace local auth with proper JWT-based authentication
- Add role-based access control
