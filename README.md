# HR Attrition Analysis Dashboard

> A Power BI dashboard that analyzes why employees leave, who is leaving, and which risk factors matter most, with one-year retention targets.

---

## 1. Project Overview

This dashboard helps HR and leadership understand employee attrition (people leaving the company) by answering four simple questions:

- **How many** employees have left?
- **Who** has left? (profile of leavers)
- **Why** did they leave? (key risk factors)
- **What** should we do, and what targets should we set for the next year?

### Report Structure

| Page | What it shows |
|---|---|
| **Executive Summary** | Key numbers (Total Employees, Total Attrition, Attrition Rate) and the workforce profile by gender, marital status, education level and age group. Slicers: Job Level, Job Role. |
| **Stayed vs Left** | Comparison of employees who stayed and who left (average distance from home, average monthly income, median number of promotions), plus a decomposition tree showing which profiles contribute most to attrition. |
| **Risk Analysis** | A Key Influencers chart testing which factors drive attrition, and a summary of the top 3 risk factors. |
| **Recommendation and Target** | Recommended actions for each risk factor, and gauges tracking one-year retention targets. |

### Factors Tested as Possible Drivers of Attrition
Remote work, work-life balance, company reputation, job satisfaction, overtime, performance rating, innovation opportunities and leadership opportunities.

---

## 2. Main Findings

Overall attrition rate: **26.49%** `[Total employees: 5217 | Total leavers: 2554]`

### Who has left
1. **Leavers are most often single, hold a Bachelor's degree and are aged 46–55.** These are the groups that contribute the most to the number of leavers when combined.
2. **Commute distance, monthly income and number of promotions do not differ much** between people who stayed and people who left. So these are not the main reasons people leave.

### Why employees left: top 3 risk factors
| Rank | Risk factor | Finding |
|---|---|---|
| 1 | **No remote work option** | Attrition is **54.31%** in this group, about **twice** the company average (26.49%) |
| 2 | **Low work-life balance** | Employees with low or fair work-life balance are **17.14% more likely** to leave |
| 3 | **Low company reputation** | Employees who see the company's reputation as low or fair are **9.85% more likely** to leave |

**Likely causes:**
- *Remote work:* less flexibility, commuting time and cost, harder to balance work and personal life and less autonomy.
- *Work-life balance:* heavy workloads and rigid schedules lead to burnout, stress and disengagement.
- *Reputation:* less pride in the company, concerns about career growth and stability and negative external reviews.

---

## 3. Visualizations
- Executive Summary <img width="1290" height="722" alt="image" src="https://github.com/user-attachments/assets/e4a15713-c43e-4996-acb5-ad80e0ca779d" />
- Stayed vs. Left <img width="1283" height="717" alt="image" src="https://github.com/user-attachments/assets/c83a1fe3-db9a-4491-9148-b7b05ee8c7fb" />
- Risk Analysis <img width="1297" height="722" alt="image" src="https://github.com/user-attachments/assets/2ce21e31-c8aa-460e-854f-1556065b991f" />
- Recommendations <img width="1287" height="710" alt="image" src="https://github.com/user-attachments/assets/0cab8f4c-f572-4150-8b6e-e82ac5d2aa6b" />

---

## 4. Main Recommendations

### 1. Introduce a remote working policy
- Offer **hybrid or flexible work** (1–3 days from home per week, based on preference).
- Invest in **digital tools** (e.g., Teams, Slack, Trello) with strong data security.
- Train managers and staff on **communication and performance monitoring** in virtual settings.

### 2. Support work-life balance
- Set **clear overtime rules** and encourage employees to use their paid leave.
- Allow **flexible start/end times** or compressed workweeks where possible.
- Review team capacity and task allocation regularly to **prevent overload**.
- Offer **wellness programs** (gym support, yoga/fitness sessions, mental health counseling).

### 3. Improve company reputation
- Run **branding campaigns** with authentic content, respond to external feedback, and invest in community and sustainability initiatives.
- Join **industry awards, certifications and conferences**.
- Share **clear information on pay, promotion and career development**.

### One-year targets
| Group | Target |
|---|---|
| Employee without remote work option | `20%` |
| Low / fair work-life balance (score ≤ 2) | `30%` |
| Low / fair company reputation (score ≤ 2) | `30%` |
