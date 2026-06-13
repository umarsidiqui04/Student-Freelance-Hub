# 🎓 Student Freelance Hub

A full-stack freelancing marketplace web application built exclusively for university students — enabling them to offer services, post projects, manage payments, and build professional portfolios within a trusted campus community.

![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-12.5-FFCA28?logo=firebase&logoColor=black)
![MUI](https://img.shields.io/badge/Material_UI-7.3-007FFF?logo=mui&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?logo=tailwindcss&logoColor=white)

---

## ✨ Features

### 🔐 Authentication & User Management
- User registration and login with **Firebase Authentication**
- **Google OAuth** sign-in integration
- Role-based access control (Student / Admin)
- Editable user profiles with avatar, bio, and skills

### 📋 Project & Service Marketplace
- **Post Projects** — Students can post freelance projects with budgets and deadlines
- **Post Services** — Students can offer their skills as services
- **Browse & Search** — Discover projects and services with filtering
- **Request & Approval System** — Send enrollment requests and manage approvals

### 💰 Wallet & Payment System
- In-app **digital wallet** for each user
- Secure **payment release** workflow between clients and freelancers
- **Transaction history** with detailed records
- **Withdrawal requests** management

### ⭐ Ratings & Reviews
- Rate and review students after project completion
- Average rating display on profiles
- Review history for transparency

### 📁 Portfolio Management
- Upload and showcase portfolio items with images
- **Firebase Cloud Storage** integration for file uploads
- Public portfolio pages for each student

### 🛡️ Dispute Resolution
- **Raise disputes** for payment or service issues
- Admin-managed dispute center
- Track dispute status and resolution

### 🔔 Notifications
- Real-time notification system for requests, approvals, and updates

### 👨‍💼 Admin Dashboard
- Manage all users, projects, and services
- Oversee disputes and platform activity
- Admin-only access with email-based authorization

---

## 🛠️ Tech Stack

| Layer              | Technology                          |
|--------------------|-------------------------------------|
| Frontend           | React.js 19.2, JSX                  |
| UI Framework       | Material UI (MUI) 7.3              |
| Styling            | Tailwind CSS 4.x, Emotion CSS-in-JS|
| Database           | Firebase Cloud Firestore (NoSQL)    |
| Authentication     | Firebase Auth + Google OAuth        |
| File Storage       | Firebase Cloud Storage              |
| Hosting            | Firebase Hosting                    |
| Routing            | Custom Hash-based SPA Router        |
| Build Tool         | Create React App (Webpack)          |
| Analytics          | Firebase Analytics                  |

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher
- npm (comes with Node.js)
- A Firebase project with Firestore, Auth, and Storage enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Student-Freelance-Hub.git
   cd Student-Freelance-Hub
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Fill in your Firebase credentials in the `.env` file.

4. **Start the development server**
   ```bash
   npm start
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
Student_Freelance_Hub/
├── public/                  # Static assets
├── src/
│   ├── backend/             # Business logic (wallet, payments, disputes, transactions)
│   ├── components/          # React UI components
│   │   ├── disputes/        # Dispute center & raise dispute
│   │   ├── payments/        # Job details & release payment
│   │   ├── transactions/    # Transaction history
│   │   ├── wallet/          # Wallet, withdraw requests
│   │   └── styles/          # Component-specific CSS
│   ├── styles/              # Global styles
│   ├── firebase.js          # Firebase configuration
│   ├── constants.js         # App constants
│   ├── App.jsx              # Main app with routing
│   └── index.js             # Entry point
├── firestore.rules          # Firestore security rules
├── firebase.json            # Firebase hosting config
├── .env.example             # Environment variables template
└── package.json
```

---

## 🔒 Security

- Firebase API keys are stored in environment variables (`.env`) and excluded from version control
- Firestore security rules enforce authentication and ownership-based access control
- Admin access restricted to authorized email addresses

---

## 👥 Team

Built as a university semester project.

---

## 📄 License

This project is for educational purposes.
