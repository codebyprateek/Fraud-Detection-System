# Fraud Transaction Detection System

## 📌 Project Overview
This project is a financial security application designed to detect fraudulent transactions in real-time. It simulates a banking environment where transactions are monitored for specific anomaly patterns.

### 🚀 Objective
To classify transactions as `Fraud` (1) or `Legitimate` (0) based on rules defined in the project requirements (e.g., amount thresholds, compromised terminals).

## 🛠 Tech Stack
- **Frontend:** React, TypeScript, Tailwind CSS
- **Analytics:** Recharts (Volume Analysis)
- **Simulation:** Custom Mock Data Generator (Simulating Phishing/Identity Theft scenarios)
- **UI Library:** Shadcn/UI, Lucide Icons

## 📂 Project Structure
```
├── client/
│   ├── src/
│   │   ├── components/layout/  # Fraud-specific layouts
│   │   ├── pages/              # Application Views
│   │   ├── lib/fraudData.ts    # Mock dataset generator
│   │   └── App.tsx             # Routing
├── fraud_detection_report/     # Full Documentation
└── README.md                   # This file
```

## 📊 Features
1.  **Fraud Analytics Dashboard:** Visualizes the daily volume of transactions and highlights the portion that is fraudulent.
2.  **Transaction Scanner:** Interactive tool to verify specific transactions against the fraud rules.
3.  **Security Alerts:** Real-time feed of flagged transactions with reasons (e.g., "High Risk Terminal").

## 🔧 Setup & Installation
1.  Clone the repository.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Run the development server:
    ```bash
    npm run dev
    ```

## 📝 License
MIT License - For educational and research purposes only.
