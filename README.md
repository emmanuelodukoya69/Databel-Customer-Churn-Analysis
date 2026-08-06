# Databel Customer Churn Analysis

**A Power BI investigation into why Databel is losing customers, and what can be done to stop it.**

<img width="795" height="452" alt="Overview" src="https://github.com/user-attachments/assets/de24b784-4134-43c4-a4ac-58d60bfb02a0" />

---

## Executive Summary

Databel is currently losing customers at a churn rate of approximately 27% that is 1,796 out of 6,687 customers churned in the analyzed period and closes with practical recommendations Databel can act on to reduce customer loss.

---

## Dataset

| File | Description |
|---|---|
| `Databel_-_Data.csv` | Customer-level data: contract type, demographics, usage, charges, churn status and reason |
| `Analyzing_Customer_Churn_-_Project_1.pbix` | The full Power BI dashboard file |

---

## Tools Used

- **Power BI** — data modeling, DAX, dashboard design
- **Excel** — initial data checks

## Approach

Data was cleaned and shaped in Power Query before being loaded into the model, with a handful of custom DAX measures built to power the dashboard's KPIs.

<img width="906" height="571" alt="Power Query" src="https://github.com/user-attachments/assets/fa176754-3157-4c4e-a8da-d408fd5394a6" />

<img width="318" height="545" alt="Measures Alignment" src="https://github.com/user-attachments/assets/ad0f67e2-434b-41b9-bf89-5b9c76b56e21" />
---

## Key Insights & Recommendations
<img width="795" height="452" alt="Overview" src="https://github.com/user-attachments/assets/b84a57f3-5b39-4556-8d62-20eb3af8e715" />

1. Churn rate for Databel is approximately 27% i.e. 1796 churned customers out of 6687 Number of Customers.

2. Why are customers leaving?
When I looked at the stated reasons behind churn, one category dominates: competitors.
- Roughly 45% of all churn is attributed to competitor activity. Moreover, Attitude-related issues and general dissatisfaction were the next largest drivers, accounting for 287 and 286 lost customers respectively.

Digging further into the "Competitors" category specifically, the top three reasons customers gave were:
1. Competitors made better offers
2. Competitors had better devices
3. Competitor offered more data
3. Attitude of support staff

As regards "Top 3 Churn Reasons", we have:
1. Competitors made better offers
2. Competitors had better devices
3. Attitude of support staff

Other reasons exist within this category, but these three represent the most immediate and actionable targets.

3. The churn rate in California is abnormally high, approximately >60%. This gap only widens among specific customer segments within the state:
- California customers on month-to-month contracts churn at close to 79%.
- California customers who actively make international calls but don't have an international plan churn at 72%, almost certainly driven by unexpected overage charges on international usage.

4. Most of the customers subscribed to Month-to-Month Contract Type.

5. In general, the churn rate has an increasing or a steady trend through the age brackets or bins.

7. Monthly churn rate is higher than Yearly churn rate i.e. monthly churn is 46.29% while yearly rate is 6.62%.

<img width="793" height="454" alt="Age Group" src="https://github.com/user-attachments/assets/9919c8d9-89f4-4a92-adc4-77fe417c978c" />

8. The age bracket 40 has the highest number of customers.

9. The churn rate for customers aged more than 80 is exactly 52%.

10. As the age increases the average churn rate for age brackets also increases.

11. The 40-49 age bracket contains the largest number of customers of any bracket, making it a high-volume segment worth watching even though its churn rate is closer to average.

12. It appears the Monthly Charge is significantly lower for people who are in a group of 2 or more and are in the Group "Yes". In addition, the group size with the lowest churn rate is Group 6.

13. I discovered that Senior contributed 38.46% churn rate among the Demographics.

<img width="794" height="455" alt="Extra Charges" src="https://github.com/user-attachments/assets/e7dd1be9-ca31-4157-9f1d-b53121710b79" />

14. Seeing that those who have monthly contracts churn more than the customers who have yearly-based contracts and when I further broke it down into Gender, I discovered that Female Gender contributed more the Monthly Churn rate of 47.31%

15. It appears that customers who are on an unlimited plan are more likely to churn. To see if it is related to a certain amount of mobile data (GB) being used, I noticed that those who consume less than 5 GB of data has higher churn rate of 34.71% among other unlimited plans.

16. I discovered that the churn rate for customers who pay for an international plan but don't call internationally is sky-high around 72%. My advice to Databel is: contact customers who are on an international plan but have not called internationally and propose they downgrade their plan.

17. The churn rate does decrease over time and now I want to investigate how this decrease behaves through the different types of contracts.

---

## Recommendations

- Since pricing and device competitiveness are the leading causes of loss, Databel should benchmark its current offers and device catalog directly against its top competitors on a recurring basis, and consider refurbishing its existing tools to better ones that are suitable to its customers. In addition, since staff attitude is showing up as a churn reason, a review of customer service training standards is needed.

- California should be treated as a priority market for retention efforts. Two things that can be done: (1) proactively contact California customers who are month-to-month and offer an incentive to move to an annual contract, and (2) identify California customers actively making international calls without an international plan and proactively offer them the plan before they see a large bill and churn.

- Senior customers should be flagged as a distinct at-risk segment for retention outreach, this may warrant simplified billing, dedicated support lines, or senior-specific plan options, since this group may be more sensitive to complexity or perceived poor service.

**Geographic Focus:**

- **Pay special attention to regions with high churn rates, such as California**. Investigate the specific issues in those areas and tailor your services and offers to meet local needs.

**Demographics-Based Marketing:**

- Customize marketing and services based on different age groups. For instance, create age-specific **promotions or services for seniors**, those under 30, and the 30-65 age group.

**Group Contracts:**

- **Promote group contracts to encourage customer retention**. Consider offering special discounts or incentives for customers who sign up for group contracts.

**Contract Type Analysis:**

- Analyze why monthly contracts have a higher churn rate compared to yearly contracts. **Consider offering more attractive monthly plans or incentives for longer-term commitments.**

**Customer Service:**

- **Improve customer service quality, particularly for customers using monthly contracts** and direct debit payment methods, as they tend to have higher churn rates. 

**Competitor Analysis**:

- Continuously **monitor the strategies and offers of competitors** to stay competitive and adapt as necessary
---

## Repository Structure

```
Databel-Customer-Churn-Analysis/
├── README.md
├── Analyzing_Customer_Churn_-_Project_1.pbix   # Power BI dashboard file
└── Databel_-_Data.csv                          # Raw customer dataset
```

---

## How to Explore This Project

1. Download `Analyzing_Customer_Churn_-_Project_1.pbix` and open it in Power BI Desktop (free from Microsoft) to interact with the dashboard directly
2. `Databel_-_Data.csv` is the raw source table used to build the data model

