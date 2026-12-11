# 📱 QR Scanner Pro — Web App & Landing Hub

[![Firebase Hosting](https://img.shields.io/badge/Deploy-Firebase%20Hosting-ffca28?style=for-the-badge&logo=firebase&logoColor=black)](https://qr-scanner-proo.web.app)
[![GitHub Actions CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/jihadjp/QR-Scanner-Pro/actions)

**QR Scanner Pro** is a modern, fast, and responsive landing page and web application hub for the QR Scanner Pro mobile app. It serves shared image previews, app link routing, and Google AdMob verification (`app-ads.txt`).

---

## 🌐 Live URLs

* **Firebase Hosting:** [https://qr-scanner-proo.web.app](https://qr-scanner-proo.web.app)
* **Custom Domain:** [https://qrscanner.pro.jihadjp.com](https://qrscanner.pro.jihadjp.com)
* **AdMob App-Ads:** [https://qr-scanner-proo.web.app/app-ads.txt](https://qr-scanner-proo.web.app/app-ads.txt)

---

## ✨ Features

- ⚡ **Ultra Fast & Lightweight:** Built with pure HTML5, modern CSS3, and glassmorphism styling.
- 📱 **Fully Responsive:** Optimized for mobile, tablet, and desktop viewports.
- 🔍 **Open Graph & Social Sharing:** Rich meta tags for link preview on Twitter, Facebook, and messaging apps.
- 🛡️ **AdMob Verified (`app-ads.txt`):** Includes verified publisher identification for Google AdMob monetization.
- 🚀 **Automated CI/CD Pipeline:** Powered by GitHub Actions for zero-downtime deployment on push.

---

## 📁 Project Structure

```text
QR-Scanner-Pro/
├── .github/
│   └── workflows/
│       └── deploy.yml      # CI/CD GitHub Actions workflow for Firebase Hosting
├── index.html              # Main web app landing & preview interface
├── app-ads.txt             # Google AdMob verification file
├── firebase.json           # Firebase Hosting configuration
├── .firebaserc             # Firebase target project mapping
├── .gitignore              # Git ignored files
└── README.md               # Documentation
```

---

## ⚙️ CI/CD Deployment Workflow

This project includes a **GitHub Actions** workflow (`.github/workflows/deploy.yml`) that automatically deploys changes to **Firebase Hosting** whenever code is pushed to the `main` branch.

### Setting up Firebase Secret for GitHub Actions:

To enable the GitHub Action to deploy automatically:

1. Open **[Firebase Console](https://console.firebase.google.com/project/qr-scanner-proo/settings/serviceaccounts/adminsdk)** -> **Service Accounts**.
2. Click **Generate new private key** (downloads a `.json` file).
3. Go to your GitHub Repository: `https://github.com/jihadjp/QR-Scanner-Pro/settings/secrets/actions`
4. Create a **New repository secret**:
   - **Name:** `FIREBASE_SERVICE_ACCOUNT_QR_SCANNER_PROO`
   - **Value:** Paste the contents of the downloaded JSON file.

---

## 👤 Author

* **Jihad** ([@jihadjp](https://github.com/jihadjp))
