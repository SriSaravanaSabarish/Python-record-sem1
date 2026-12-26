# Exploration in Artificial Intelligence — Python Lab Programs

A collection of seven lab programs covering Python programming, data analysis with NumPy, Pandas, and Matplotlib, and keyword-based study tools.

## Problem It Solves
Builds hands-on skill in Python and data science, from file handling and data cleaning to visualization, so each concept is backed by working code.

## Technologies Used
- Python 3
- NumPy
- Pandas
- Matplotlib
- Google Colab (used for some experiments)

## Experiments
1. Menu-driven student information management (functions and dictionaries)
2. Student records using lists, tuples, dictionaries, text files, and CSV
3. IoT sensor data analysis using NumPy
4. Data cleaning and exploratory data analysis using Pandas
5. Data cleaning, EDA, and visualization using Pandas and Matplotlib
6. Retail sales data visualization using Matplotlib (line, bar, pie, and scatter charts)
7. Keyword-matching study assistant that retrieves notes and quiz questions from a CSV file

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/[SriSaravanaSabarish]/[Python-record-sem1].git
   cd [Python-record-sem1]
   ```
2. Install the required libraries (Python 3 must be installed):
   ```bash
   pip install numpy pandas matplotlib
   ```
3. Run a program:
   ```bash
   python filename.py
   ```
4. Experiments 5 and 6 read CSV files (`experiment_8_student_performance.csv` and `experiment_9_retail_sales.csv` in the manual). Place them in the same folder as the script. The original code uses `google.colab` to upload files, so on a local machine replace the upload line with a direct `pd.read_csv` call on the file name.

## Notes
- Experiment 7 uses keyword matching on a CSV file, not a live Generative AI model.

## What I Learned
## What I Learned
- How to organise a program with functions and store records in dictionaries and lists.
- How to save data to text and CSV files, and read it back.
- How NumPy helps me calculate the mean, median, and standard deviation of a list of numbers quickly.
- How to find and fill missing values and remove duplicates in a dataset with Pandas.
- How to turn cleaned data into charts with Matplotlib.
- How to pick the right chart: line for trends, bar for comparisons, pie for shares, and scatter for relationships.
- How a simple keyword search can match a question to the right study material.
