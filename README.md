# 📊 Our 12-Week Data Science Learning Roadmap

> Hey team! 👋 I designed this roadmap so we can grow together — whether you've coded before or you're starting from zero. Every session is 1.5 hours, twice a week, and each week builds naturally on the one before. We're not just learning theory — we're building real projects, developing real skills, and by the end, we'll each have something solid to show for it.
>
> **Our tools:** Python · Pandas · Matplotlib · Seaborn · Scikit-learn
> **Our pace:** 2 sessions per week · 1.5 hours each
> **Our outcome:** A portfolio of real data projects + the skills to back them up

---

## 🧭 How Every Week Is Structured

Each week has exactly two sessions. They always follow the same rhythm so we know what to expect.

| | Session 1 — Learn It | Session 2 — Apply It |
|---|---|---|
| **Purpose** | Understand the concept | Use it on a real dataset |
| **Format** | Guided walkthrough + practice | Group challenge + discussion |
| **Time** | 1.5 hours | 1.5 hours |
| **Outcome** | Everyone understands the tool | Everyone has working code |

### Session 1 Breakdown (1.5 hrs)
- **0:00 – 0:20** → I introduce the concept and why it matters
- **0:20 – 1:00** → We code it together, step by step
- **1:00 – 1:30** → Everyone tries it independently, I help where needed

### Session 2 Breakdown (1.5 hrs)
- **0:00 – 0:10** → Quick recap of Session 1
- **0:10 – 1:00** → Everyone works on the dataset challenge
- **1:00 – 1:30** → We share results, compare approaches, discuss insights

> 💡 **For mixed levels:** More experienced members help others during the independent practice block. Teaching something is the fastest way to solidify your own understanding.

---

## 👥 Rotating Weekly Roles

Every week we rotate four roles. This keeps things fair, builds everyone's confidence, and makes sure no one is just watching.

| Role | What You Do |
|---|---|
| 🔍 **Data Explorer** | Loads the dataset, explains what's in it, and shares 3 observations before we start |
| 📐 **Analyst** | Leads the challenge questions — writes the code and explains the logic |
| 📊 **Visualizer** | Turns the findings into at least one chart and explains what it shows |
| 🎤 **Presenter** | Summarises the week's key insight in 2–3 sentences at the end of Session 2 |

> I'll keep a rotation tracker so everyone gets each role at least twice across the 12 weeks.

---

## 🗓️ Week-by-Week Breakdown

---

### Week 1 — Getting Started with Data Analysis
> **Theme:** What is data analysis and how do we do it?
> **Dataset:** Student Grades | **Portfolio piece:** No (foundation week)

**Session 1 – Learn It**
- What data analysis is and where it's used in the real world
- The analysis workflow: Load → Explore → Clean → Analyze → Communicate
- Loading a CSV file with Pandas and reading its structure

**Session 2 – Apply It**
- Load the student grades dataset
- Answer: What is the average score? Who scored highest? Who scored lowest?
- Discuss: What would a teacher want to know from this data?

**What everyone should be able to do by end of week:**
- [ ] Load a CSV file in Python
- [ ] Read basic dataset information (shape, columns, data types)
- [ ] Calculate a simple average

---

### Week 2 — Exploring a Dataset Properly
> **Theme:** Before you analyze, you need to truly understand your data
> **Dataset:** Movie Ratings | **Portfolio piece:** No (foundation week)

**Session 1 – Learn It**
- DataFrames and Series — what they are and how they relate
- How to view, slice, and inspect a dataset
- Checking for missing values and understanding data types

**Session 2 – Apply It**
- Load the movie ratings dataset
- Answer: What are the top 10 rated movies? What genres exist? How many movies per genre?
- Discuss: What questions could a streaming platform ask from this data?

**What everyone should be able to do by end of week:**
- [ ] Navigate a DataFrame confidently
- [ ] Identify potential data quality issues
- [ ] Ask meaningful questions before jumping into analysis

---

### Week 3 — Filtering and Sorting Data
> **Theme:** Learning to zoom in on what actually matters
> **Dataset:** Football Player Statistics | **Portfolio piece:** No (skill-building week)

**Session 1 – Learn It**
- Selecting specific columns
- Filtering rows using conditions (single and multiple)
- Sorting data by one or more columns

**Session 2 – Apply It**
- Load the football statistics dataset
- Answer: Who are the top 10 scorers? Which players have 10+ assists? Which country has the most players?
- Discuss: How would a football scout use this data?

**What everyone should be able to do by end of week:**
- [ ] Filter a dataset using one or more conditions
- [ ] Sort results to rank players or items
- [ ] Chain multiple operations together cleanly

---

### Week 4 — Cleaning Messy Data
> **Theme:** Real data is messy. Cleaning it is 80% of the job.
> **Dataset:** Messy Sales Dataset | **Portfolio piece:** ⭐ Yes — first portfolio entry

**Session 1 – Learn It**
- Identifying and handling missing values (drop vs. fill)
- Finding and removing duplicates
- Fixing inconsistent formatting (e.g. "london", "London", "LONDON")
- Why data quality matters before any analysis

