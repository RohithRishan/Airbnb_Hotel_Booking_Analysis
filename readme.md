## 🏠 Airbnb Hotel Booking Analysis Project Readme

This project provides an in-depth **Exploratory Data Analysis (EDA)** and **Data Wrangling** of a publicly available Airbnb dataset. The goal is to clean the data, transform it into a usable format, and derive meaningful insights regarding pricing, property types, geographical distribution, host performance, and other key booking metrics.

---

### 🚀 Project Overview

The analysis focuses on understanding the dynamics of Airbnb listings, primarily in the New York City area (based on the geographical features in the data). Key areas of exploration include:

* **Geographical Distribution:** Where are the majority of listings located?
* **Pricing Trends:** How does the average price vary across different neighborhoods and construction years?
* **Room/Property Type Preference:** What are the most common room types, and how do they influence pricing and reviews?
* **Host Performance:** Analyzing host activity based on listing count and the relationship between host verification and review rates.
* **Feature Correlation:** Examining the relationship between different numerical features, such as price and service fees, or host listings and availability.

---

### 🗃️ Data Wrangling and Cleaning Steps

The initial raw data underwent a rigorous cleaning process to ensure accuracy and consistency for analysis.

#### **1. Handling Duplicates and Irrelevant Data**
* **Duplicates:** Removed all duplicate rows (`df.drop_duplicates(inplace = True)`).
* **Irrelevant Columns:** Dropped columns deemed unnecessary for the analysis: `'house_rules'` and `'license'`.
* **Missing Values:** Rows containing any `NaN` values were dropped (`df.dropna(inplace = True)`), particularly focusing on the date column, which failed a direct conversion, hence dropping any row where the date conversion failed as a clean up process.

#### **2. Data Type Conversion and Formatting**
* **Price and Service Fee:** The `price` and `service fee` columns were initially stored as strings with '$' and ',' characters. These were cleaned by removing the non-numeric characters and then converting the columns to the **float** data type.
    * Renamed columns to **`price_$`** and **`service_fee_$`**.
* **Identifiers:** Columns `id` and `host id` were converted to the **string/object** data type as they function as identifiers, not numerical values.
* **Date:** The `last review` column was converted to the **datetime** format.
* **Construction Year:** The `Construction year` was converted to the **integer** data type.

#### **3. Data Consistency and Outlier Treatment**
* **Typo Correction:** Corrected a typo in the `neighbourhood group` column by replacing the value **'brookln'** with **'Brooklyn'**.
* **Outlier Removal:** Listings with an `availability 365` value greater than **500** were removed, as an availability exceeding a year suggests potential data entry errors or extreme outliers that could skew the analysis.
* **Minimum Nights:** Noted the presence of a negative value in the `minimum nights` column (from `df.describe()`), which is an anomaly, but not explicitly handled in the provided steps.

---

### 📊 Key Findings and Insights

#### **1. Geographic Distribution**
* The vast majority of listings are concentrated in **Brooklyn** and **Manhattan**, with both boroughs having a nearly equal number of listings (approx. 34,700 each).
* **Queens** follows distantly (approx. 11,200), and **Bronx** and **Staten Island** have the fewest.

#### **2. Pricing Analysis**
* **Neighbourhood Group Average Price:** **Manhattan** has the highest average listing price (approx. **\$628.71**), closely followed by **Brooklyn** (approx. **\$625.32**).
* **Construction Year:** The plot of average price by construction year shows a general **fluctuation without a clear, continuous trend**, suggesting that the age of the building is not the sole, dominant factor in pricing.
* **Price vs. Service Fee:** There is an extremely high positive correlation between `price_$` and `service_fee_$` ($\text{Correlation} \approx 0.99999$). This indicates that the service fee is almost entirely a **direct percentage or fraction of the listing price**. 

#### **3. Room Types and Reviews**
* **Dominant Room Type:** **'Entire home/apt'** and **'Private room'** are the most common room types, accounting for the vast majority of listings.
* **Average Review Rate (ARRN) by Neighbourhood and Room Type:**
    * **Staten Island** has the highest ARRN for a **'Shared room'** (approx. **3.71**).
    * **Hotel rooms** in **Brooklyn** (approx. **3.83**) and **Queens** (approx. **3.75**) show a higher average review rate number compared to other room types in those areas.
    * **Manhattan**'s **'Shared room'** has the lowest ARRN across all groups (approx. **3.25**).

#### **4. Host Analysis**
* **Top Host:** The host named **'David'** has the highest calculated host listings count, significantly leading the top 10 list.
* **Verification and Reviews:** The average review rate number is virtually identical for **'verified'** (approx. **3.28**) and **'unconfirmed'** (approx. **3.27**) hosts, suggesting that the host's identity verification status does not significantly impact their overall review rating.

#### **5. Host Listings vs. Availability**
* The correlation between the `calculated host listings count` and `availability 365` is very **weakly positive** ($\text{Correlation} \approx 0.135$). This implies that hosts with a higher number of listings do not necessarily have a proportionally higher annual availability across all their properties. 

---

### 🛠️ Tools and Libraries

* **Pandas:** For data manipulation and analysis.
* **NumPy:** For numerical operations.
* **Matplotlib:** For static data visualization.
* **Seaborn:** For statistical data visualization.
* **Plotly Express:** (Imported but not used in the provided code snippets) For creating interactive plots.
