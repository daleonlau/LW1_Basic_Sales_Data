# Power BI Laboratory Activity 
## Submitted By: 
Laurence C. Daleon 
## Laboratory Title: Laboratory Work 1 - Introduction to Business Intelligence & Power BI
Laboratory Work [1] – [Getting Started with Power BI – Loading and Exploring Data] 
## PDF Documentation 
[Click here to view the PDF](./DALEON_LAURENCE_LW1.pdf)

# <h1 align="center">Laboratory Work 1 - Introduction to Business Intelligence & Power BI</h1>
<h1 align="center">📊BASIC SALES DATA📊</h1>

-----

## PART 1: Launching Power BI & Loading Data

<h3 align="center">✅Step 1: Open Power BI Desktop</h3>
<p align="center">
  <img src="Screenshots/RunBI.png" width="400">
</p>
<p align="center">Launch Microsoft Power BI Desktop application</p>


<h3 align="center">✅Step 2: Load the Dataset</h3>
<p align="center">
  <img src="Screenshots/Load_Data.png" width="400">
</p>
<p align="center">Import the provided Text/CSV file</p>


<h3 align="center">✅Step 3: Verify Data in Data View</h3>
<p align="center">
  <img src="Screenshots/Data_Table.png" width="400">
</p>
<p align="center">Confirm correct data types and column visibility</p>

---
## PART 2: Exploring the Interface
<h3 align="center">✅Return to Report View</h3>
<p align="center">
  <img src="Screenshots/Viewport.png" width="400">
</p>

---

## PART 3: Creating Auto-Generated Visuals
<h3 align="center">✅Step 1: Quick Visualization</h3>
<p align="center">
  <img src="Screenshots/Part1.png" width="400">
</p>
<p align="center">Power BI auto-generates initial visualization</p>
   
### Question:
*1. What type of chart was created?*
   
   Answer: *A clustered column chart appears when numeric fields like Sales are added*
  
*2. What does it show?*
  
   Answer: *Total (Sum) Sales across the entire dataset*


<h3 align="center">✅Step 2: Create Sales by Region Chart</h3>
<p align="center">
  <img src="Screenshots/Part2.png" width="400">
</p>
<p align="center">Regional sales comparison using clustered columns</p>

### Question:
*Which region has highest sales?*

   Answer: *_WEST_ Region leads in sales*

<h3 align="center">✅Step 3: Sales by Category</h3>
<p align="center">
  <img src="Screenshots/Part3.png" width="400">
</p>
<p align="center">Category sales distribution via pie chart</p>

### Question:
*1. Which category dominates?*

   Answer: *_Electronics_ dominates with ~90K (40.82% of total)*

*2. Is the distribution balanced?*

   Answer: *_Not fully balanced_ - Electronics and Furniture are comparable while Office Supplies lags*

<h3 align="center">✅Step 4: Sales Over Time</h3>
<p align="center">
  <img src="Screenshots/Part4.png" width="400">
</p>
<p align="center">Temporal sales trend visualization</p>

### Question:
*1. Is there growth?*

   Answer: *No visible growth pattern*

*2. Any noticeable trend?*

   Answer: *Strong downward trend - sales drop from ~0.2M (2024) to ~0.03M (2025)*

   ### 📌 Interpretation:
   *_Significant sales decline between 2024-2025_*

----

## PART 4: Basic Data Insight Interpretation

## ❓Questions:
1. Which region contributes most revenue?
   
      Answer: *_West region_ generates highest revenue*

2. Which product category performs best?

      Answer: *_Electronics_ leads in performance*

3. Are sales consistent across dates?

      Answer: *_No_ , inconsistent sales patterns*

4. What business recommendation can you suggest?

      Answer: *Focus on West Region/Electronics, investigate 2025 sales drop, develop regional promotion strategies*


## ❔LABORATORY QUESTIONS:
### Part A – Technical Questions
1. What are the five columns in the dataset?
   
      Answer: *DATE, PRODUCT, CATEGORY, REGION and SALES.*
   
2. What data type is assigned to the “Sales” column?
      
      Answer: *DECIMAL NUMBER*
   
3. Which Power BI view allows you to see raw data?
   
      Answer: *DATA VIEW*
   
4. What chart type is best for showing trends over time?

      Answer: *LINE CHART*
   
5. What aggregation is automatically applied to Sales?

      Answer: *SUM OF SALES*

### Part B – Analytical Questions

6. Which region has the highest total sales?

      Answer: *WEST REGION*

7. Which category has the lowest performance?

      Answer: *OFFICE SUPPLY*

8. Are sales increasing, decreasing, or stable?

      Answer: *DECREASING*
   
9. If you were a manager, which region would you prioritize?

      Answer: *WEST REGION*
   
10. Provide one actionable recommendation based on the data.
    
      Answer: *Target Electronics category in West region*

----
# ENHANCEMENT SECTION

<h3 align="center">✅Task 1: Add Card Visualization</h3>
<p align="center">
  <img src="Screenshots/Part5.png" width="400">
</p>
<p align="center">Total sales metric display</p>

### Question:
*What is the total sales amount?*

   Answer: *_220K_*

<h3 align="center">✅Task 2: Add Slicer</h3>
<p align="center">
  <img src="Screenshots/Part6A.png" width="400">
</p>
<p align="center">Region-based filtering demonstration</p>

### Question:
1. What happens to other visuals when you click a region?

      Answer: *Visuals dynamically update to reflect selected region*
   
2. Why is filtering important in BI?
   
      Answer: *Enables focused analysis and segment comparison*

<h3 align="center">✅Task 3: Sort Sales</h3>
<p align="center">
  <img src="Screenshots/Filter.png" width="400">
</p>
<p align="center">Descending sales sort implementation</p>

### Question:
1. Does sorting improve readability?
   
     Answer: *_YES_*

2. Why?

      Answer: *Simplifies performance comparison*

<h3 align="center">✅Task 4: Identify Outliers</h3>

<p align="center">
  <img src="Screenshots/Whole.png" width="400">
</p>
<p align="center">Regional performance comparison</p>

1. Which region is significantly higher or lower?

      Answer: *WEST highest, NORTH lowest*

2. What might explain that difference?

      Answer: *Potential demand/marketing disparities between regions*

----

<h2 align="center">INSIGHT SUMMARY</h3>

----
This lab demonstrated Power BI's capability to transform raw sales data into actionable business intelligence. Analysis of regional performance revealed the West as the strongest market, while Electronics dominated product categories. A significant sales decline between 2024-2025 was identified, highlighting potential challenges. Key recommendations include focusing resources on high-performing regions/categories while investigating performance gaps. Interactive filtering features proved valuable for dynamic data exploration.
