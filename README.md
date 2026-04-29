# FinCloud - Cloud Expense Tracker 🚀

![FinCloud Dashboard](https://img.shields.io/badge/Status-Completed-success) ![License](https://img.shields.io/badge/License-MIT-blue)

FinCloud is a modern, full-stack web application designed to help users easily track their personal finances. With an intuitive, visually engaging dark-mode interface, users can log daily incomes and expenses and instantly view their financial health through dynamic, real-time charts.

## ✨ Features

*   **Interactive Dashboard:** A comprehensive overview of recent transactions and a dynamic donut chart for categorizing expenses.
*   **Deep-Dive Analytics:** Bar charts comparing total income versus total expenses to easily analyze financial habits.
*   **Transaction Management:** Quickly add new income or expense records categorized by type.
*   **Modern UI/UX:** A stunning dark-themed interface with glassmorphism effects, smooth micro-animations, and vibrant color palettes.
*   **Persistent Data:** Backend API utilizing a JSON-based local database architecture for quick setup and immediate functionality without complex database configurations.

## 🛠️ Tech Stack

**Frontend:**
*   HTML5
*   CSS3 (Vanilla CSS with CSS Variables & Flexbox/Grid)
*   JavaScript (Vanilla JS)
*   [Chart.js](https://www.chartjs.org/) for data visualization
*   [Phosphor Icons](https://phosphoricons.com/) for elegant UI iconography

**Backend:**
*   Node.js
*   Express.js
*   CORS & Body-Parser middlewares

## 🚀 How to Run Locally

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/cloud-expense-tracker.git
cd cloud-expense-tracker
```

### 2. Start the Backend Server
Open your terminal and navigate to the `backend` folder:
```bash
cd backend
npm install
npm start
```
*The backend server will start running on `http://localhost:5000`.*

### 3. Start the Frontend Application
Open a new terminal window and navigate to the `frontend` folder:
```bash
cd frontend
npx serve -l 3000
```
*The application will now be live at `http://localhost:3000`.*

## 📂 Project Structure

```text
├── backend/
│   ├── models/            # Data models (if scaled to DB)
│   ├── routes/            # API routing for transactions
│   ├── server.js          # Main Express server entry point
│   ├── data.json          # Local database storage
│   └── package.json       # Backend dependencies
├── frontend/
│   ├── index.html         # Main application layout
│   ├── style.css          # Core design system and styles
│   └── app.js             # Client-side logic and API integration
├── Presentation_Slides.md # Project presentation content
└── Project_Report.md      # Detailed project documentation
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/your-username/cloud-expense-tracker/issues).

## 📝 License
This project is [MIT](https://choosealicense.com/licenses/mit/) licensed.
