# COVID-19 Data Analysis Project

## Project Overview

* The **COVID-19 Data Analysis Project** focuses on analyzing worldwide COVID-19 data to understand the **spread, impact, and recovery trends** across different regions.
* This project performs data cleaning, exploration, and sorting to answer analytical questions about confirmed, death, and recovered cases.
* The analysis helps identify regions most affected by the pandemic and provides a clear statistical summary of the dataset.

🔗 <a href="https://github.com/Dharani1202/Covid-Dataset-Analysis-Using---Pandas/blob/main/Covid%20Project_2.ipynb"> View the Project </a>

---

## Objective

* To analyze the **COVID-19 dataset** using Python and Pandas.
* To find region-wise insights such as:

  * Confirmed cases
  * Death cases
  * Recovered cases
* To filter and sort the data for better understanding and visualization.

---

## Tools and Libraries Used

* **Python**
* **Pandas** – for data manipulation and analysis
* **NumPy** – for numerical operations
* **Matplotlib** / **Seaborn** – for optional visualization

---

## Steps and Tasks Performed

### ## Data Preprocessing

* Imported dataset into Python using Pandas.
* Checked dataset information using `.info()`, `.head()`, `.shape()`, and `.describe()`.
* Handled missing values and verified column data types.

---

### ## Exploratory Data Analysis (EDA)

Performed detailed analysis to answer the following key questions:

1. **Show the number of confirmed, death, and recovered cases in each region**

   * Grouped dataset by **region** and summed up all cases.

   ```python
   df.groupby('Region')['Confirmed', 'Deaths', 'Recovered'].sum()
   ```

2. **Remove all the rows where confirmed cases are less than 10**

   * Filtered dataset using conditional filtering.

   ```python
   df = df[df['Confirmed'] >= 10]
   ```

3. **In which region maximum number of confirmed cases were recorded**

   * Found the region with the highest confirmed cases using `.max()`.

4. **In which region minimum number of confirmed cases were recorded**

   * Found the region with the lowest confirmed cases using `.min()`.

5. **Region with maximum number of deaths**

   * Identified the region with the highest death count.

6. **Region with minimum number of deaths**

   * Found the region with the lowest number of deaths.

7. **Cases in India**

   * Filtered dataset where region equals `'India'`.

   ```python
   df[df['Region'] == 'India']
   ```

8. **Sort based on confirmed cases in ascending order**

   ```python
   df.sort_values(by='Confirmed', ascending=True)
   ```

9. **Sort based on recovered cases in descending order**

   ```python
   df.sort_values(by='Recovered', ascending=False)
   ```

10. **Cases in Germany**

    * Filtered dataset where region equals `'Germany'`.

    ```python
    df[df['Region'] == 'Germany']
    ```

---

## Insights Gained

* Identified the **most and least affected regions** based on confirmed and death cases.
* Observed that filtering confirmed cases greater than 10 helps in focusing on significant data.
* Discovered the variation in recovery rates across different regions.
* Sorted data helps compare confirmed and recovered trends effectively.

---

## Conclusion

* This project provides a clear and structured **analysis of COVID-19 data** across regions.
* It demonstrates essential data analysis techniques such as **grouping, filtering, and sorting** using Pandas.
* The insights derived can assist in understanding global and regional COVID-19 impacts.

---

🔗 <a href="https://github.com/Dharani1202/Covid-Dataset-Analysis-Using---Pandas/blob/main/Covid%20Project_2.ipynb"> View the Project </a>

---


