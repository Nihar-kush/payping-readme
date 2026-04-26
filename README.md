# PayPing — Real-Time UPI Donation Alert System

PayPing is a full-stack system that enables instant on-stream alerts for UPI payments with sub-100ms latency.

## 🧩 Architecture

This project is split into multiple repositories:

### 🌐 Web App (Next.js)
Handles dashboard, overlay UI, and real-time alerts.
👉 https://github.com/Nihar-kush/PayPing-frontend

### ⚙️ Backend (Node.js, Express, PostgreSQL)
Processes webhook notifications, authentication, and Socket.IO events.
👉 https://github.com/Nihar-kush/PayPing-backend

### 📱 Mobile App (React Native)
Listens to UPI notifications and sends them to backend.
👉 https://github.com/Nihar-kush/PayPing

---

## 🚀 Features

- Real-time donation alerts via Socket.IO
- OBS browser overlay with TTS + sound alerts
- UPI notification parsing (PhonePe, GPay, Paytm)
- Authentication (Email + Google OAuth)
- Custom alert settings (themes, voice, templates)

---

## 🛠 Tech Stack

- Frontend: Next.js, React, Tailwind CSS, Framer-motion
- Backend: Node.js, Express, PostgreSQL
- Realtime: Socket.IO
- Mobile: React Native

---

## 📌 Live
https://payping-app.vercel.app
