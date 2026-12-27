# 💸 Expense Tracker

### Your Personal Finance Manager

A personal finance application available as both an **Android app and a website**. Track your expenses, manage your monthly budget, and access your financial data across devices with secure accounts and cloud synchronization.

\<p align="center">   \<a href="[https://expense-tracker-app-seven-blond.vercel.app/](https://expense-tracker-app-seven-blond.vercel.app/)">\<strong>🌐 Live Website\</strong>\</a> •   \<a href="[https://github.com/Ajay1518-git/expense-tracker-app/releases/latest](https://github.com/Ajay1518-git/expense-tracker-app/releases/latest)">\<strong>📱 Download Android APK\</strong>\</a> \</p>

---

## 📸 Screenshots

### Light Mode
![Expense Tracker Light Mode](https://raw.githubusercontent.com/Ajay1518-git/expense-tracker-app/main/Expense-LinkedIn-1.png)

### Dark Mode
![Expense Tracker Dark Mode](https://raw.githubusercontent.com/Ajay1518-git/expense-tracker-app/main/Expense-LinkedIn-2.png)
---

## ✨ Features

- **Expense Management:** Add, edit, delete, undo deletion, and search expenses.
- **Spending Analytics:** View total spending, category-wise statistics, monthly summaries, daily averages, and top spending categories.
- **Monthly Budget:** Set a monthly budget and receive alerts when spending reaches important thresholds.
- **Secure Authentication:** Email and password-based user accounts.
- **Cloud Synchronization:** Access your expenses across Android and desktop devices.
- **Offline Support:** Changes made offline are stored locally and synchronized when connectivity returns.
- **Data Recovery:** Recover your expense data after reinstalling the app or changing devices.
- **Light & Dark Mode:** Choose your preferred appearance.
- **Responsive Interface:** Mobile bottom navigation and desktop sidebar with dashboard cards.

---

## 🛠️ Tech Stack

| Technology     | Purpose                                |
| -------------- | -------------------------------------- |
| React 18       | Frontend                               |
| Vite           | Development and build tool             |
| JavaScript     | Application logic                      |
| CSS            | Styling and responsive layouts         |
| Capacitor 6    | Android app integration                |
| Supabase       | Authentication and PostgreSQL database |
| GitHub Actions | Automated Android APK builds           |
| Vercel         | Website deployment                     |
| Lucide React   | Icons                                  |

---

## 🔐 Security & Data Synchronization

- Supabase email/password authentication.
- PostgreSQL database with Row Level Security (RLS).
- Users can access only their own data.
- Cloud synchronization across devices.
- Conflict-aware merging using timestamps and version checks.
- Local per-user caching for offline changes.
- Deleted expenses are retained as markers to synchronize deletions correctly.

---

## 🚀 Live Application

- **Website:** [https://expense-tracker-app-seven-blond.vercel.app/](https://expense-tracker-app-seven-blond.vercel.app/)
- **Android APK:** [Latest GitHub Release](https://github.com/Ajay1518-git/expense-tracker-app/releases/latest)

---

## 💻 Run Locally

### Prerequisites

- Node.js
- npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Ajay1518-git/expense-tracker-app.git
```

**2. Open the project folder**

```bash
cd expense-tracker-app
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure Supabase**

Create a Supabase project and configure its URL and publishable key in `config.js`.

**5. Start the development server**

```bash
npm run dev
```

---

## 📱 Android Build

The project uses Capacitor to package the web application for Android.

The GitHub Actions workflow automates signed APK builds and publishes them through GitHub Releases.

---

## 🔮 Future Improvements

- Password reset functionality.
- CSV expense export.
- Separate budgets for individual months.
- Email verification.

---

## 👨‍💻 Developer

**Ajay Mishra**

B.Tech Computer Science Student | Aspiring Software Developer

GitHub: [@Ajay1518-git](https://github.com/Ajay1518-git)

---

⭐ If you find this project useful, consider giving it a star!

**Built to make personal finance tracking simpler and smarter.**
