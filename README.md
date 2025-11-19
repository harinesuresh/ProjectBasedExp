# SALES DATA ANALYSIS
### NAME: HARINE S
### REG. NO: 212224230081
## AIM:

The aim is to analyze the tips dataset by cleaning, transforming, scaling, and visualizing key features to understand patterns in billing, tipping behavior, customer categories, and dining trends by using sales data analysis.


## ALGORITHM:
### STEP 1. 
import pandas, numpy, matplotlib.pyplot, seaborn, StandardScaler, SelectKBest, and f_regression and set plotting style.
### STEP 2. 
load the csv with `df = pd.read_csv(file_path)` and display shape and head to verify load.
### STEP 3. 
remove duplicate rows and fill missing values using forward fill, then ensure numeric columns are converted to numeric types.
### STEP 4. 
convert the Order Date column to datetime, drop rows with invalid dates, and extract Month and Hour into new columns.
### STEP 5. 
perform basic EDA: show statistical summary, check null value sums, and print data types for all columns.
### STEP 6. 
encode categorical variables such as City and Product using one-hot encoding (`pd.get_dummies`) and append them to the dataframe.
### STEP 7. 
scale numerical features (Quantity Ordered, Price Each, Sales, Hour) using StandardScaler and store scaled columns alongside originals.
### STEP 8. 
run feature selection with SelectKBest using f_regression to identify the top k features that predict Sales.
### STEP 9. 
create visualizations: matplotlib line plots for Sales by Month and Sales by Hour, seaborn scatterplot for Quantity vs Price, barplot for Sales by City, and a heatmap of feature correlations.
### STEP 10. 
interpret results and report actionable insights: list peak sales months, busiest hours, how price relates to quantity, and which cities contribute most to revenue.


## Program and Output:

<img width="1379" height="234" alt="Screenshot 2025-11-19 213452" src="https://github.com/user-attachments/assets/d69ec87d-48b8-4049-a570-9e427ed85230" />

<img width="1379" height="342" alt="Screenshot 2025-11-19 213555" src="https://github.com/user-attachments/assets/e817ce35-34bb-40ea-90e4-678c6a9cd547" />

<img width="1102" height="829" alt="Screenshot 2025-11-19 213641" src="https://github.com/user-attachments/assets/7364b494-c2ae-4872-ad56-a0d3b90d69fa" />

<img width="1107" height="695" alt="Screenshot 2025-11-19 213702" src="https://github.com/user-attachments/assets/359f9af0-bc07-478c-94d7-ee9c55c917a8" />

<img width="635" height="852" alt="Screenshot 2025-11-19 213803" src="https://github.com/user-attachments/assets/31933979-0b68-4017-96e7-54b5367b22e8" />

<img width="834" height="544" alt="Screenshot 2025-11-19 213821" src="https://github.com/user-attachments/assets/aca99fcb-6c59-4019-81f4-e4ec7dc34d75" />

<img width="896" height="616" alt="Screenshot 2025-11-19 213835" src="https://github.com/user-attachments/assets/74518267-05ba-429d-ba84-a499384dd6b7" />

<img width="908" height="604" alt="image" src="https://github.com/user-attachments/assets/517c6f7d-7c5e-4b97-9734-cd1116f072f2" />

<img width="913" height="539" alt="image" src="https://github.com/user-attachments/assets/962edc4e-b465-40ad-8e0a-6236d9240d51" />

<img width="891" height="526" alt="image" src="https://github.com/user-attachments/assets/77aff45e-cdf1-4b97-ad70-af37e041468e" />

<img width="896" height="664" alt="image" src="https://github.com/user-attachments/assets/e7d21373-cacf-44bd-815b-92af812a7e89" />

<img width="894" height="526" alt="image" src="https://github.com/user-attachments/assets/99858d04-504a-40c5-95e9-36b59053fd61" />

<img width="851" height="660" alt="image" src="https://github.com/user-attachments/assets/bbe4c374-0967-450c-ac75-16b963924e75" />

<img width="883" height="508" alt="image" src="https://github.com/user-attachments/assets/14f4dc91-6383-43d6-8c8f-cf9a29b74163" />

<img width="853" height="606" alt="image" src="https://github.com/user-attachments/assets/f48a4048-b746-402e-a122-cce174fed52e" />

<img width="895" height="516" alt="image" src="https://github.com/user-attachments/assets/9bd39faf-e0ba-4c30-9900-94c75d25c011" />

<img width="910" height="438" alt="image" src="https://github.com/user-attachments/assets/f64da22a-4a2e-4afc-8bdd-13266f1647e9" />


## Result:
All required operations—data cleaning, EDA, encoding, scaling, feature selection, and visualization—were successfully performed.
The analysis provides meaningful insights into sales trends, customer buying patterns, and key factors affecting sales performance.
The sales data analysis revealed clear patterns in customer purchasing behavior, including the months and hours with the highest sales, the cities generating the most revenue, and how product price affects quantity ordered. Visualizations and feature insights helped identify the key factors influencing sales, providing useful information for improving marketing, inventory planning, and business decision-making.
