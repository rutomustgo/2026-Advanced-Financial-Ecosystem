# 2026-Advanced-Financial-Ecosystem
Developed a comprehensive, modular financial tracking and strategy ecosystem to manage household budgeting, debt repayment, and net worth analysis.
Project Overview
A professional-grade, modular financial ecosystem built for household budget enforcement, liability management, and net worth analysis. This project was designed to transition from simple expense tracking to a robust, data-driven financial decision-making tool.

Analytical Workflow (Build Process)
Foundation (Data Normalization): Established a centralized ledger (RAW_TRANSACTION) to decouple data entry from calculation logic, ensuring structural integrity across all downstream tabs.

Logic Engineering: Developed iterative SUMIF and array-based CALC modules to automate budget variance (CALC_ENVELOPES) and debt-payoff simulation (CALC_DEBT).

Wealth Integration: Architected a modular balance sheet (CALC_WEALTH) to calculate real-time Net Worth, isolated from operational spending to prevent formula contamination.

Executive Reporting (Dashboarding): Synthesized complex multi-tab data into a high-level summary (DASHBOARD) using interactive visualizations (Waterfall and Combo charts) for real-time household financial monitoring.

Key Features
Dynamic Debt Simulation: An engine that models priority cascading logic for Accelerated Snowball vs. Avalanche payoff timelines.

Shared Tracking & Couples Architecture: Utilizes data validation and SUMIF string criteria arrays to isolate financial outlays by contributor within a shared household model.

Automated Dashboarding: Features a dynamic UI toggle for switching between yearly trends and monthly operational drill-downs.

Visualization Suite: Includes professional Waterfall charts for Net Worth breakdown and dual-axis Combo charts for budget-vs-actual variance analysis.

Quick Start User Directions
Set Strategy: Select your preferred debt elimination technique on CALC_DEBT using the B1 dropdown menu.

Update Liabilities: Modify outstanding balances directly in the RAW_DEBT backend ledger to see milestone dates adjust dynamically.

Log Transactions: Enter daily spending in RAW_TRANSACTION and assign ownership to visualize individual contributions.

Analyze: Use the interactive dashboard charts to cross-reference real-world spending deviations against your structural 2026 targets.
