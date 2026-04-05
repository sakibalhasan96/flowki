# Digital Sanctuary - Development TODO & Roadmap

This document tracks the current status of the project and explicitly lists features that are **NOT yet implemented**.

## ✅ Implemented Features
- **Native App Usage Tracking**: Real-time monitoring via `UsageStatsManager`.
- **Permission Detection System**: Direct deep-links to Android settings.
- **Local Smart Reminders**: Data-driven motivational notifications (Offline/Free).
- **Study Management**: Stopwatch and Subject-based tracking.
- **Analytics Dashboard**: Weekly/Monthly trends and Productivity Scoring.
- **Glassmorphism UI**: High-end modern design with full Light/Dark mode.
- **Navigation**: Integrated bottom bar and full-page Profile/Settings.

---

## 🚧 NOT YET IMPLEMENTED (Future Tasks)

### **1. Cloud Integration & Database**
- [ ] **Firebase Login**: User authentication (Email, Google, etc.) is currently not implemented.
- [ ] **Real-time Database**: Cloud synchronization for study sessions and settings is missing. All data is currently stored **locally only**.
- [ ] **Cloud Backup**: No remote backup system for user history.

### **2. Advanced Notification System**
- [ ] **Real-time Push Notifications**: Server-side or Firebase Cloud Messaging (FCM) for remote alerts.
- [ ] **Actionable Notifications**: Ability to start/stop timers directly from the notification shade.

### **3. Enhanced Tracking & Permissions**
- [ ] **Automated Permission Setup: is not yet built.

### **4. Health & Wellness**
- [ ] **Sleep Tracking System**: Logic to monitor sleep duration and wake-up consistency is not implemented.
- [ ] **Wake-up Reminders**: Smart alarms based on study cycles.

My concept about sleep and wake up tracking

I want to build a system that automatically tracks sleep time and wake-up time based on phone usage. For example, if I stop using my phone at 10 PM and don’t open it again, the app should assume that I have gone to sleep and mark that as my sleep time (after a short delay). If I suddenly use the phone again at 11 PM or 12 AM, the previous sleep time should be reset and updated based on the new activity. Later, if I sleep and then open the phone again after 5–6 hours, the system should consider that as the wake-up time.

I want to know whether this approach is good enough, or if there is a better method, and whether a more advanced or AI-based solution can be implemented on mobile.

---

## 🧪 Current Verification Status
- **Build Status**: ✅ `npm run build` succeeds.
- **Native Execution**: ✅ `UsageStatsPlugin` verified on Android 10+.
- **Notification Logic**: ✅ Local triggers functional.
