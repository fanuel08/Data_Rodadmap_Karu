# 📊 Our Datasphere 12-Week Data Science Learning Roadmap

Hey team 👋 we've put this together so we have a clear, shared plan for the next 12 weeks. Whether you've coded before or you're starting completely fresh — this roadmap is built for all of us. Every week builds on the last, and by the end we'll each walk away with real skills and a portfolio of actual projects we built together.

**Our tools:** Jupyter Notebook · Google Colab · Python · Pandas · Matplotlib · Seaborn · Scikit-learn
**Our schedule:** Two sessions per week — one weekday session and one Saturday session
**Our goal:** Real projects, real skills, and a data science portfolio we're proud of

---

## 🧭 How Every Week Works

We follow the same rhythm every week so there's no confusion about what to expect.

| | Weekday Session — Learn It | Saturday Session — Apply It |
|---|---|---|
| **Purpose** | Understand the new concept | Use it on a real dataset |
| **Format** | Guided walkthrough + practice together | Group challenge + share findings |
| **Outcome** | Everyone understands the tool | Everyone has working code and an insight |

**Weekday Session** — We will introduce the week's concept, walk through it step by step, and we'll practice it together. By the end, everyone should feel comfortable with the idea before Saturday.

**Saturday Session** — We load the week's dataset and each tackle the challenge questions. We then come together, compare our approaches, and discuss what the data is actually telling us.

> 💡 **For our mixed levels:** If you're more experienced, use the practice time to help others around you. Teaching something is genuinely the fastest way to make it stick for yourself too. Any challenges kindly post on the group and we'll address.

---

## 👥 Our Rotating Roles

Each week we rotate four roles so that everyone gets experience with every part of the workflow. No one does the same job twice in a row.

| Role | What You Do |
|---|---|
| 🔍 **Data Explorer** | Loads the dataset, walks us through what's in it, and shares 3 initial observations before we start |
| 📐 **Analyst** | Leads the challenge questions — writes the code and explains the logic to the group |
| 📊 **Visualizer** | Turns the findings into at least one chart and explains what it shows |
| 🎤 **Presenter** | Closes Saturday's session with a 2–3 sentence summary of the week's key insight |

I'll keep a rotation tracker so everyone gets each role at least twice before we finish.

---

## 🗓️ Week-by-Week Plan

---

### Week 1 — Getting Started with Data Analysis
**Theme:** What is data analysis and how do we approach it?
**Dataset:** Student Grades · **Portfolio:** No — foundation week

**Weekday — Learn It**
- What data analysis is and where it shows up in the real world
- The workflow we'll follow every week: Load → Explore → Clean → Analyze → Communicate
- Loading a CSV file with Pandas and reading its basic structure

**Saturday — Apply It**
- Load the student grades dataset
- Find the average score, the highest mark, and the lowest mark
- Discuss: What would a teacher actually want to know from this data?

**By end of this week, everyone can:**
- [ ] Load a CSV file in Python
- [ ] Read basic dataset info — shape, columns, data types
- [ ] Calculate a simple average

---

### Week 2 — Exploring a Dataset Properly
**Theme:** Before you analyze, you need to truly understand your data
**Dataset:** Movie Ratings · **Portfolio:** No — foundation week

**Weekday — Learn It**
- DataFrames and Series — what they are and how they relate
- How to view, slice, and inspect a dataset
- Checking for missing values and understanding data types

**Saturday — Apply It**
- Load the movie ratings dataset
- Find the top 10 rated movies, list all genres, and count movies per genre
- Discuss: What questions would a streaming platform want to answer with this data?

**By end of this week, everyone can:**
- [ ] Navigate a DataFrame confidently
- [ ] Spot potential data quality issues early
- [ ] Ask meaningful questions before jumping into analysis

---

### Week 3 — Filtering and Sorting Data
**Theme:** Learning to zoom in on exactly what matters
**Dataset:** Football Player Statistics · **Portfolio:** No — skill-building week

**Weekday — Learn It**
- Selecting specific columns from a dataset
- Filtering rows using single and multiple conditions
- Sorting data by one or more columns to surface what matters

**Saturday — Apply It**
- Load the football statistics dataset
- Find the top 10 scorers, players with 10+ assists, and the country with the most players
- Discuss: How would a football scout actually use this data?

**By end of this week, everyone can:**
- [ ] Filter a dataset using one or more conditions
- [ ] Sort results to rank and compare
- [ ] Chain multiple Pandas operations together cleanly

---

### Week 4 — Cleaning Messy Data
**Theme:** Real data is messy. Cleaning it is 80% of the job.
**Dataset:** Messy Sales Dataset · **Portfolio:** ⭐ Yes — first portfolio entry

**Weekday — Learn It**
- Identifying and handling missing values — when to drop, when to fill
- Finding and removing duplicates
- Fixing inconsistent formatting (e.g. "london", "London", "LONDON")
- Why poor data quality ruins any analysis built on top of it

