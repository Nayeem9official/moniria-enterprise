# 🐔 Moniria Enterprise

**Digital Poultry Business Management & Partnership Accounting System**

**মুনিরিয়া এন্টারপ্রাইজ — পোল্ট্রি খাতা ও পার্টনার হিসাব**

A modern, cloud-synced, offline-first PWA for poultry wholesale businesses — designed to digitize daily accounting, customer credit tracking, and 50/50 partnership profit splitting.

---

## 🌟 About the Project

**Moniria Enterprise** is a full-featured Progressive Web App (PWA) built for a real poultry wholesale business. It handles daily purchases and sales, customer dues, transportation expenses, profit/loss reports, and automated partnership accounting — all synced in real-time across multiple devices using Firebase.

The system is built around a **50% / 50% partnership structure** between two partners, with automatic profit calculation and share splitting.

---

## 🚀 Live Website

🌐 **Visit:** [https://nayeem9official.github.io/moniria-enterprise/](https://nayeem9official.github.io/moniria-enterprise/)

📲 **Installable PWA** — works offline, installable on home screen, auto-syncs when online.

---

## ✨ Key Features

### 🔐 1. Secure Multi-User Login
- Firebase Authentication (Email/Password)
- Separate accounts for each partner
- Auto-login persistence
- Data accessible only to authenticated users

### ☁️ 2. Real-Time Cloud Sync
- Firebase Firestore database
- Instant sync across all devices
- Offline-first: works without internet, auto-syncs when back online
- Local caching via localStorage as fallback
- Sync status indicator in header (☁️ সিঙ্কড / ⏳ অফলাইন)

### 📊 3. Smart Dashboard
- Today's total purchases & sales
- Daily expenses overview
- Available chicken stock (KG)
- **Automated Net Profit calculation**
- **Partner-wise 50% profit share display**
- Last backup status

### 🛒 4. Daily Purchase & Sales
- Record chicken purchases and sales
- Chicken types: সোনালি, ব্রয়লার, দেশি, লেয়ার
- Wholesale / Retail mode
- Auto-calculate total, paid amount, and due
- Optional transaction notes

### 📒 5. Customer Due Ledger
- Track outstanding balances per customer/hotel
- Record partial payments
- **One-click WhatsApp receipt** to send due reminders
- Aggregated total due per customer

### 🚛 6. Expense Management
- Truck/transportation costs
- Fuel (তেল), driver (ড্রাইভার), rent (ভাড়া), food (খাবার), other
- Date-wise expense records

### 📈 7. Profit & Loss Reports
- Date-range filtered financial summary
- Today / This Month quick buttons
- 50% / 50% partner profit split
- Net stock calculation

### 📁 8. Backup & Export
- **JSON Backup** (download & restore)
- **CSV Export** (Excel-compatible)
- **Print / PDF** reports
- **WhatsApp backup sharing**
- Auto-reminder if backup is 7+ days old

### ⚙️ 9. Custom Settings
- Customizable business name
- Partner names
- Dark/Light theme
- Font controls

### 🌙 10. Premium UI/UX
- Glassmorphism design
- Dark mode & light mode
- Mobile-first responsive layout
- Animated splash / install prompt
- Bengali language interface

---

## 💼 Partnership Structure

Equal 50% / 50% partnership accounting:

| Partner | Share |
|---------|-------|
| Parvez  | 50%   |
| Mizan   | 50%   |
| **Total** | **100%** |

Partner names can be customized via Settings.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **Authentication** | Firebase Auth (Email/Password) |
| **Database** | Cloud Firestore (Spark Plan - free) |
| **Offline Support** | Service Worker + Cache API + Firestore offline cache |
| **PWA** | Web App Manifest + Service Worker |
| **Hosting** | GitHub Pages |
| **Backup** | JSON / CSV export |
| **Icons** | Custom AI-generated (192px, 512px) |

---

## 📱 How to Use

1. **Open the live website** on Chrome (mobile or desktop)
2. **Login** with your partner account:
   - `parvez@moniria.com` or `mizan@moniria.com`
3. **Install the app**: Chrome menu (⋮) → "Add to Home Screen"
4. **Start recording** daily purchases and sales from the 🛒 ট্যাব
5. **Track dues** in 📒 বাকির খাতা — send WhatsApp reminders
6. **Record expenses** in 🚛 খরচ
7. **View reports** in 📈 লাভ-ক্ষতি
8. **Backup regularly** in 📁 ব্যাকআপ

---

## 🔐 Data Safety

- ✅ **Cloud Sync:** Firestore keeps data safe across devices
- ✅ **Auth-protected:** Only logged-in users can read/write data
- ✅ **Offline-first:** Data stored locally when offline, auto-syncs when online
- ✅ **JSON Backup:** Download as extra safety copy
- ✅ **CSV Export:** For Excel analysis
- ✅ **Backup Reminder:** App warns if no backup for 7+ days

---

## 🎯 Project Goals

- Digitize traditional poultry business accounting
- Reduce manual calculation errors
- Enable real-time collaboration between business partners
- Make financial tracking accessible from any device
- Provide organized, professional business reports
- Deliver a zero-cost, production-ready solution

---

## 🚀 Future Roadmap

- [ ] Monthly chart visualization (Canvas)
- [ ] Bulk customer import (CSV)
- [ ] Export report as formatted PDF
- [ ] Push notifications for due payments
- [ ] Multi-branch support
- [ ] Bengali/English UI toggle

---

## 👨‍💻 Developer

**N4YEEM**

10th Grade Student · Web Developer · Aspiring Computer Science Student (Italy / Germany)

- 💡 Passionate about web development, AI, and building practical digital solutions
- 🌐 GitHub: [@Nayeem9official](https://github.com/Nayeem9official)

---

## 🌐 Project Links

- **Live Website:** https://nayeem9official.github.io/moniria-enterprise/
- **GitHub Repository:** https://github.com/Nayeem9official/moniria-enterprise

---

🐔 **MONIRIA ENTERPRISE**
*Smart Business • Easy Accounting • Better Management*

✨ **DEVELOPED BY N4YEEM**

© 2026 N4YEEM. All Rights Reserved.
