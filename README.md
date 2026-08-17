RiskSense — Real-Time Transaction Risk Engine

Smart India Hackathon 2026 — Problem Statement S21

Develop a real-time transaction-risk engine that generates dynamic risk scores using transaction context, historical behavior, device signals, beneficiary history and spending patterns, enabling financial institutions to apply adaptive verification instead of treating every transaction equally.

What this is

An interactive working prototype demonstrating how a transaction gets scored in real time and routed to the right level of verification — instead of every transaction facing the same checks.

Try the live demo — open index.html in any browser, no setup needed.

How it works

Adjust the inputs (amount, spending deviation, transaction frequency, device/location/recipient/time signals) and watch:

A live Dynamic Risk Score (0–100)
The resulting decision: Allow → Verify (OTP) → Step-up Authentication → Block
A factor-by-factor breakdown showing exactly what contributed to the score
A plain-language explanation of why the score came out the way it did
Why it's built this way
Explainable, not a black box — every score comes with a reason
Risk-proportionate friction — genuine low-risk transactions aren't slowed down
Transparent scoring logic — a rule-weighted model, not an overstated ML claim, so it's honest about what a hackathon-stage prototype can show
Tech stack (proposed full build)
Layer	Technology
Frontend	React + Tailwind CSS
Backend	Node.js + Express
ML Service	Python + Scikit-learn (FastAPI)
Database	MongoDB

This repo currently contains the client-side interactive simulation used for the SIH internal selection demo.

Team

Girl.exe
