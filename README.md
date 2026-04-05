# Digital Sanctuary - Full Project Developer Documentation

This document provides a clear, section-by-section breakdown of the **Digital Sanctuary** project to help new developers understand the architecture and logic.

## 🎯 Project Overview
Digital Sanctuary is a cross-platform productivity ecosystem designed specifically for students. It combines **Native Android Tracking** with a **Modern React UI** to help users balance their digital life and academic focus.

---

## 📂 Section-by-Section Breakdown

### **1. Home Dashboard (`src/screens/Home.tsx`)**
- **Purpose**: The "Command Center" of the app.
- **Key Features**: 
    - **Daily Balance Card**: Visual comparison of Study Time vs. Screen Time.
    - **History Calendar**: A 7-day scrollable picker that allows users to view data from past dates.
    - **Quick Access**: Direct entry to Profile/Settings and real-time date display.
- **Logic**: Aggregates data from `StudyContext` and the `UsageStats` native plugin.

### **2. App Activity Hub (`src/screens/Activity.tsx`)**
- **Purpose**: Real-time monitor for phone usage.
- **Key Features**:
    - **Top Stats**: Displays total usage, phone unlocks, and notification counts.
    - **Most Used**: Automatically ranks the top 3 most used apps.
    - **Search & All Apps**: A searchable list of every app used today, categorized by type (Study, Distraction, Other).
- **Native Connection**: Calls the `UsageStatsPlugin.java` via Capacitor.

### **3. Analytics Engine (`src/screens/Analytics.tsx`)**
- **Purpose**: Data visualization and productivity reporting.
- **Key Features**:
    - **Productivity Score**: A calculated percentage (0-100) based on the ratio of study time to distraction time.
    - **Study Trends**: Weekly/Monthly bar charts showing average focus time.
    - **Subject Breakdown**: Detailed cards showing how much time is spent on specific subjects (e.g., Math, Science) vs. Online Classes.

### **4. Study Tools (`src/screens/Stopwatch.tsx` & `Subjects.tsx`)**
- **Purpose**: Active tracking of academic work.
- **Stopwatch**: A high-precision timer that records study sessions and saves them to local storage.
- **Subjects**: A management system to create, color-code, and track progress for different academic topics.

### **5. Profile & Settings (`src/screens/Settings.tsx`)**
- **Purpose**: User preferences and account management.
- **Key Features**:
    - **Theme Toggle**: Switch between Dark and Light modes.
    - **Smart Reminder Controls**: On/Off switch and interval settings (30m, 1h, 2h) for the motivational engine.
    - **Data Management**: Option to reset all local data.

### **6. Native Plugin (`android/app/src/main/java/com/flow/net/UsageStatsPlugin.java`)**
- **Purpose**: The "Source of Truth" for app usage.
- **Logic**: Directly interfaces with Android's `UsageStatsManager`. It handles permission detection (Usage Access, Accessibility, Battery) and provides the raw data that the React frontend displays.

### **7. Smart Notification Service (`src/services/notificationService.ts`)**
- **Purpose**: Automated motivational coaching.
- **Logic**: A background service that compares "Today vs. Yesterday" and "Study vs. Distraction". It triggers native local notifications to keep the user focused.

---

## 🛠 Developer Quick Start
1. **Build Web**: `npm run build`
2. **Sync Native**: `npx cap sync android`
3. **Run**: Use Android Studio to deploy to a physical device (Usage Stats require a real device or specialized emulator).
