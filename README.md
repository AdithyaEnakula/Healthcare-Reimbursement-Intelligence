# Payer Reimbursement & Denial Intelligence Dashboard

### **Executive Summary**
This project is a strategic financial analysis tool designed to optimize a **$25M+ (simulated) revenue cycle**. By integrating Python for data engineering and Power BI for visualization, I developed a "Negotiation Engine" that identifies the critical profitability gap between high-volume government payers (Medicare) and high-margin commercial payers (BlueCross/Aetna).

![Dashboard Preview](dashboard_preview.png)

---

### **The Business Problem**
The organization faced a strategic blind spot: Top-line revenue was stable, but profit margins were eroding. Finance leadership lacked a granular view of **Net Collection Rate (NCR)** by payer, making it impossible to answer:
1.  *Are we losing money on our most expensive procedures (Cardiology/Orthopedics)?*
2.  *Which private payer contracts are underperforming due to excessive denials?*
3.  *Is our reliance on Medicare volume masking a profitability risk?*

---

### **Strategic Insights & Findings**
Through the analysis of 15,000 billing records, the dashboard revealed a clear "Risk vs. Reward" conflict:

* **The "Anchor" (Medicare):**
    * **Volume:** Drives **40%** of total patient volume.
    * **Performance:** Highly reliable with a **3% Denial Rate**, but capped at a fixed **80% NCR**. This provides stability but limits growth.
* **The "Battleground" (Private Insurance):**
    * **Reward:** BlueCross and Aetna offer the highest contract rates (95-105% of Medicare).
    * **Risk:** These payers have a **6x higher Denial Rate (18%)** compared to Medicare.
    * **Impact:** Millions in potential revenue are being locked in administrative denials.
* **Action Plan:**
    * A targeted "Denial Prevention Task Force" focused on **Orthopedics** claims for Private Payers could recover an estimated **15% of lost revenue** ($3.2M annualized).

---

### **Dashboard Features & UX Design**
To ensure executive adoption, the dashboard utilizes a **Modern "App-Style" Layout**:
* **Sidebar Navigation:** A dedicated dark-mode rail for context switching (Year/Department filters), keeping the data canvas clean.
* **Card UI Design:** White content cards on a grey background with subtle drop shadows to create visual hierarchy and depth.
* **KPI "BANs" (Big Angled Numbers):** Immediate visibility into Total Revenue, Net Collection Rate (NCR), and Denial Rate.
* **Tooltip Intelligence:** Hover-over functionality that reveals a mini-chart of "Denial Rate by Department," allowing users to diagnose root causes without leaving the main view.

---

### **Technical Stack & Implementation**
* **Data Engineering (Python):** * Scripted a synthetic dataset (`pandas`, `numpy`) using weighted probability distributions to model real-world healthcare scenarios (e.g., increased denial probability for commercial payers).
*
