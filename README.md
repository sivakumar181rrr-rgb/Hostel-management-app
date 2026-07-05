# 🍱 Hostel Management App (Elite Edition)

An advanced, responsive, and **Real-Time Hostel Management Web Application** designed to bridge the communication gap between college hostel wardens and students. Built with a serverless architecture using HTML5, CSS3, JavaScript, and Firebase.

## 🚀 Live Demo
🌐 **https://sivakumar-webs.github.io/Hostel-management-app/**

---

## ✨ Key Features

### 📝 For Wardens (Admin Portal):
* **QR Code Attendance Scanner:** Scan dynamically generated student QR codes to mark daily attendance instantly.
* **Database Management:** Easily add new students or clear daily records with a single click.
* **Real-time Broadcasts:** Update the digital notice board or weekly food menu instantly for all users.
* **Financial Oversight:** Manage and track total pending fee collections from a central dashboard.
* **Reports:** Export complete student attendance and financial details into a `.csv` Excel sheet.

### 🏃 For Students:
* **Dynamic Student ID (QR):** Generates a secure QR code that auto-refreshes every 5 seconds to prevent proxy attendance.
* **Out-Pass Requests:** Submit leave/out-pass requests directly to the warden with custom dates and reasons.
* **Grievance Redressal:** Lodge complaints and track their resolution status in real-time.
* **Live Notifications:** View instantaneous board notices and daily food menus without manual page refreshes.

---

## 🛠️ Tech Stack Used

* **Frontend:** HTML5, CSS3 (Custom Glassmorphism UI), Vanilla JavaScript (ES6)
* **Backend & Database:** Firebase Realtime Database (BaaS)
* **Libraries:** 
  * `html5-qrcode` (For high-speed camera scanning)
  * `qrcode.js` (For generating dynamic secure QR codes)
  * Google Fonts (Poppins)

---

## 🔒 Security Measures Implemented
* **Role-Based Access:** PIN-protected dual portal login (`Warden` vs `Student`).
* **Firebase Security Rules:** Secured data tree paths allowing only authorized read/write tokens.
* **Anti-Proxy QR:** Dynamic timestamps embedded into student QR codes that expire within 30 seconds of generation.