**Saturday — Apply It**
- Load the messy sales dataset (intentionally broken)
- Document every issue you find before touching anything
- Clean it step by step and save the cleaned version
- Discuss: What conclusions would we have drawn from the dirty version?

**By end of this week, everyone can:**
- [ ] Identify the most common data quality problems
- [ ] Clean a dataset systematically and document every step
- [ ] Save a cleaned dataset as a new file

> 📁 **Portfolio:** Save your cleaning script and write 3 bullet points explaining what you found, what you fixed, and why it mattered.

---

### Week 5 — Grouping and Aggregation
**Theme:** Summarising data to find patterns across categories
**Dataset:** Retail Store Sales · **Portfolio:** No — skill-building week

**Weekday — Learn It**
- GroupBy in Pandas — how it works and why it's so useful
- Aggregation functions: sum, mean, count, max, min
- Combining GroupBy with sorting to rank categories

**Saturday — Apply It**
- Load the retail store sales dataset
- Find the region with the highest total sales, the best-selling product category, and the strongest month
- Discuss: If you were the store manager, what one decision would you make from this data?

**By end of this week, everyone can:**
- [ ] Group a dataset by one or more columns
- [ ] Apply aggregation functions confidently
- [ ] Draw a real conclusion from grouped results

---

### Week 6 — Building Your First Visualizations
**Theme:** A chart communicates what a table never can
**Dataset:** Retail Store Sales (same as Week 5) · **Portfolio:** ⭐ Yes

**Weekday — Learn It**
- Why visualization is one of the most important skills in data science
- Introduction to Matplotlib: bar charts, line charts, histograms
- Chart anatomy — titles, axis labels, colors, and what makes a chart readable vs. confusing

**Saturday — Apply It**
- Build 3 charts from the retail dataset:
  - Bar chart: Total sales by region
  - Line chart: Monthly sales trend
  - Histogram: Distribution of order values
- Every chart needs a title, labeled axes, and one written insight beneath it
- Discuss: Which chart told the clearest story and why?

**By end of this week, everyone can:**
- [ ] Build 3 different chart types in Matplotlib
- [ ] Format a chart to a presentable standard
- [ ] Write one clear insight for each chart

> 📁 **Portfolio:** Save your 3 charts as image files alongside their written insights. This is your first visual portfolio piece.

---

### Week 7 — Better Visualizations with Seaborn
**Theme:** Moving from charts that work to charts that genuinely impress
**Dataset:** Global Population Data · **Portfolio:** ⭐ Yes

**Weekday — Learn It**
- Introduction to Seaborn and how it differs from Matplotlib
- Distribution plots, box plots, and heatmaps
- How to choose the right chart type for a given question

**Saturday — Apply It**
- Load the global population dataset
- Build a heatmap of population by continent across decades, a box plot comparing distributions, and a line chart of the 5 fastest-growing countries
- Discuss: What genuinely surprised us in this data?

**By end of this week, everyone can:**
- [ ] Use Seaborn to create at least 3 chart types
- [ ] Match the right chart type to the right question
- [ ] Spot a non-obvious insight from a visualization

> 📁 **Portfolio:** Pick your best chart from this week. Write one paragraph explaining what it shows and why it's interesting.

---

### Week 8 — Understanding Statistics
**Theme:** Numbers mean more when you understand what they're actually measuring
**Dataset:** Weather Data · **Portfolio:** No — skill-building week

**Weekday — Learn It**
- Mean, median, and mode — and when each one gives you a truer picture
- Standard deviation and what spread actually tells you about data
- Correlation — what it is, what it is not, and how to measure it properly
- How to avoid misreading or misrepresenting statistics

**Saturday — Apply It**
- Load the weather dataset
- Find the average temperature per month, the months with the most variability, and the correlation between humidity and temperature
- Discuss: Can we trust the numbers without understanding the context behind them?

**By end of this week, everyone can:**
- [ ] Calculate and interpret core statistical measures
- [ ] Identify correlations and explain their limits
- [ ] Recognise when statistics might be misleading

---

### Week 9 — Combining Multiple Datasets
**Theme:** The most interesting questions always need more than one table
**Dataset:** Sales Dataset + Customer Dataset · **Portfolio:** ⭐ Yes

**Weekday — Learn It**
- Why merging datasets is essential in real-world data work
- The four join types: inner, left, right, outer — with clear examples of when to use each
- How to identify the right key column to join on
- Handling mismatches and duplicates that appear after a merge

**Saturday — Apply It**
- Merge the sales and customer datasets
- Find which customer segment spends the most, which region has the most loyal customers, and the average order value by age group
- Discuss: What questions simply could not have been answered before the merge?

**By end of this week, everyone can:**
- [ ] Merge two datasets using a shared key column
- [ ] Choose the right join type for the question being asked
- [ ] Answer questions that require data from multiple sources

> 📁 **Portfolio:** Document your merge process and record the 3 insights that required both datasets to find.

---

### Week 10 — Introduction to Machine Learning
**Theme:** Moving from describing what happened to predicting what will happen
**Dataset:** House Prices · **Portfolio:** ⭐ Yes

