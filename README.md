# 🏥 Medical Lab Operations & Financial Analytics Dashboard

An end-to-end operational and financial analysis project for a medical laboratory network across **4 branches** (Ismailia, Port Said, and Suez), analyzing **3,000 medical tests** for **1,480 patients** between **June and November 2026**.

Built with **Google Looker Studio** to help lab management monitor turnaround times (SLA), track branch revenue, and optimize staffing and service channels.

🔗 **[View Live Dashboard on Looker Studio](https://datastudio.google.com/reporting/7d7640db-2626-498c-8c63-53d076f96572)**

---

## 📊 Dashboard Preview

### 1. Operations Overview
![Operations Dashboard](Dashboard/Medical_Lab_Dashboard-1.png)

### 2. Financial Performance Overview
![Financial Dashboard](Dashboard/Medical_Lab_Dashboard-2.png)

---

## 🎯 Project Objectives
- Evaluate **SLA compliance** and turnaround delays against customer satisfaction scores.
- Identify **monthly growth trends** and **weekly workload distribution** to optimize staff scheduling.
- Compare **branch-level revenue contribution**, discount impact, and service channels (Walk-in vs. Home Sample Collection).
- Break down revenue by **test categories** and **payment methods**.

---

## 🔍 Key Insights

### ⚙️ Operational Performance
- **SLA Compliance & Delay Root Cause:** Overall SLA compliance stands at **65.33%**, with an average delay of only **0.39 hours (~23 minutes)** and a customer satisfaction score of **4/5**. This indicates that delays are minor bottlenecks during peak hours rather than severe service failures.
- **Monthly Volume Growth:** Test volume jumped significantly starting in **August** (515 tests) and peaked in **October (530 tests)** compared to June and July (~460 tests/month).
- **Weekly Workload Pattern:** Daily test volume remains steady from Saturday to Thursday (**436–493 tests/day**, peaking on **Sunday**) and drops by **~60% on Friday (188 tests)**.

### 💰 Financial Performance
- **Revenue & Discounts:** Generated **850.59K EGP** in Gross Revenue and **757.13K EGP** in Net Revenue after an average discount rate of **13.85%**. September recorded the highest net revenue (**132.45K EGP**).
- **Branch Performance:** **Ismailia – El Sheikh Zayed** leads all branches with **308.1K EGP (~40.7% of total net revenue)**, followed by **Ismailia – El Sultan Hussein (184.9K EGP)**, **Port Said (147.5K EGP)**, and **Suez (116.6K EGP)**.
- **Service Channels:** **Walk-in visits** generate **82.1%** of net revenue, while **Home Sample Collection** accounts for **17.9%** (plus **23.7K EGP** in home visit fees).
- **Top Test Categories:** **Biochemistry** dominates net revenue with **362.6K EGP (~48%)**, followed by **Hematology (148.4K EGP)** and **Vitamins (122K EGP)**.
- **Payment Methods:** **Cash / Out-of-Pocket** leads at **394.7K EGP (>52%)**, followed by **Corporate Insurance (114.2K EGP)** and medical/professional syndicates.

---

## 💡 Recommendations
1. **Reallocate Peak-Hour Staffing:** Increase technician capacity at high-volume branches (especially **Ismailia – El Sheikh Zayed**) on peak days (**Sunday and Saturday**) to raise SLA compliance from **65% to >85%**.
2. **Promote Home Sample Collection:** Expand marketing for home visits to grow its revenue share beyond 18% and reduce walk-in congestion during peak hours.
3. **Corporate & Syndicate Partnerships:** Leverage the strong demand in Biochemistry and Hematology to negotiate volume packages with corporate insurance providers.

---

## 🛠️ Tools & Files
- **Visualization & BI:** Google Looker Studio (Interactive Filters, Cross-Page Navigation Buttons, Custom KPIs)
- **Dataset:** [`Data_NGI_Final_Project.csv`](Documentation/Data_NGI_Final_Project.csv)
