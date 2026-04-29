[Car Details.ipynb](https://github.com/user-attachments/files/27217088/Car.Details.ipynb)
# Used-car-Analysis-Project
This project focuses on data cleaning, exploration, and analysis of a car dataset to uncover insights related to pricing, depreciation, mileage, and customer behavior.

Table of Contents
-Overview
-Objectives
-Dataset
-Technologies Used
-Data Cleaning
-Exploratory Data Analysis
-Key Analysis Performed
-Results & Insights
-How to Run the Project
-Project Structure
-Future Improvements
-Author

1. Overview
This project involves a comprehensive data analysis of a used car marketplace dataset. It focuses on cleaning raw specifications, exploring the relationships between various car features, and preparing the data for further statistical analysis or predictive modeling.

2. Objectives
To clean and standardize raw data containing mixed text and numeric values.
To categorize key vehicle attributes such as fuel type, transmission, and ownership status.
To perform exploratory analysis on factors affecting a car's selling price.

3. Dataset
The project uses the "Car details v3.csv" dataset, which consists of 8,128 entries.
Features: Name, Year, Selling Price, KM Driven, Fuel, Seller Type, Transmission, Owner, Mileage, Engine (CC), Max Power (bhp), Torque, and Seats.

4. Technologies Used
Language: Python
Library: pandas (for data manipulation and cleaning).
Environment: Jupyter Notebook.

5. Data Cleaning
The notebook implements several critical cleaning steps to make the data usable for analysis:
Numeric Extraction: A custom function extract_numeric uses regular expressions to strip text units (like "kmpl", "CC", and "bhp") from the mileage, engine, and max_power columns, converting them into floats.
Type Conversion: * selling_price and mileage were converted to floats.
year was cast to a datetime format.
Categorical variables like fuel, seller_type, transmission, owner, and seats were formally converted to the category data type for better memory efficiency and processing.

6. Exploratory Data Analysis (EDA)
The analysis explored the distribution of unique values across categorical columns:
Fuel Types: Diesel, Petrol, LPG, and CNG.
Seller Types: Individual, Dealer, and Trustmark Dealer.
Transmission: Manual and Automatic.
Owner History: Includes First, Second, Third, Fourth & Above Owners, and Test Drive Cars.
Seating Capacity: Ranges from 2.0 to 14.0 seats, with 5.0 being the most common.

7. Key Analysis Performed
Feature Engineering: Preparation of columns for numerical operations (e.g., removing "CC" to allow mathematical comparison of engine sizes).
Categorical Profiling: Identifying the variety of car types available in the market.
Memory Optimization: Converting objects to categories to reduce the dataframe's memory footprint.

8. Results & Insights
Data Quality: Initial findings showed missing values in mileage, engine, max_power, torque, and seats (approximately 221 missing entries per column).
Market Diversity: The dataset covers a wide range of vehicles, from small 2-seaters to large 14-seater transporters.
Standardization: By stripping units, the data is now ready for a correlation analysis to see how engine size or power directly impacts price.

9. Project Structure
Data Loading: Importing the CSV via pandas.
Initial Inspection: Using .head() and .info() to understand the data structure.
Data Preprocessing: Cleaning strings and fixing data types.
Value Auditing: Checking for unique values and data consistency.


10. Author
Gajere Kenneth