**Session 2 – Apply It**
- Load the messy sales dataset (intentionally broken)
- Document every issue found before fixing anything
- Clean the dataset step by step and save the cleaned version
- Discuss: What could go wrong if we analyzed the dirty version?

**What everyone should be able to do by end of week:**
- [ ] Identify common data quality issues
- [ ] Clean a dataset systematically
- [ ] Save a cleaned dataset as a new file

> 📁 **Portfolio note:** Save your cleaning script and write 3 bullet points explaining what you fixed and why. This goes in your portfolio.

---

### Week 5 — Grouping and Aggregation
> **Theme:** Summarising data to find patterns across categories
> **Dataset:** Retail Store Sales | **Portfolio piece:** No (skill-building week)

**Session 1 – Learn It**
- GroupBy in Pandas — how and why it works
- Aggregation functions: sum, mean, count, max, min
- Combining GroupBy with sorting to rank results

**Session 2 – Apply It**
- Load the retail store sales dataset
- Answer: Which region has the highest total sales? Which product category sells most? Which month performed best?
- Discuss: If you were the store manager, what decision would you make from this data?

**What everyone should be able to do by end of week:**
- [ ] Group a dataset by one or more columns
- [ ] Apply aggregation functions confidently
- [ ] Interpret grouped results and draw a conclusion

---

### Week 6 — Building Your First Visualizations
> **Theme:** A chart communicates what a table cannot
> **Dataset:** Retail Store Sales (same as Week 5) | **Portfolio piece:** ⭐ Yes

**Session 1 – Learn It**
- Why visualization is a core data science skill
- Introduction to Matplotlib: bar charts, line charts, histograms
- Chart anatomy: titles, axis labels, colors — making charts readable

**Session 2 – Apply It**
- Create 3 charts from the retail dataset:
  - Bar chart: Total sales by region
  - Line chart: Monthly sales trend
  - Histogram: Distribution of order values
- Each chart must have a title, labeled axes, and one written insight beneath it
- Discuss: Which chart tells the clearest story?

**What everyone should be able to do by end of week:**
- [ ] Build 3 different chart types in Matplotlib
- [ ] Format a chart so it's presentable
- [ ] Write one insight per chart

> 📁 **Portfolio note:** Save your 3 charts as image files with their written insights. This is your first visual portfolio piece.

---

### Week 7 — Better Visualizations with Seaborn
> **Theme:** Moving from functional charts to genuinely insightful ones
> **Dataset:** Global Population Data | **Portfolio piece:** ⭐ Yes

**Session 1 – Learn It**
- Introduction to Seaborn and how it differs from Matplotlib
- Distribution plots, box plots, and heatmaps
- Choosing the right chart for the right question

**Session 2 – Apply It**
- Load the global population dataset
- Create: A heatmap showing population by continent over decades, a box plot comparing distributions, a line chart of the top 5 fastest-growing countries
- Discuss: What surprised us in this data?

**What everyone should be able to do by end of week:**
- [ ] Use Seaborn to create at least 3 chart types
- [ ] Choose an appropriate chart type for a given question
- [ ] Identify a non-obvious insight from a visualization

> 📁 **Portfolio note:** Pick your best chart from this week and write a short paragraph explaining the insight it reveals.

---

### Week 8 — Understanding Statistics
> **Theme:** Numbers mean more when you understand what they're measuring
> **Dataset:** Weather Data | **Portfolio piece:** No (skill-building week)

**Session 1 – Learn It**
- Mean, median, mode — when each one matters
- Standard deviation and what spread tells us
- Correlation — what it is, what it isn't, and how to measure it
- How to avoid misreading statistics

**Session 2 – Apply It**
- Load the weather dataset
- Answer: What is the average temperature per month? Which months have the highest variability? Is there a correlation between humidity and temperature?
- Discuss: Can we trust the numbers without understanding the context?

**What everyone should be able to do by end of week:**
- [ ] Calculate and interpret key statistical measures
- [ ] Identify correlations and understand their limits
- [ ] Spot potentially misleading statistics

---

### Week 9 — Combining Multiple Datasets
> **Theme:** The most interesting questions need more than one table
> **Dataset:** Sales Dataset + Customer Dataset | **Portfolio piece:** ⭐ Yes

**Session 1 – Learn It**
- Why merging datasets is essential in real-world work
- Types of joins: inner, left, right, outer — with clear examples
- How to identify the right key column to join on
- Handling mismatches and duplicates after a merge

**Session 2 – Apply It**
- Merge the sales and customer datasets
- Answer: Which customer segment spends the most? Which region has the most loyal customers? What is the average order value per age group?
- Discuss: What questions could we not have answered before the merge?

**What everyone should be able to do by end of week:**
- [ ] Merge two datasets using a shared key
- [ ] Choose the correct join type for the question
- [ ] Answer questions that require combined data

> 📁 **Portfolio note:** Document the merge process and the 3 insights you found that required both datasets.

---

