# E-Commerce Order Cancellation Analysis

End-to-end data analytics project investigating order cancellations across product categories, payment methods, and monthly trends using **Python, SQL, and Power BI**.

## Dashboard Preview
![Power BI Dashboard](dashboard/overview.png)

## Key Metrics (Jul 2016 – Aug 2018)
- **Total Orders:** 408,782
- **Known Orders:** 408,632
- **Cancelled Orders:** 148,656
- **Overall Cancel Rate:** 36.38%

## Key Insights
- **Highest Cancellation Categories:** Others (64.67%), Entertainment (47.59%), Mobiles & Tablets (47.58%), Computing (44.25%), and Appliances (41.03%).
- **Lowest Cancellation Categories:** Books (13.53%), School & Education (15.26%), and Health & Sports (18.14%).
- **Payment Method Risk:** Other online payments (67.48%), Easypay (57.81%), and Jazz (53.01%) have much higher cancellation rates than Cash on Delivery (7.86%), Internal (1.92%), and Store Credit (0.90%).
- **Monthly Trend:** Cancellation rates show noticeable spikes between Jul 2016 and Jul 2018, peaking above 50%.

## Project Structure
```text
ecommerce-cancellation-project/
├── charts/              # Generated visualization charts
├── dashboard/           # Power BI (.pbix) file and dashboard preview image
├── model output/        # Model outputs / evaluation artifacts
├── 01_first_look.ipynb  # Data exploration, cleaning, and analysis notebook
└── README.md
```

## Tools Used
- **Python** (Pandas, Matplotlib/Seaborn)
- **SQL**
- **Power BI** (DAX measures, interactive filters & visuals)
