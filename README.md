<div align="center">

# 📋 Attendance Tracker (ATND)

**A location-based attendance system — geofenced check-in/out, automatic working-hours and earnings, leave and night-duty management, and monthly reports.**

<br/>

<img src="https://img.shields.io/badge/Next.js-1e293b?style=for-the-badge&logo=nextdotjs&logoColor=38bdf8" alt="Next.js" />
<img src="https://img.shields.io/badge/TypeScript-1e293b?style=for-the-badge&logo=typescript&logoColor=38bdf8" alt="TypeScript" />
<img src="https://img.shields.io/badge/Firebase-1e293b?style=for-the-badge&logo=firebase&logoColor=38bdf8" alt="Firebase" />
<img src="https://img.shields.io/badge/Android-1e293b?style=for-the-badge&logo=android&logoColor=38bdf8" alt="Android" />
<img src="https://img.shields.io/badge/License-MIT-1e293b?style=for-the-badge&logoColor=22c55e" alt="MIT" />

</div>

---

## ✨ Features

**Core**
- Role-based access (Admin & User) with different permissions
- Geolocation verification (20 m radius) for check-in / check-out
- Real-time attendance tracking, working hours and daily earnings
- Leave management (apply / approve / reject with payment status) and night-duty requests
- Comprehensive monthly reports with export

**Advanced**
- Firebase real-time sync with offline support
- In-app notifications and notification history for admins
- Audit logging for every attendance change
- Bulk CSV import / export for employees, attendance, leaves and night duty
- Google Analytics, PWA install, collapsible sidebar and status colours
- Companion **Kotlin Android app** (`android-app/`) with APK build workflow

---

## 🚀 Quick start

```bash
npm install
cp .env.local.example .env.local   # add your Firebase (and optional Google Sheets) credentials
npm run dev
```

Required Firebase keys: `NEXT_PUBLIC_FIREBASE_API_KEY`, `..._AUTH_DOMAIN`, `..._PROJECT_ID`, `..._STORAGE_BUCKET`, `..._MESSAGING_SENDER_ID`, `..._APP_ID`. See `SETUP_GUIDE.md` for full setup.

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase,kotlin&theme=dark" alt="Stack" />
</p>

---

## 📄 License

Released under the [MIT License](LICENSE).
---

<div align="center">

<sub>Built by <b>Bhikan Deshmukh</b> — AI agents · e-commerce automation · dashboards · apps</sub>

<br/><br/>

<a href="mailto:thebhikandeshmukh@gmail.com"><img src="https://img.shields.io/badge/Email-1e293b?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email" /></a>
<a href="https://www.linkedin.com/in/bhikanbeshmukh/"><img src="https://img.shields.io/badge/LinkedIn-1e293b?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
<a href="https://t.me/bhikan_deshmukh"><img src="https://img.shields.io/badge/Telegram-1e293b?style=for-the-badge&logo=telegram&logoColor=38bdf8" alt="Telegram" /></a>
<a href="https://github.com/bhikandeshmukh"><img src="https://img.shields.io/badge/GitHub-1e293b?style=for-the-badge&logo=github&logoColor=38bdf8" alt="GitHub" /></a>

</div>
