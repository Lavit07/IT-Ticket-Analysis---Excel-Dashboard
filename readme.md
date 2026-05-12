# IT Support Operations Analysis: Finding the "Breaking Point"

**Author:** Lavit Agarwal 
**Links:** [LinkedIn](https://www.linkedin.com/in/lavit-agarwal) | [GitHub](https://github.com/Lavit07)

## 📌 Executive Summary
This project analyzes 5 years of IT operational data (~97,000 records) to map workflow bottlenecks and evaluate workforce efficiency. By transitioning the narrative from reactive reporting to diagnostic strategy, the analysis identifies a critical 2,200-ticket volume threshold where user satisfaction inversely correlates with demand, providing actionable recommendations for upper management to scale operations.

## 🎯 Key Objectives
* **Workflow Diagnostics:** Identify bottlenecks in the current IT ticketing workflow across different categories (Hardware, System, Software, Login).
* **Capacity Mapping:** Determine the exact correlation between ticket volume, average handle time (AHT), and user satisfaction.
* **Workforce Evaluation:** Evaluate the productivity of 50 IT agents, pinpointing high-performing individuals vs. those requiring targeted training (e.g., identifying the "mid-career" performance gap).

## 🛠️ Data Stack & Methodology
* **Tools Used:** Microsoft Excel (Advanced Pivot Tables, Data Cleansing, Dashboard Design).
* **Data Cleansing:** Standardized inconsistent datasets, resolving thousands of incorrect spellings across Severity and Priority classifications to ensure accurate aggregation.
* **Design Philosophy:** Built an executive-level diagnostic dashboard utilizing clean, area-specific borders to highlight root causes rather than simple data reporting.

## 📊 Key Insights
1.  **The Operational Breaking Point:** The support system has high resilience but reaches maximum capacity at approximately **2,200 tickets per month**. Beyond this threshold, user satisfaction experiences a sharp decline.
2.  **Resolution Latency:** Hardware-related issues consistently drag down department averages, showing the longest resolution times (averaging ~7 days).
3.  **Workforce Gaps:** A specific performance dip exists within the 36-45 age bracket. Because this group represents 48% of the workforce, minor optimizations here yield the highest overall impact on department KPIs.

## 💡 Strategic Recommendations
To transition the department from a reactive state to a highly scalable unit, the following data-driven strategies were proposed to leadership:
* **Intelligent Routing & Deflection:** Implement intelligent ticket routing and deflect non-urgent, low-complexity tasks to historically stable periods to optimize the current workforce.
* **Targeted Training:** Address the mid-career performance gap through standardized SOPs to help "Slow Speed/High Satisfaction" agents maintain quality while reducing their Average Handle Time (AHT).
* **Proactive Load Balancing:** Ensure complex hardware tickets are evenly distributed rather than concentrated among slower agents to prevent compounding delays and Q3/Q4 burnout.