**Weekday — Learn It**
- What machine learning is — and what people get wrong about it
- The difference between supervised and unsupervised learning
- Linear regression explained simply: inputs, outputs, and predictions
- Getting started with Scikit-learn: fit, predict, evaluate

> ⚠️ **Heads up:** We go deliberately slowly here. Machine learning introduces new vocabulary and a new way of thinking. The goal this week is to understand the concept clearly — not to build a perfect model.

**Saturday — Apply It**
- Load the house prices dataset
- Build a simple linear regression model to predict price
- Evaluate it: How accurate is it? Where does it struggle?
- Discuss: Which features matter most? What would make this model better?

**By end of this week, everyone can:**
- [ ] Explain what a prediction model does in plain English
- [ ] Build and evaluate a basic linear regression model
- [ ] Interpret the results and honestly identify the limitations

> 📁 **Portfolio:** Save your model and write a short explanation of what it does, how well it performed, and what you would improve.

---

### Week 11 — Final Project, Part 1: Choose, Clean & Explore
**Theme:** Everything we've learned, applied to one real project we own together
**Portfolio:** ⭐⭐ Major portfolio piece

**We vote on our dataset as a group:**

| Option | Why It's Interesting |
|---|---|
| 🚗 Traffic Accidents | Patterns by time, location, and weather — with real safety implications |
| 📱 Social Media Trends | Engagement rates, content types, and audience behavior |
| ⚽ Sports Statistics | Player or team performance across a season or career |
| 🛍️ Retail & E-commerce | Customer behavior, product trends, and revenue patterns |

**Weekday — Choose & Set Up**
- Vote on our dataset as a group
- Load it together, explore what's in it, and document our initial observations
- Every member writes down 3 questions they personally want to answer by Week 12

**Saturday — Clean & Divide**
- Clean the dataset together using everything we learned in Week 4
- Agree on 5 group questions we'll fully answer by the end of Week 12
- Assign each member one section of the analysis to own independently

**Deliverables before Week 12:**
- [ ] Dataset fully cleaned and ready to use
- [ ] 5 agreed analysis questions written down
- [ ] Every member has a clearly assigned section

---

### Week 12 — Final Project, Part 2: Analyze, Visualize & Present
**Theme:** This is what 12 weeks of work looks like
**Portfolio:** ⭐⭐ Major portfolio piece

**Weekday — Build & Polish**
- Each member completes their analysis section independently
- Everyone creates at least 2 visualizations for their part
- We review each other's work and give quick, honest feedback before Saturday

**Saturday — Present & Celebrate**
- Each member presents their section to the group: what they found, what it means, and what surprised them
- We compile everything into one shared project document
- Group reflection: What would we do differently? What do we want to learn next?
- Then we celebrate — 12 weeks done 🎉

**Final deliverables for every member's portfolio:**
- [ ] Cleaned dataset with a documented cleaning log
- [ ] At least 2 visualizations with written insights
- [ ] Your section of the group analysis
- [ ] Contribution to the final shared presentation

---

## 📁 Portfolio Tracker

By the end of Week 12, every member should have these six pieces saved:

| Week | What to Save |
|---|---|
| Week 4 | Data cleaning script + 3-point cleaning log |
| Week 6 | 3 Matplotlib charts with written insights |
| Week 7 | Best Seaborn chart + one paragraph of insight |
| Week 9 | Merged dataset analysis + 3 cross-dataset findings |
| Week 10 | Linear regression model + evaluation write-up |
| Weeks 11–12 | Full final project — cleaning, analysis, visuals, and presentation |

---

## 📦 Our Dataset Library

| Dataset | Used In | Where to Get It |
|---|---|---|
| 🎓 Student Grades | Week 1 | Kaggle |
| 🎬 Movie Ratings | Week 2 | Kaggle |
| ⚽ FIFA Player Stats | Week 3 | Kaggle |
| 🛒 Messy Sales Data | Week 4 | Kaggle |
| 🏪 Retail Store Sales | Weeks 5–6 | Kaggle (Superstore Dataset) |
| 🌍 Global Population | Week 7 | Google Dataset Search |
| 🌤️ Weather Data | Week 8 | Kaggle |
| 👥 Sales + Customer | Week 9 | Kaggle |
| 🏠 House Prices | Week 10 | Kaggle |
| 🏁 Final Project | Weeks 11–12 | Group vote |

---

## ✅ What We'll Be Able to Do After 12 Weeks

- [ ] Load, explore, and understand any new dataset confidently
- [ ] Clean messy, real-world data systematically
- [ ] Filter, group, and aggregate data to answer real questions
- [ ] Build clear, well-labeled visualizations that tell a story
- [ ] Apply statistics to interpret data honestly and accurately
- [ ] Combine multiple datasets to answer deeper questions
- [ ] Build and evaluate a simple machine learning model
- [ ] Present findings clearly — in code, in charts, and in words
- [ ] Have a real data science portfolio to show for it

*Datasphere. Two sessions a week, one concept at a time, zero shortcuts. Let's make it count. 🚀*
