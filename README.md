# Expense Studio

![HTML5](https://img.shields.io/badge/HTML5-Single--File%20App-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-3D%20Tactile%20UI-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-Installable%20%26%20Offline--Ready-635BFF?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Storage-059669?style=flat-square)

**Expense Studio** is a fast, lightweight, privacy-first personal expense splitter built as a zero-dependency web app. It calculates equal or custom bill splits with GST/tip, smart rounding, instant **UPI QR payment codes**, downloadable **2x DPI PNG receipts**, and **WhatsApp sharing** — all running directly in your browser with no backend required.

---

## What Is This Project Used For?

Expense Studio helps you split shared expenses quickly and fairly without spreadsheets, sign-ups, or ads. Common use cases include:

- **Dining & outings** — Split restaurant bills, pizza nights, or cafe orders with GST/tip included.
- **Group trips & cabs** — Divide hotel costs, fuel, or ride fares equally or with custom shares per person.
- **Roommates & shared groceries** — Track uneven splits by exact amount or percentage.
- **Instant settlements** — Generate a scannable UPI QR code for the exact amount each person owes and share the breakdown on WhatsApp or as a PNG receipt.

---

## Features

- **Equal & Custom Splits** — Split bills equally or customize per person **by amount** or **by percentage** (1–50 people) with a live allocation tracker and one-click *Auto-Fill Equal*.
- **Tip & Tax (GST)** — Quick preset pills (`0%`, `5%`, `10%`, `18%`) plus a **Custom** percentage input (clamped to `0–100%`) with a live *Grand Total* preview chip.
- **Smart Rounding** — Choose between **Exact**, **Round Up (1)**, or **Nearest 10** with automatic rounding surplus calculation.
- **Multi-Currency Support** — Switch seamlessly between `₹` (INR), `$` (USD), `€` (EUR), and `£` (GBP).
- **Instant UPI Pay & QR Codes** — Validated UPI ID input and payee name to generate scannable QR codes (via [QRious](https://github.com/neocotic/qrious) with automatic fallback), per-person QR pills for custom splits, a desktop scan modal, and direct `upi://` deep links on mobile.
- **Share & Export**
  - One-click **Copy Summary** to clipboard
  - **Share on WhatsApp** with pre-formatted breakdown
  - **Save Receipt PNG** rendered at 2x DPI (includes embedded QR code when configured and overflow-safe text sizing)
- **Local Split History** — Automatically stores up to 25 recent splits in browser `localStorage`; tap any saved split to reload all inputs (including custom percentages and raw values).
- **Tactile Light & Dark Themes** — Switch between **3D White Ceramic** and **Dark Obsidian** themes from the Settings panel.
- **Installable PWA & Offline Support** — Dynamic web app manifest, generated app icons, and a service worker (`sw.js`) for offline caching when served over HTTPS or `localhost`.

---

## Project Structure

```text
expense_studio/
├── index.html   # Complete app (HTML, CSS, JS & dynamic PWA manifest)
├── sw.js        # Service worker for offline caching
└── README.md    # Documentation
```

---

## Getting Started (Run Locally)

Because Expense Studio has no build step or package dependencies, you can run it in seconds.

### Option 1: Open directly in your browser
1. Clone this repository:
   ```bash
   git clone https://github.com/bhishanahamed/expense_studio.git
   cd expense_studio
   ```
2. Double-click `index.html` to open it in Chrome, Edge, Safari, or Firefox.

> **Note:** Opening via `file://` works for all calculations, history, receipts, and QR codes. To test **PWA installation** and **offline service worker caching (`sw.js`)**, serve it over `http://localhost` using Option 2.

### Option 2: Run with a local server (recommended)

**Using Python:**
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

**Using Node.js (`npx`):**
```bash
npx serve .
```

**Using VS Code:**
Install the **Live Server** extension, right-click `index.html`, and select **Open with Live Server**.

---

## Deployment

### GitHub Pages
1. Go to [Repository Settings → Pages](https://github.com/bhishanahamed/expense_studio/settings/pages).
2. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
3. Your live app will be available at:
   `https://bhishanahamed.github.io/expense_studio/`

### Vercel / Netlify
Import `bhishanahamed/expense_studio` in [Vercel](https://vercel.com/) or drop the folder into [Netlify Drop](https://app.netlify.com/drop) with no build command and output directory set to `.`.

---

## Installing as an App (PWA)

Once deployed on HTTPS (GitHub Pages, Vercel, Netlify) or running on `localhost`:
- **Android (Chrome):** Tap the **Install** banner or open **⋮ Menu → Install app / Add to Home screen**.
- **iPhone / iPad (Safari):** Tap **Share → Add to Home Screen → Add**.
- **Desktop (Chrome / Edge):** Click the **Install** icon in the address bar.

---

## Privacy & Data Storage

All split history, UPI details, and theme preferences are stored **exclusively in your browser's `localStorage`**. No personal data is sent to any external server or database. Clearing browser site data will erase saved history.

*Optional cloud backup & cross-device sync is noted as a planned future enhancement in the in-app Settings page.*

---

## License

This project is open source. Feel free to add a `LICENSE` file (e.g., MIT) if you want to specify licensing terms.
