# credit-card-attrition-analysis
A retail banking data analysis project using Excel and Tableau to isolate a $2.5K spending threshold and a 37.6% customer churn spike within low-income segments.
# Credit Card Customer Attrition & Risk Analysis

## 🔗 Try the Interactive Dashboard
👉 **[Open my Tableau Dashboard here](https://public.tableau.com/views/CreditCardChurnAnalytics/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

## 📊 Quick Dashboard Look
![Credit Card Dashboard](https://github.com/Caustin0713/credit-card-attrition-analysis/blob/main/credit%20card%20customer%20attrition.png)

## What this project is about
This project looks into a common problem for retail banks: credit card customer churn. When cardholders close their accounts, the bank loses steady transaction revenue and has to spend more money trying to acquire new customers. I took a raw dataset of over 10,000 banking customer profiles to find out what spending behaviors show a customer is about to leave, and which specific customer groups are doing it the most.

## What I used to build it
* **Excel:** To open the raw dataset, audit the initial rows, and check the columns.
* **Tableau:** To do the actual data analysis, track spending distributions, and build the interactive dashboard.

## The real story inside the data
* **The $2.5K Spending Trigger:** The most interesting pattern I found was that customer churn spikes right around the **$2.5K annual transaction amount**. This usually means customers are trying out the card, hitting this spending level, and deciding that the rewards or perks aren't worth keeping the account open.
* **The Under-$40K Income Spike:** When I used Tableau's filters to look closer at customer demographics, the data showed that low-income segments are the most sensitive to leaving. The **"Less than $40K" income bracket** led the entire portfolio with a **37.62% churn rate**.
* **Activity vs. Account Closure:** By mapping transaction volume against total spending dollars, I was able to separate normal low-use accounts from active customers who are genuinely pulling their money out of the bank.

## Fixes I recommended to leadership
1. **Set Up Early-Warning Alerts:** Configure the bank's CRM to flag accounts the moment an annual credit card spend starts flattening out near the $2.5K threshold. This gives account managers time to step in before the account is closed.
2. **Targeted Perks for Lower Income Brackets:** Since the under-$40K group makes up 37.62% of the churn, the bank should introduce entry-level loyalty promotions, milestone point bonuses, or simple annual fee waivers specifically aimed at keeping this segment engaged.
