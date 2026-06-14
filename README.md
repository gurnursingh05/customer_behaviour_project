#  E-Commerce Customer Behavior Analysis & Power BI Dashboard

## 📌 Project Overview

This project analyzes customer purchasing behavior, product performance, subscription trends, discount effectiveness, and customer loyalty patterns using PostgreSQL and Power BI.

The goal was to transform raw e-commerce transaction data into actionable business insights by performing SQL-based exploratory analysis and building an interactive Power BI dashboard for stakeholders.

---

## 🎯 Business Objectives

- Analyze revenue contribution across customer demographics.
- Identify top-rated and most purchased products.
- Evaluate the impact of shipping methods on spending behavior.
- Compare subscriber and non-subscriber purchasing patterns.
- Measure the effectiveness of discounts.
- Segment customers based on loyalty.
- Understand category-level product demand.
- Explore relationships between customer loyalty and subscriptions.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|--------|----------|
| PostgreSQL | Data Analysis & Querying |
| SQL | Business Insight Generation |
| Power BI | Dashboard Development |
| DAX | KPI Calculations |
| Excel/CSV | Data Storage |

---

## 📊 Dataset Information

The dataset contains customer transaction records including:

- Customer ID
- Gender
- Product Purchased
- Category
- Purchase Amount
- Review Rating
- Shipping Type
- Subscription Status
- Discount Applied
- Previous Purchases

---

# 📈 Power BI Dashboard

### Dashboard Overview


![Dashboard Overview](images/dashboard_overview.png)


---

# 🔍 SQL Analysis & Business Insights

## 1️⃣ Revenue Distribution by Gender

| Gender | Revenue |
|----------|----------:|
| Male | ₹157,890 |
| Female | ₹75,191 |

### Key Insight
- Male customers generated approximately 68% of total revenue.
- Revenue from male customers was more than 2× higher than female customers.


![Revenue by Gender](images/revenue_gender.png)


---

## 2️⃣ Top Rated Products

| Product | Average Rating |
|----------|----------:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

### Key Insight
Gloves received the highest average rating while footwear products consistently ranked among the most highly rated products.

---

## 3️⃣ Shipping Type Analysis

| Shipping Type | Average Purchase Amount |
|--------------|-------------------------:|
| Express | ₹60.48 |
| Standard | ₹58.46 |

### Key Insight
Customers selecting Express Shipping spend slightly more per order.


---

## 4️⃣ Subscriber vs Non-Subscriber Analysis

| Status | Customers | Avg Spend | Revenue |
|----------|----------:|----------:|----------:|
| Subscriber | 1,053 | ₹59.49 | ₹62,645 |
| Non-Subscriber | 2,847 | ₹59.87 | ₹170,436 |

### Key Insight
Non-subscribers generated significantly higher revenue due to their larger customer base.


![Subscription Analysis](images/subscription_revenue.png)


---

## 5️⃣ Products Most Influenced by Discounts

| Product | Discount Rate |
|----------|----------:|
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

### Key Insight
Nearly half of purchases for these products occurred during discount periods.



---

## 6️⃣ Customer Segmentation Analysis

| Segment | Customers |
|----------|----------:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

### Key Insight
Over 79% of customers belong to the Loyal segment.


![Customer Segmentation](images/customer_segmentation.png)


---

## 7️⃣ Top Products by Category

### Category Leaders

| Category | Product | Orders |
|----------|----------|----------:|
| Accessories | Jewelry | 171 |
| Clothing | Blouse | 171 |
| Footwear | Sandals | 160 |
| Outerwear | Jacket | 163 |

### Key Insight
Jewelry, Blouse, Sandals, and Jacket emerged as category leaders.

---

## 8️⃣ Loyalty vs Subscription Analysis

| Subscription Status | Repeat Buyers |
|----------------------|-------------:|
| No | 2,518 |
| Yes | 958 |

### Key Insight
Most repeat buyers are not subscribed, indicating an opportunity to improve subscription adoption.

---

# 💡 Business Recommendations

1. Increase female customer engagement through targeted campaigns.
2. Promote high-rated products such as Gloves, Sandals, and Boots.
3. Optimize discount strategies for price-sensitive products.
4. Improve subscription adoption among loyal customers.
5. Strengthen retention programs with personalized offers.

---

# 🚀 Skills Demonstrated

- SQL Querying
- Data Cleaning
- Exploratory Data Analysis
- Customer Segmentation
- KPI Development
- Business Intelligence
- Power BI Dashboard Design
- Data Visualization
- Business Recommendation Generation

---

# 📂 Project Structure

```text
Ecommerce-Customer-Behavior-Analysis
│
├── Dataset
├── sql
├── Dashboard
├── images
└── README.md
```

## ⭐ Project Outcome

This project demonstrates end-to-end data analysis skills by converting raw e-commerce transaction data into actionable business insights using SQL and Power BI.
