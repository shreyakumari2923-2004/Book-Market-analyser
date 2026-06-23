# 📚 Book Market Analyzer

A web scraping and data analytics project that collects book data from BooksToScrape, performs data cleaning, visualization, and price prediction using Machine Learning.

---

## 📌 Project Overview

This project extracts book information from the BooksToScrape website using Python and BeautifulSoup. The collected data is cleaned, analyzed, visualized, and used to build a simple machine learning model for book price prediction.

The project demonstrates the complete data analytics workflow:

1. Web Scraping
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Machine Learning

---

## 🚀 Technologies Used

- Python
- Pandas
- NumPy
- Requests
- BeautifulSoup
- Matplotlib
- Scikit-Learn
- Google Colab

---

## 📂 Dataset Features

The scraped dataset contains:

| Feature | Description |
|----------|-------------|
| Title | Name of the Book |
| Price | Book Price (£) |
| Rating | Book Rating (1-5) |

---

## 📊 Project Workflow

### 1. Web Scraping
- Connected to BooksToScrape website
- Extracted book titles
- Extracted prices
- Extracted ratings

### 2. Data Cleaning
- Removed currency symbols
- Converted prices into numerical values
- Converted rating categories into numerical ratings

### 3. Exploratory Data Analysis
- Average book price
- Average rating
- Most expensive books
- Rating distribution

### 4. Data Visualization
- Rating Distribution Chart
- Top 10 Most Expensive Books
- Price vs Rating Scatter Plot

### 5. Machine Learning
- Built a Simple Linear Regression model
- Predicted book prices using ratings
- Evaluated model performance using R² Score

---

## 📈 Visualizations

### Rating Distribution

![Rating Distribution](rating_distribution.png)

### Top 10 Most Expensive Books

![Expensive Books](expensive_books.png)

### Price vs Rating

![Price vs Rating](price_rating.png)

## 📌 Key Insights

- Book ratings are not always directly proportional to price.
- A few books contribute significantly to the higher end of the price distribution.
- Most books fall within a moderate price range.

---

## 🎯 Future Improvements

- Scrape all 50 pages of BooksToScrape (~1000 books).
- Extract book categories.
- Build advanced machine learning models.
- Create an interactive dashboard using Streamlit or Power BI.

---

