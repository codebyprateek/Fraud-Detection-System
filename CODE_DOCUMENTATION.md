# Code Structure & Technical Documentation

This document outlines the technical implementation of the FraudGuard AI System.

## 1. Application Architecture
The project is a React-based Security Dashboard.

### Directory Map
- `client/src/pages/`
    - `FraudHome.tsx`: Landing page with scenario explanations.
    - `FraudDashboard.tsx`: Analytics using Recharts (Area/Pie charts).
    - `FraudPredictor.tsx`: Interactive scanner interface.
- `client/src/lib/fraudData.ts`: **Critical File**. Contains the logic to generate the simulated dataset.

## 2. Algorithm Implementation

### Data Generator (`fraudData.ts`)
We generate data programmatically to ensure it matches the PDF's statistical requirements.

```typescript
// Scenario 2: Compromised Terminal
if (compromisedTerminals.includes(terminal_id)) {
  tx_fraud = 1;
  fraud_reason = "High Risk Terminal";
}

// Scenario 3: Compromised Customer
if (compromisedCustomers.includes(customer_id)) {
  if (Math.random() < 0.33) { // 1/3 probability
    tx_amount = tx_amount * 5; // Multiplied amount
    tx_fraud = 1;
  }
}

// Scenario 1: Threshold
if (tx_amount > 220) {
  tx_fraud = 1;
}
```

### Data Visualization (`FraudDashboard.tsx`)
- **Area Chart:** Shows the daily trend of transaction volume, with a "Fraud Layer" stacked on top to show the proportion of loss.
- **Recent Alerts:** A feed component that filters `mockTransactions` for `tx_fraud === 1` and displays them.

## 3. Future Implementation Plan
To move to production:
1.  **Data Ingestion:** Replace `fraudData.ts` with an API call to a Python backend that reads the `.pkl` files using `pandas`.
2.  **Model Training:** Use `IsolationForest` or `XGBoost` for anomaly detection instead of hardcoded rules.
3.  **Real-time Stream:** Connect to a Kafka stream for live transaction processing.
