# 🚂 Railway Performance & Revenue Analytics Dashboard

## 🌟 Overview
This Power BI dashboard provides a comprehensive analytical view into the financial and operational performance of a railway network. It's designed to empower stakeholders with actionable insights, focusing on key areas such as revenue generation, journey efficiency, on-time performance, and a deeper understanding of delay contributing factors.

The goal is to transform raw operational data into clear, interactive visuals that facilitate data-driven decision-making and continuous improvement.

## 🎯 Business Goals & Insights
This dashboard addresses critical business questions, including:

-   **Revenue Analysis:** How much revenue is generated overall and by different ticket classes? What is the financial impact of cancelled journeys?
-   **Operational Efficiency:** Which are the most popular routes? What are the peak travel times and days, allowing for better resource allocation?
-   **On-Time Performance:** What is the network's overall on-time performance percentage? What are the average delays, and what are the primary reasons behind them?
-   **Root Cause Analysis:** Pinpointing specific issues (e.g., weather, signal failures, staff shortages) that lead to delays, helping management prioritize corrective actions.

## 📊 Dashboard Visualizations & Key Features

The dashboard is structured into distinct, interactive sections:

1.  **Key Performance Indicators (KPIs) 📈:**
    * **Total Revenue:** Overall financial earnings from all journeys.
    * **Total Journeys:** Total number of completed and recorded journeys.
    * **On-Time Performance (OTP):** The percentage of journeys arriving precisely as scheduled.
    * **Avg Delay (Mins):** The average delay duration for journeys that experienced delays.

2.  **Interactive Filters & Slicers 📆:**
    * **Date Range:** Allows filtering data by specific periods.
    * **Day of Week:** Analyze performance on specific days (e.g., weekends vs. weekdays).
    * **Journey Status:** Filter data by journey outcomes (On Time, Delayed, Cancelled). *Note: The main OTP and Avg Delay KPIs are designed to show overall performance and are not affected by this specific filter to provide a consistent network-wide view.*

3.  **Core Analytics Visuals:**
    * **Most Popular Routes:** A bar chart showcasing the top 10 routes by the total number of journeys, highlighting key corridors.
    * **Revenue by Ticket Class:** An elegant stacked bar chart illustrating the percentage contribution of 'Standard' and 'First Class' tickets to total revenue.
    * **Peak Travel Times (Hour of Day):** A column chart identifying the busiest hours for travel, aiding in resource and service planning.
    * **Top Delay Reasons:** A bar chart breaking down the leading causes of delays (e.g., Weather, Signal Failure, Staff Shortage), crucial for targeted improvements.
    * **On-Time Performance Trend:** A line chart visualizing the OTP trend over quarters, enabling the identification of performance shifts.

## 🛠️ Tools & Technologies Used
-   **Power BI Desktop:** For data modeling, DAX measure creation, interactive dashboard design, and visualization.
-   **Microsoft Excel / Power Query:** Used for initial data import, cleaning, and transformation processes to ensure data quality and readiness for analysis.

## 📚 Data Source
The dashboard leverages data from `railway.csv`, a meticulously prepared dataset containing comprehensive details about each railway journey, including:
-   Journey Identifiers & Dates
-   Ticket Class Information
-   Pricing Data
-   Delay Durations (in minutes)
-   Journey Status (On Time, Delayed, Cancelled)
-   Specific Delay Reasons

## 🚀 Setup and How to Use
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME.git)
    ```
    (Replace `Yousef Ahmed Barakat` and `Railway-Analytics-Dashboard` with your actual GitHub username and repository name.)
2.  **Open with Power BI Desktop:** Navigate to the cloned folder and open the `Railway Analytics Dashboard.pbix` file using Power BI Desktop.
3.  **Data Source (if needed):** Ensure the `railway.csv` file is present in the same directory as the `.pbix` file. If not, Power BI might prompt you to re-link the data source; simply point it to the `railway.csv` file in your cloned repository.
4.  **Explore & Interact:** Dive into the dashboard! Use the interactive slicers on the left sidebar to filter data by date, day of the week, and journey status, observing how the visuals respond (except for the fixed OTP and Avg Delay KPIs).

 
**Thank you for exploring this project! Your feedback and suggestions are always welcome.**