### Week 10 — Introduction to Machine Learning
> **Theme:** Moving from describing data to making predictions
> **Dataset:** House Prices | **Portfolio piece:** ⭐ Yes

**Session 1 – Learn It**
- What machine learning is — and what it isn't
- The difference between supervised and unsupervised learning
- Linear regression explained simply: inputs, outputs, and predictions
- Introduction to Scikit-learn: fit, predict, evaluate

> ⚠️ **Note for mixed levels:** We go slowly here. ML has new vocabulary and new thinking. The goal this week is understanding the concept, not perfecting the model.

**Session 2 – Apply It**
- Load the house prices dataset
- Build a simple linear regression model to predict price
- Evaluate the model: Is it accurate? Where does it struggle?
- Discuss: What features affect the price most? What would make the model better?

**What everyone should be able to do by end of week:**
- [ ] Explain what a prediction model does in plain English
- [ ] Build and evaluate a basic linear regression model
- [ ] Interpret model results and identify limitations

> 📁 **Portfolio note:** Save the model, your evaluation, and a short write-up explaining what the model does and what you'd improve.

---

### Week 11 — Final Project, Part 1: Choose, Clean & Explore
> **Theme:** Bringing everything together on a real dataset we choose as a group
> **Portfolio piece:** ⭐⭐ Major portfolio piece

**Our dataset options — we vote as a group:**

| Option | Why It's Interesting |
|---|---|
| 🚗 Traffic Accidents | Patterns by time, location, weather — real safety implications |
| 📱 Social Media Trends | Engagement, content types, audience behavior |
| ⚽ Sports Statistics | Player/team performance over a season or career |
| 🛍️ Retail & E-commerce | Customer behavior, product trends, revenue analysis |

**Session 1 – Choose & Set Up**
- Vote on our dataset as a group
- Load it, explore it together, and document what we find
- Each member writes down 3 questions they personally want to answer

**Session 2 – Clean & Divide**
- Clean the dataset together (apply everything from Week 4)
- Agree on 5 group questions we'll answer by Week 12
- Assign each member one section of the analysis to own

**Deliverables by end of Week 11:**
- [ ] Dataset is fully cleaned and ready
- [ ] 5 agreed analysis questions
- [ ] Each member has a clear assigned section

---

### Week 12 — Final Project, Part 2: Analyze, Visualize & Present
> **Theme:** This is what 12 weeks of work looks like
> **Portfolio piece:** ⭐⭐ Major portfolio piece

**Session 1 – Build & Polish**
- Each member completes their analysis section
- Everyone creates at least 2 visualizations for their section
- We review each other's work and give brief feedback

**Session 2 – Present & Celebrate**
- Each member presents their section: what they found, what it means, what surprised them
- We compile everything into one shared document
- Group reflection: What would we do differently? What do we want to learn next?
- We celebrate finishing 🎉

**Final deliverables (goes in everyone's portfolio):**
- [ ] Cleaned dataset with a documented cleaning log
- [ ] At least 2 visualizations per member
- [ ] Written insight for each finding
- [ ] Group presentation document

---

## 📁 Portfolio Tracker

By the end of Week 12, each person should have these portfolio pieces saved:

| Week | Portfolio Piece |
|---|---|
| Week 4 | Data cleaning script + cleaning log |
| Week 6 | 3 Matplotlib charts with written insights |
| Week 7 | Best Seaborn visualization + paragraph insight |
| Week 9 | Merged dataset analysis + 3 cross-dataset insights |
| Week 10 | ML model + evaluation write-up |
| Week 11–12 | Full final project (cleaning + analysis + visuals + presentation) |

---

## 📦 Our Dataset Library

| Dataset | Used In | Source |
|---|---|---|
| 🎓 Student Grades | Week 1 | Kaggle |
| 🎬 Movie Ratings | Week 2 | Kaggle |
| ⚽ FIFA Player Stats | Week 3 | Kaggle |
| 🛒 Retail Sales (Messy) | Week 4 | Kaggle |
| 🏪 Retail Store Sales | Week 5–6 | Kaggle (Superstore) |
| 🌍 Global Population | Week 7 | Google Dataset Search |
| 🌤️ Weather Data | Week 8 | Kaggle |
| 👥 Sales + Customer | Week 9 | Kaggle |
| 🏠 House Prices | Week 10 | Kaggle |
| 🏁 Final Project | Week 11–12 | Group vote |

---

## ✅ What We'll Be Able to Do After 12 Weeks

- [ ] Load, explore, and understand any new dataset
- [ ] Clean messy, real-world data systematically
- [ ] Filter, group, and aggregate data to answer business questions
- [ ] Build clear, well-labeled visualizations that tell a story
- [ ] Apply basic statistics to interpret data honestly
- [ ] Combine multiple datasets to answer deeper questions
- [ ] Build and evaluate a simple machine learning model
- [ ] Present findings clearly — in code, charts, and words
- [ ] Walk away with a real data science portfolio

---

> *Built by me, for us. Every session is designed to respect our time and push our skills forward. Let's make it count. 🚀*
