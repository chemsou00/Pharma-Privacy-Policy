# Privacy Policy — Pharma Time (v3.0)

**Effective Date:** December 28, 2026  
**Developer:** Chems Eddine Abdelouahab (`chemsou00`)  
**Application ID:** `com.chemsou00.dev.pharmatime`  
**Interactive Multilingual Page:** https://chemsou00.github.io/Pharma-Privacy-Policy/

---

## 1. Introduction
**Pharma Time** is a free mobile application designed to help citizens easily find daily and monthly on-call pharmacies, doctors, local charities, and emergency numbers in their municipality. This Privacy Policy explains how data is handled in both the mobile application and the authorized Admin Dashboard.

## 2. Information We Collect (and Do NOT Collect)
### Mobile App Users (Citizens)
- **No Account Required:** No registration, email, phone number, or password is required to use the app.
- **No GPS Tracking:** We do not collect or track your GPS location; you select your municipality manually.
- **Local On-Device Storage (`SharedPreferences`):** Selected municipality, language (`ar`/`fr`), theme (light/dark), and an offline cache of schedules and directories are stored strictly on your device so the app works offline.
- **Optional Support Messages:** If you voluntarily submit a support message or shift error report, your optional name, message text, and selected municipality are stored solely to process your request.
- **Push Notifications (FCM Topics):** The app subscribes anonymously to municipality/province notification topics (e.g., new monthly schedule alerts). You may disable notifications anytime in your device settings.
- **Crash & Performance Diagnostics:** Anonymous crash reports and aggregated usage analytics are collected via Firebase Crashlytics and Firebase Analytics to improve app stability.

### Authorized City Administrators (Admin Dashboard Only)
- Approved administrators sign in with their email, full name, and optional phone number to manage pharmacy schedules and directories, with audit logging for security and accountability.

## 3. Third-Party Services
- [Google Play Services](https://policies.google.com/privacy)
- [Firebase (Analytics, Crashlytics & Cloud Messaging)](https://firebase.google.com/support/privacy)
- [Supabase (Database & Storage)](https://supabase.com/privacy)

## 4. Data Security, Retention & Deletion
- All network traffic is encrypted via HTTPS/TLS, and backend tables are protected by Row Level Security (RLS).
- Local cached data can be cleared anytime from your device settings or by uninstalling the app.
- To request deletion of any submitted support message or administrator account, email **startupdimension@gmail.com** and we will fulfill your request within 7 days.

## 5. Medical Disclaimer
Pharma Time is an informational directory and is not a substitute for professional medical advice, diagnosis, or treatment.

## 6. Children's Privacy
This service does not knowingly collect personal information from children under 13 years of age.

## 7. Contact Us
For any privacy questions or data deletion requests, contact: **startupdimension@gmail.com**
