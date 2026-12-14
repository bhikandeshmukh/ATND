<p align="center"><img src="assets/header.svg" width="100%" alt="Attendance Tracker (ATND) — A location-based attendance system — geofenced check-in/out, automatic working-hours and earnings, leave and night-duty management, and monthly reports." /></p>

<div align="center">

**A location-based attendance system — geofenced check-in/out, automatic working-hours and earnings, leave and night-duty management, and monthly reports.**

<br/>

<img src="https://img.shields.io/badge/Next.js-ea580c?style=for-the-badge&logo=nextdotjs&logoColor=fff7ed" alt="Next.js" />
<img src="https://img.shields.io/badge/TypeScript-ea580c?style=for-the-badge&logo=typescript&logoColor=fff7ed" alt="TypeScript" />
<img src="https://img.shields.io/badge/Firebase-ea580c?style=for-the-badge&logo=firebase&logoColor=fff7ed" alt="Firebase" />
<img src="https://img.shields.io/badge/Android-ea580c?style=for-the-badge&logo=android&logoColor=fff7ed" alt="Android" />
<img src="https://img.shields.io/badge/License-MIT-ea580c?style=for-the-badge&logoColor=fff7ed" alt="MIT" />

</div>

<img src="assets/divider.svg" width="100%" alt="" />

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

<img src="assets/divider.svg" width="100%" alt="" />

## 🚀 Quick start

```bash
npm install
cp .env.local.example .env.local   # add your Firebase (and optional Google Sheets) credentials
npm run dev
```

Required Firebase keys: `NEXT_PUBLIC_FIREBASE_API_KEY`, `..._AUTH_DOMAIN`, `..._PROJECT_ID`, `..._STORAGE_BUCKET`, `..._MESSAGING_SENDER_ID`, `..._APP_ID`. See `SETUP_GUIDE.md` for full setup.

---

<img src="assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase,kotlin&theme=light" alt="Stack" />
</p>

---

<img src="assets/divider.svg" width="100%" alt="" />

## 📄 License

Released under the [MIT License](LICENSE).

<p align="center"><img src="assets/footer.svg" width="100%" alt="" /></p>
