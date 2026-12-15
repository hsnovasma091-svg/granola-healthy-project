# 🥣 Is Granola Healthy? — Public vs. Nutritionists Survey Analysis

An exploratory data analysis (EDA) project comparing how nutrition experts and the general public perceive the healthiness of various food items—with a spotlight on the classic **granola** debate.

---

## 📌 Project Overview
Foods like **granola**, **sushi**, **coconut oil**, and **frozen yogurt** often sit in a gray area of nutrition. While marketing labels them as "healthy," nutritionists frequently disagree. This project analyzes survey data to uncover the largest perception gaps between nutritionists and everyday consumers.

### Key Questions Explored
* Which foods show the biggest gap between public perception and expert consensus?
* Where do nutritionists and the general public strongly agree?
* What foods leave experts or consumers most divided ("No Opinion" or split votes)?

---

## 📂 Repository Structure
```text
├── healthy-food-survey-experts.csv       # Survey responses from nutritionists
├── healthy-food-survey-public.csv        # Survey responses from the general public
├── granola-healthy-project_clean.ipynb   # Jupyter Notebook with data cleaning & visualizations
└── README.md
```
## 📊 Dataset Description & Source
The dataset originates from a nutrition survey conducted by The New York Times (and featured by FiveThirtyEight) comparing opinions from hundreds of nutritionists and a representative sample of the American public.

Original Article: Is Sushi ‘Healthy’? What About Granola? Where Americans and Nutritionists Disagree — The New York Times (The Upshot)

Data Repository: FiveThirtyEight / NYT Nutrition Survey Data

Columns        Included 
food           Name of the food item evaluated (52 foods total)
yes            Percentage of respondents who consider the food healthy
no             Percentage of respondents who do not consider the food healthy
no_opinion     Percentage of respondents with no opinion

## Tools & Technologies
Python 3

Pandas & NumPy — Data manipulation and gap calculations

Matplotlib / Seaborn — Data visualization

## 🚀 How to Run
git clone [https://github.com/hsnovasma091-svg/granola-healthy-project.git](https://github.com/hsnovasma091-svg/granola-healthy-project.git)

Navigate to the project folder and open the notebook:
    cd granola-healthy-project
    jupyter notebook granola-healthy-project_clean.ipynb


## 💡 Next Steps / Future Improvements
1.Add an interactive scatter plot comparing Public % vs. Experts % with a 45-degree agreement line.

2.Highlight the top 5 most over-rated and under-rated foods directly in this README with visual charts.
