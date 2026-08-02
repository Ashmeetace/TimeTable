# 🎯 Interactive Radial Timetable (PWA)

A vibrant, web-based interactive circular timetable application designed to help organize study routines, meals, playtimes, and daily activities. Built as a single-file Web App with local storage persistence, responsive controls, customizable color-coded tasks, and Web Notification support for mobile and desktop devices.

---

## ✨ Features

* **🎨 Automatic Color Categorization:**
  * **📖 Study & School:** Warm Yellow shades
  * **🍕 Meals (Lunch, Dinner, Breakfast, Snacks):** Bright Pink shades
  * **🎮 Gaming & Sports:** Fresh Green shades
  * **✨ Other Activities:** Deep Purple shades
* **🌟 Dynamic Hover Effects:** Black partition lines transition into vibrant glowing borders matching the task's dynamic category when hovered.
* **🌑 Dark Center Wheel:** Dark charcoal wheel background providing high contrast readability.
* **🔔 Smart Notifications:** Get alerted on your browser or mobile device right when scheduled activities begin.
* **📱 Progressive Web App (PWA):** Can be installed directly to your phone’s home screen as a native application without needing an App Store.
* **💾 Local Storage Persistence:** Added, modified, or deleted tasks automatically persist in your browser’s cache.
* **🏫 School & 🏠 Home Modes:** Easily switch between different routine presets.

---

## 🚀 Quick Setup & Deployment

Since the entire application is contained within a single `index.html` file, deployment takes less than a minute.

### Uploading to GitHub Pages

1. Create a new repository on GitHub (e.g., `radial-timetable`).
2. Upload the `index.html` file to the main branch.
3. Go to **Settings** $\rightarrow$ **Pages**.
4. Under **Build and deployment** $\rightarrow$ **Branch**, select `main` (or `master`) and save.
5. GitHub will generate a live site link for your timetable!

---

## 📱 How to Install on Mobile

Once your site is live via GitHub Pages:

### **iPhone (iOS / Safari)**
1. Open your GitHub Pages link in **Safari**.
2. Tap the **Share** button at the bottom.
3. Scroll down and tap **Add to Home Screen**.
4. Open the app from your home screen and tap **🔔 Enable Alerts** to receive notifications.

### **Android (Chrome)**
1. Open your GitHub Pages link in **Google Chrome**.
2. Tap the three dots menu in the top-right corner.
3. Tap **Add to Home screen** or **Install app**.
4. Allow notification permissions when prompted.

---

## 🛠️ Built With

* **React (v18)** - Frontend UI framework (via UMD CDN)
* **Babel Standalone** - In-browser JSX compilation
* **Tailwind CSS** - Modern utility-first styling
* **HTML5 Canvas / SVG** - Scalable vector calculations for radial geometry
* **Service Worker API** - Background push notification engine

---

## 📄 License

This project is open-source and free to use under the [MIT License](LICENSE).