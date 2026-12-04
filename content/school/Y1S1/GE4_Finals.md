# GE4 Mathematics in the Modern World — Finals
**Covers:** Unit 5 (Statistics Basics) · Unit 6 (Organizing & Presenting Data) · Unit 7 (Central Tendency, Ungrouped) · Unit 8 (Grouped Data) · Unit 9 (Graph Theory) · Unit 10 (Properties of Graphs & Euler) · Unit 11 (Linear Equations & Functions) · Unit 12 (Linear Inequalities) · Unit 13 (Linear Programming)

> **How to use this:** Every math topic has 3 parts: **① the idea in plain words → ② the rule/formula → ③ a worked example, step by step.** Exam items are marked **📌 (exam item)**. If a slide problem had no answer, I solved it and marked it **✍️ (my solution)**. There is one mixed **Practice Quiz** covering all units at the very end.

---

## UNIT 5 — STATISTICS BASICS

### 5.1 What is Statistics?
- **Statistics** = collecting, organizing, analyzing, and interpreting **data** to make decisions.
- **Data** = facts and figures we collect. They can be **numbers** (height) or **not numbers** (religion), and they need **context** (see the 6 W's, 5.7).
- **Task of statistics:** "to reduce large masses of data to some meaningful values."

| Division | What it does | Example |
|---|---|---|
| **Descriptive** statistics | **Describes** the group you actually observed | "The average score of our class is 82." |
| **Inferential** statistics (statistical inference, inductive statistics) | Uses a **sample** to **predict / generalize** about the whole population | "Based on 200 voters, about 58% of all voters support Candidate A." |

> 🔑 **Describe what you have → descriptive. Predict what you don't have → inferential.**

### 5.2 The Building Blocks
| Term | Plain meaning | Class-survey example |
|---|---|---|
| **Universe** | The set of **units/entities** the data came from (people, plants, buildings, farms…) | All students in our class |
| **Variable** | A **characteristic** you can observe or measure in **every** unit | Height, sex, number of siblings |
| **Population** | **All possible values of one variable** (so 12 variables → 12 populations). Also defined as **all members of the group** you draw conclusions about | The heights of all the students |
| **Sample** | A **subgroup** of the universe or population | 10 students picked from the class |
| **Constant** | A "variable" that can only take **one value** | Age of students in a class of all 15-year-olds; boiling point of water in °C |

### 5.3 Qualitative vs Quantitative
![Variables split into qualitative (nominal, ordinal) and quantitative (discrete, continuous)](ge4-finals/data-types.svg)

| Type | Answers… | Examples |
|---|---|---|
| **Qualitative** (categorical) | "**What kind?**" Not really numbers (codes like 1 = male, 2 = female are just labels). May or may not have an order (high/middle/low income has order; religion has none) | Sex, religion, civil status, region, highest educational attainment |
| **Quantitative** (numerical) | "**How much? How many?**" Has real **units of measure** | Height, weight, number of cars, household size, income |

Qualitative variables split again:

| | Meaning | Examples |
|---|---|---|
| **Nominal** | Categories with **no natural order** (just labels) | Sex, religion, blood type, jersey number |
| **Ordinal** | Categories **with a rank/order**, but the gaps between ranks aren't equal | Satisfaction rating (poor → excellent), year level (freshman → senior), hotel stars |

> 🔑 Ask: **"Can I rank these?"** → ordinal. **"Are they just labels?"** → nominal.

Quantitative variables split again:

| | Meaning | Examples |
|---|---|---|
| **Discrete** | **Counted**. Countable values (0, 1, 2, …) | Number of patients, days until a phone fails, age to the nearest year |
| **Continuous** | **Measured**. Any value in a range (uncountably many) | Exact height, exact volume of a liquid, time in a queue |

> 🔑 Ask: **"Can I count it one by one?"** → discrete. **"Do I need a ruler/scale/clock?"** → continuous.

### 5.4 Population vs Sample, Parameter vs Statistic
| Term | Meaning | Example |
|---|---|---|
| **Population** | The **whole group** | **All** first-year students of the university |
| **Sample** | A **part** of the population that you actually measure | **50** first-year students picked from the list |
| **Parameter** | A number describing the **population** | The average age of **all** first-year students is 18.4 |
| **Statistic** | A number describing the **sample** | The average age of the **50 students surveyed** is 18.6 |

> 🔑 **P**arameter → **P**opulation. **S**tatistic → **S**ample.
> ⚠️ "Statistics" (the subject) ≠ "a statistic" (a number from a sample).

### 5.5 Sources of Data and Kinds of Variables
| Term | Meaning | Examples |
|---|---|---|
| **Primary data** | From the **original source** (you collected it) | Interview, survey, mail-in questionnaire, experiment |
| **Secondary data** | Taken from **previously recorded** data | Research articles, business periodicals, financial statements, government reports |
| **Independent variable** | **Controlled** by the researcher (the "cause") | Hours of review the researcher assigns |
| **Dependent variable** | The behavior **measured**; expected to be **influenced by** the independent variable (the "effect") | The resulting exam score |

> Variables can be classified two ways: **experimental** (independent / dependent) and **mathematical** (qualitative / quantitative, discrete / continuous).

### 5.6 Levels of Measurement (lowest → highest)
Each level has everything the level below it has, **plus one more feature**.

| Level | What it tells you | Has a true zero? | Examples |
|---|---|---|---|
| **① Nominal** | Only that values are **different** (labels / categories, no order) | No | Sex, religion, citizenship, blood type, jersey number, course |
| **② Ordinal** | Different **+ direction** (more/less, a **rank/order**), but gaps are not equal | No | Freshman→Senior, satisfaction (unsatisfied → very satisfied), movie ratings (G, PG, PG-13, R-18), faculty rank, hotel stars, grades 1.0, 1.25, … |
| **③ Interval** | Different + direction **+ equal gaps (amount of difference)**, but **NO true zero** | No | Temperature in °C or °F, calendar year, IQ |
| **④ Ratio** | All of the above **+ an absolute (true) zero** (0 = none) | **Yes** | Weight, age, salary in pesos, height |

- Nominal and ordinal = **qualitative**. Interval and ratio = **quantitative**.
- Nominal categories must be **mutually exclusive** (each item fits in **only one** category) and **exhaustive** (**every** item fits in some category).

> 🔑 **Interval vs Ratio test:** "Does 0 mean NONE?" 0 kg = no weight → **ratio**. 0 °C is still a temperature → **interval**.
> ⚠️ A jersey number (#23) is a number, but it is **nominal**. It's only a label.
> ⚠️ 20 °C is NOT "twice as hot" as 10 °C (interval). But 20 kg IS twice 10 kg (ratio).

### 5.7 The 6 W's of Data
To put data in context, answer: **Who** provided it? **What** information (and in what unit)? **When** was it collected? **Where**? **Why**? **HoW** was it collected?
- A **census** collects data from **all** possible respondents.
- Data **confidentiality** matters, and giving correct information to government data collection is every citizen's responsibility.
- Decide **what** data to collect **before** collecting.

### 5.8 Slide Activities ✍️ (my answers; the slides left them blank)
**A. Class survey variables**

| Variable | Type | Discrete / Continuous | Level |
|---|---|---|---|
| Class student number | Qualitative (it's only an ID) | — | Nominal |
| Sex | Qualitative | — | Nominal |
| Number of siblings | Quantitative | Discrete | Ratio |
| Weight (kg) | Quantitative | Continuous | Ratio |
| Height (cm) | Quantitative | Continuous | Ratio |
| Age of mother (years) | Quantitative | Discrete (age to the nearest year) | Ratio |
| Usual daily allowance (₱) | Quantitative | Discrete (money is counted) | Ratio |
| Usual daily food expenditure (₱) | Quantitative | Discrete | Ratio |
| Usual number of text messages a day | Quantitative | Discrete | Ratio |
| Usual sleeping time (hours of sleep) | Quantitative | Continuous | Ratio (if it means *clock time* you sleep, e.g. 10 PM, it's interval) |
| Most preferred color | Qualitative | — | Nominal |
| Happiness index for the day (e.g. 1–5 scale) | Qualitative | — | Ordinal |

**B. Teachers' questionnaire.** Universe = **all teachers of that school**.
- **Qualitative:** highest educational attainment, predominant hair color, civil status, brand of laundry soap.
- **Quantitative, discrete:** number of children in the household, total household expenditures last month (₱), amount spent on rice last week (₱).
- **Quantitative, continuous:** body temperature, hours standing in a bank queue, distance travelled to school, hours on Facebook.

> Some books call money "continuous". The safe exam reasoning: money is **counted** (to the centavo), so **discrete**. If your teacher's key says otherwise, follow the key.

---

## UNIT 6 — ORGANIZING AND PRESENTING DATA

### 6.1 Frequency Distribution
- **Idea:** a **table** that sorts data into **non-overlapping classes** and shows **how many** (frequency) fall in each.
- Classes must be **mutually exclusive and exhaustive**.

| Kind | Use it for |
|---|---|
| **Categorical** frequency distribution | **Nominal or ordinal** data (political party, gender, year level, business type) |
| **Grouped** frequency distribution | **Interval or ratio** data when the **range is large** |

**Percent of a class:** **% = (f / n) × 100%** (f = class frequency, n = total number of values)

### 6.2 📌 Example: Categorical Frequency (from the slides)
Twenty applicants were rated: High, High, High, Low, Average, Average, Low, Average, Average, Average, Low, Average, Average, High, High, Low, Low, Average, High, High.
- **Step 1:** make a table with columns Class, Tally, Frequency, Percent.
- **Step 2:** tally each value. **Step 3:** count the tallies. **Step 4:** percent = f/20 × 100.

| Class | Tally | f | Percent |
|---|---|---|---|
| High | ~~IIII~~ II | 7 | 7/20 = **35%** |
| Average | ~~IIII~~ III | 8 | 8/20 = **40%** |
| Low | ~~IIII~~ | 5 | 5/20 = **25%** |
| **Total** | | **20** | **100%** |

### 6.3 Building a Grouped Frequency Distribution
1. **Number of classes:** **k = 1 + 3.322 log N** (N = number of values). Round up to a whole number.
2. **Range:** **r = highest value − lowest value**
3. **Class size:** **c = r / k** (round up)
4. First lower limit = **lowest value**; first upper limit = **lower limit + c − 1**
5. Keep adding c until a class contains the highest value.

**Worked example ✍️ (my example, rebuilds the SJS Travel table used in Unit 8):** 50 ages, lowest 18, highest 80.
- k = 1 + 3.322 log 50 = 1 + 3.322(1.699) = 6.64 → **7 classes**
- r = 80 − 18 = **62**
- c = 62 / 7 = 8.86 → **9**
- First class: 18 to 18 + 9 − 1 = **18–26**, then 27–35, 36–44, 45–53, 54–62, 63–71, **72–80** ✅ (80 is inside the last class)

### 6.4 Three Ways to Present Data
| Method | Data is shown as… | Example |
|---|---|---|
| **Textual** | A **paragraph** | "Most of the nursing students are female: 3,625 or 72.5%, while 1,375 or 27.5% are male." |
| **Tabular** | **Rows and columns** | Table 1: Male 1,375 (27.5%), Female 3,625 (72.5%), Total 5,000 (100%) |
| **Graphical** | A **picture**: bar graph, line graph, pie chart, scatter plot, histogram | the histogram below |

![Histogram of the ages of 50 people taking travel tours](ge4-finals/histogram-ages.svg)

> 🔑 In a **histogram**, the bars **touch** because the classes run on continuously, from one class boundary to the next.

---

## UNIT 7 — MEASURES OF CENTRAL TENDENCY (UNGROUPED DATA)

A **measure of central tendency** is **one number that represents the center** of a data set (an "average"). The three main ones: **mean, median, mode**.

### 7.1 The Mean (average)
- **Idea:** add everything, divide by how many.
- **Sample mean:** **x̄ = Σx / n** · **Population mean:** **μ = Σx / N**

**Slide example 1 (sample):** daily rates of 8 employees: ₱550, 420, 560, 500, 700, 670, 860, 480.
- Sum = **4,740**, n = 8 → 4,740 / 8 = ✅ **₱592.50**

**Slide example 2 (population):** ages 53, 45, 59, 48, 54, 46, 51, 58, 55.
- Sum = **469**, N = 9 → 469 / 9 = ✅ **52.11 ≈ 52 years**
- ⚠️ The slide's last line says "approximately **53**". That's a rounding slip: 52.11 rounds to **52**.

**📌 Worked example (exam item):** mean of **70, 72, 77, 78, 86, 84, 79**.
- Add → **546**. Count → n = **7**. Divide → 546 / 7 = ✅ **78**

**Properties of the mean**
- Only **one** mean per data set. Uses **every** value. Good for **comparing** data sets.
- For **interval and ratio** data.
- 🔑 **Affected by extreme (very small or very large) values.**
- **Cannot** be computed for a frequency table with an **open-ended class** (e.g. "60 and above").

### 7.2 The Median (middle value)
- **Idea:** the **middle** value of the **data array** (data sorted ascending or descending).
- **Step 1 is ALWAYS: sort.**

| n is… | Median is… | Position |
|---|---|---|
| **Odd** | the **single middle** value | (n + 1)/2 |
| **Even** | the **average of the 2 middle** values | between n/2 and n/2 + 1 |

**Slide example 1 (odd):** ages 53, 45, 59, 48, 54, 46, 51, 58, 55
- Sort → 45, 46, 48, 51, **53**, 54, 55, 58, 59. n = 9 → position (9+1)/2 = **5th** → ✅ **53**

**Slide example 2 (even):** ₱550, 420, 560, 500, 700, 670, 860, 480
- Sort → 420, 480, 500, **550, 560**, 670, 700, 860. n = 8 → position **4.5th** → (550 + 560)/2 = ✅ **₱555**

**📌 Worked example (exam item):** blood pressure **135, 121, 119, 116, 130, 121, 131**
- Sort → 116, 119, 121, **121**, 130, 131, 135. n = 7 → 4th value → ✅ **121**

**Properties of the median**
- Only **one** median. **Not affected** by extreme values.
- **Can** be computed for an **open-ended** frequency distribution.
- For **ordinal, interval and ratio** data (most valuable for ordinal).

> ⚠️ #1 mistake: **forgetting to sort.** In the BP example the unsorted middle value is 116, which is wrong.

### 7.3 The Mode (most frequent)
- **Idea:** the value that appears **most often**. The **easiest** average to find.

| Type | Meaning | Example |
|---|---|---|
| **No mode** | Nothing repeats | 45, 46, 48, 51, 53, 54, 55, 58, 59 |
| **Unimodal** | **One** mode | 5, 7, 7, 9, 12 → **7** |
| **Bimodal** | **Two** modes | 8, 8, 9, 10, 10 → **8 and 10** |
| **Multimodal** | More than two | 1, 1, 2, 2, 3, 3, 4 → 1, 2, 3 |

**Slide example 1:** PSP sales 15, 17, 10, 12, 13, 10, 14, 10, 8, 9 → sorted 8, 9, **10, 10, 10**, 12, 13, 14, 15, 17 → ✅ **mode = 10**

**Slide example 2:** LCD TVs made: 20, 18, 19, 25, 20, 21, 20, 25, 30, 29, 28, 29, 25, 25, 27, 26, 22, 20 → **20 appears 4×, 25 appears 4×** → ✅ **bimodal: 20 and 25**

**Slide example 3:** ages 53, 45, 59, 48, 54, 46, 51, 58, 55 → every value once → ✅ **no mode**

**Properties of the mode:** can have more than one or none · **not affected** by extreme values · works for **nominal, ordinal, interval and ratio** data.

> 🔑 The mode is the **only** measure you can use for **nominal** data (most common blood type, most saleable shoe size).

**📌 Worked example (exam item):** **8, 8, 9, 10, 10**
- **Mean** = 45/5 = **9** · **Median** = 3rd value = **9** · **Mode** = **8 and 10** (bimodal)
- ✅ **Mean = Median (both 9)**

**Worked example:** **5, 7, 7, 9, 12** → Mean = 40/5 = **8** · Median = **7** · Mode = **7**

### 7.4 The Weighted Mean
- **Idea:** use when values **don't count equally**. Each value x has a **weight** w (how many people, units, items).
- **Formula:** **x̄w = Σ(w·x) / Σw**

**Slide example:** Math Dept salaries: 18 instructors earn ₱30,500, 12 assistant professors ₱33,700, 7 associate professors ₱38,600, 3 professors ₱45,000.

| Salary (x) | People (w) | w·x |
|---|---|---|
| 30,500 | 18 | 549,000 |
| 33,700 | 12 | 404,400 |
| 38,600 | 7 | 270,200 |
| 45,000 | 3 | 135,000 |
| **Total** | **Σw = 40** | **Σwx = 1,358,600** |

- 1,358,600 / 40 = ✅ **₱33,965.00**

**📌 Worked example (exam item):** 1,000 items at ₱10, 500 at ₱20, 500 at ₱25, 100 at ₱30.
- Σwx = 10,000 + 10,000 + 12,500 + 3,000 = **35,500**; Σw = **2,100**
- 35,500 / 2,100 = ✅ **≈ ₱16.90**

> ⚠️ Don't just average the 4 prices: (10 + 20 + 25 + 30)/4 = 21.25 is wrong, because most items sold at ₱10.

**Worked example (grades):** 3 units → 90, 2 units → 85, 1 unit → 80. Σwx = 270 + 170 + 80 = **520**; Σw = **6** → 520/6 = ✅ **86.67**

### 7.5 📌 The "Jabez" item: extreme scores and the mean
**The item:** Jabez's scores are 70, 72, 77, 78, 86, 84, 79 (mean 78). Replace his **lowest** with **20** and his **highest** with **100**. New mean? Choices: **78.00 / 77.91 / 74.70 / 73.86**.

- Strictly as worded: 70 → 20 and 86 → 100. New sum = 546 − 70 + 20 − 86 + 100 = **510** → 510/7 = **72.86**, which is **not a choice**.
- **73.86** × 7 = **517**, which happens if 70 → 20 and **79** (the last score) → 100. So the key likely replaced the last score, or the item has a typo.
- **On the exam, pick 73.86** (closest). If you can, ask your teacher.

> 🔑 The lesson: one extreme low score (20) dragged the mean from 78 into the low 70s. **The mean is greatly affected by extreme scores.** The median would barely move.

### 7.6 When to use which?
| Use the… | When… | Example |
|---|---|---|
| **Mode** | You want the **most common** item, or the data is **nominal** | **Most saleable shoe size** |
| **Median** | There are **outliers** (extreme values), or the data is ordinal | Household income in a barangay with one billionaire |
| **Mean** | Data is **even, no outliers** (interval/ratio) | Average quiz score of a class |

---

## UNIT 8 — GROUPED DATA (FREQUENCY DISTRIBUTION)

### 8.1 Parts of a Frequency Table
Using the class **39–41**:

| Term | Meaning | How to get it | For 39–41 |
|---|---|---|---|
| **Class limits** | The numbers written in the table | lower limit (LL), upper limit (UL) | 39 and 41 |
| **Class boundaries** | The "real" limits with no gaps | LL − 0.5 and UL + 0.5 | **38.5 – 41.5** |
| **Class size (i)** | Width of a class | difference of two consecutive **lower limits** | 42 − 39 = **3** |
| **Class mark / midpoint (x)** | The middle of the class | (LL + UL)/2 | **40** |
| **Frequency (f)** | How many values are in the class | given | 8 |
| **<cf** | Running total of f, **from the LOWEST class** | add f's from the lowest class up | 23 |
| **N (Σf)** | Total number of values | add all f | 40 |

> ⚠️ Class size is **not** UL − LL. For 39–41 that gives 2, but the class holds 39, 40, 41 = **3** values.

### 8.2 Formulas
| Measure | Formula | Where |
|---|---|---|
| **Mean** | **x̄ = Σfx / n** (μ = Σfx / N for a population) | x = class mark |
| **Median** | **Md = LB + [(N/2 − <cf) / f] · i** | LB = lower boundary of the **median class** (first class whose <cf reaches N/2); <cf = cumulative frequency of the class **just before** it; f = its frequency |
| **Mode** | **Mo = LB + [d1 / (d1 + d2)] · i** | modal class = **highest f**; d1 = f(modal) − f(class **before**/lower); d2 = f(modal) − f(class **after**/higher) |

> ⚠️ **<cf is ALWAYS counted from the LOWEST class**, even if the table is printed highest-first.

### 8.3 Slide Example: SJS Travel Agency (ages of 50 people, ascending table)
| Class | f | x | fx | <cf |
|---|---|---|---|---|
| 18–26 | 3 | 22 | 66 | 3 |
| 27–35 | 5 | 31 | 155 | 8 |
| 36–44 | 9 | 40 | 360 | **17** ← <cf before |
| **45–53** | **14** | 49 | 686 | 31 ← median & modal class |
| 54–62 | 11 | 58 | 638 | 42 |
| 63–71 | 6 | 67 | 402 | 48 |
| 72–80 | 2 | 76 | 152 | 50 |
| **Total** | **50** | | **2,459** | |

**① Mean** = 2,459 / 50 = ✅ **49.18 ≈ 49 years**
- ⚠️ The slide says "approximately **50** years old." 49.18 rounds to **49**; use 49.18 if the choices have decimals.

**② Median**
- N/2 = 50/2 = **25**. The first <cf ≥ 25 is **31** → median class **45–53**.
- LB = 45 − 0.5 = **44.5**, <cf before = **17**, f = **14**, i = **9**
- Md = 44.5 + [(25 − 17)/14] · 9 = 44.5 + (0.5714)(9) = 44.5 + 5.14 = ✅ **49.64**

**③ Mode**
- Modal class = highest f = **45–53** (f = 14). LB = **44.5**
- d1 = 14 − 9 = **5** (class before) · d2 = 14 − 11 = **3** (class after)
- Mo = 44.5 + [5/(5 + 3)] · 9 = 44.5 + 5.625 = ✅ **50.13**

### 8.4 📌 Full Worked Example (exam item, table printed highest-first)
N = 40, i = 3.

| Class | f | x | fx | Boundaries | <cf (from the bottom) |
|---|---|---|---|---|---|
| 54–56 | 3 | 55 | 165 | 53.5–56.5 | 40 |
| 51–53 | 2 | 52 | 104 | 50.5–53.5 | 37 |
| 48–50 | 1 | 49 | 49 | 47.5–50.5 | 35 |
| 45–47 | 5 | 46 | 230 | 44.5–47.5 | 34 |
| 42–44 | 6 | 43 | 258 | 41.5–44.5 | 29 |
| **39–41** | **8** | **40** | **320** | **38.5–41.5** | **23** ← median class |
| 36–38 | 4 | 37 | 148 | 35.5–38.5 | 15 |
| 33–35 | 6 | 34 | 204 | 32.5–35.5 | 11 |
| 30–32 | 2 | 31 | 62 | 29.5–32.5 | 5 |
| 27–29 | 3 | 28 | 84 | 26.5–29.5 | 3 |
| **Total** | **N = 40** | | **Σfx = 1,624** | | |

- **Mean** = 1,624 / 40 = ✅ **40.6**
- **Mode:** modal class 39–41 (f = 8), LB = 38.5, d1 = 8 − 4 = **4** (36–38), d2 = 8 − 6 = **2** (42–44). Mo = 38.5 + (4/6)(3) = 38.5 + 2 = ✅ **40.5**
- **Median:** N/2 = **20**. <cf from the bottom: 3, 5, 11, 15, **23** → median class **39–41**. Md = 38.5 + [(20 − 15)/8] · 3 = 38.5 + 1.875 = ✅ **40.375 ≈ 40.38**

> ⚠️ If you count cf from the **top** (3, 5, 6, 11, 17, 25…) you use **17** instead of 15 as the <cf before, and get a wrong median: 38.5 + [(20 − 17)/8] · 3 = **39.63**.

### 8.5 Practice Example (solved)
| Class | f | x | fx | Boundaries | <cf |
|---|---|---|---|---|---|
| 10–14 | 2 | 12 | 24 | 9.5–14.5 | 2 |
| 15–19 | 5 | 17 | 85 | 14.5–19.5 | 7 |
| **20–24** | **8** | **22** | **176** | **19.5–24.5** | **15** |
| 25–29 | 4 | 27 | 108 | 24.5–29.5 | 19 |
| 30–34 | 1 | 32 | 32 | 29.5–34.5 | 20 |
| **Total** | **N = 20** | | **Σfx = 425** | | |

- i = 5 · **Mean** = 425/20 = **21.25**
- **Median:** N/2 = 10 → class 20–24. Md = 19.5 + [(10 − 7)/8] · 5 = **21.375 ≈ 21.38**
- **Mode:** d1 = 8 − 5 = 3, d2 = 8 − 4 = 4. Mo = 19.5 + (3/7)(5) = **≈ 21.64**

---

## UNIT 9 — GRAPH THEORY

> ⚠️ Here a **graph** is NOT a bar or line graph. It is **dots (vertices)** joined by **lines (edges)**.

### 9.1 What is a Graph?
- A **graph (network)** shows **connections or relationships** between things. Things = **dots/points (vertices)**; connections = **lines (edges)**.
- Used for trains, **scheduling**, traffic flow, hospital bed usage, project management; businesses and governments use them to find **optimum** solutions.
- Example: in a road map of towns, A and C are **directly connected** if an edge joins them.

**Formal definition:** a graph G is a **triple**: a **vertex set V(G)**, an **edge set E(G)**, and a **relation** that assigns each edge a pair of vertices (its **endpoints**).

### 9.2 The Königsberg Bridge Problem (where graph theory started)
- Königsberg (Prussia) sat on the Pregel river: **two islands + both banks**, joined by **7 bridges**.
- **Question:** can you leave home, cross **every bridge exactly once**, and return home?
- **Model:** each land region = a **vertex** (W, X, Y, Z); each bridge = an **edge** (e1…e7).

![Königsberg bridges as a graph: W has degree 5, X, Y, Z have degree 3](ge4-finals/konigsberg.svg)

- ✍️ **Answer: NO.** Every vertex has an **odd** degree (W = 5, X = 3, Y = 3, Z = 3). A round trip over every edge once needs **all even** degrees (Unit 10.6).

### 9.3 Basic Terms
| Term | Meaning |
|---|---|
| **Vertex** (pl. vertices) | A point / dot / node |
| **Edge** | A line joining two vertices |
| **Endpoints** | The two vertices of an edge |
| **Adjacent / neighbors** | Two vertices that are the **endpoints of an edge** |
| **Loop** | An edge whose **two endpoints are the same** vertex |
| **Multiple edges** | Two or more edges with the **same pair of endpoints** |
| **Simple graph** | **No loops and no multiple edges** |
| **Degree** | Number of edges touching a vertex (a **loop counts 2**) |
| **Finite graph** | Vertex set and edge set are **finite** |
| **Null graph** | Vertex set and edge set are both **empty** |

![Loop at A, multiple edges between A and B, and a simple graph](ge4-finals/graph-basics.svg)

**Example (slide):** in the square A–B–D–C–A with diagonal B–C, **A and B are adjacent**; **A and D are not** (no edge A–D).

> 🔑 **Handshake rule:** sum of all degrees = **2 × number of edges** (each edge has 2 ends). So the number of odd-degree vertices is always **even**.
> Example: degrees 3, 3, 2, 2, 2 → sum 12 → **6 edges**.

### 9.4 Complement, Clique, Independent Set
| Term | Meaning | Memory trick |
|---|---|---|
| **Complement G′** of a simple graph G | Same vertices; an edge is in G′ **exactly when it is NOT in G** | "flip every edge on/off" |
| **Clique** | Vertices that are **pairwise adjacent** (a complete subgraph) | everyone knows everyone |
| **Independent set** | Vertices that are **pairwise non-adjacent** | total strangers |

![Graph G with clique x, y, u highlighted, and its complement G′](ge4-finals/complement.svg)

**Slide example:** G has edges uy, uv, ux, vw, wx, xy.
- **{x, y, u}** is a **clique** (xy, yu, ux are all edges).
- **{u, w}** is an **independent set** (no edge u–w).
- ✍️ **G′**: all 10 possible pairs of 5 vertices minus G's 6 edges → **uw, vx, vy, wy** (4 edges).

### 9.5 Bipartite Graphs
- **Idea:** split the vertices into **two groups** so that **every edge goes between the groups**, never inside one. Each group is an **independent set** (a **partite set**).
- Used for **matching problems** (boys–girls) and **job assignment** (workers–jobs).

![Bipartite graph of workers and jobs with a matching in red](ge4-finals/bipartite.svg)

### 9.6 Coloring and Chromatic Number
- **Coloring:** give vertices colors so **adjacent vertices get different colors**.
- **Chromatic number χ(G)** = the **minimum** number of colors needed.

![Coloring examples: slide graph needs 3 colors, C4 needs 2, C5 needs 3](ge4-finals/coloring.svg)

| Graph | χ | Why |
|---|---|---|
| **Kn** (complete) | **n** | every vertex touches every other |
| **Even cycle** (C4, C6…) | **2** | alternate red, blue |
| **Odd cycle** (C3, C5…) | **3** | alternating fails at the last vertex |
| Has an edge, no odd cycle (bipartite) | 2 | |
| No edges | 1 | |

### 9.7 Maps and Scheduling (coloring in real life)
- A **map** is a partition of the plane into **connected regions**. To color it: **region → vertex**, **shared border → edge**, then color the graph.
- 🔑 **Four-Color Theorem:** every map can be colored with **at most 4 colors**. (Regions touching at a single corner point are not neighbors.)
- **Scheduling:** two committees **can't meet at the same time** if they **share a member**. Committee → vertex; common member → edge; color → **time slot**. Same color = same slot is OK only if they share no member.

**✍️ Example (mine):** C1 and C2 share a member, C2 and C3 share, C1 and C3 share, C3 and C4 share.
- C1, C2, C3 form a triangle → they need **3 different slots**. C4 only clashes with C3, so it can reuse C1's slot.
- ✅ **Minimum 3 time slots** (χ = 3): Slot 1 = C1 and C4, Slot 2 = C2, Slot 3 = C3.

### 9.8 Path, Cycle, Subgraph, Connected
| Term | Meaning | Slide example |
|---|---|---|
| **Path** | Sequence of **distinct** vertices where consecutive ones are adjacent | (a, d, c, b, e) is a path; (a, b, e, d, c, b, e, d) is **not** (repeats) → it's a **walk** |
| **Cycle** | A **closed** path (ends where it started) | (a, d, c, b, e, a) |
| **Subgraph** H of G | V(H) ⊆ V(G), E(H) ⊆ E(G), with the same endpoints | Any piece cut out of G |
| **Connected** | There is a path between **every** two vertices | |
| **Disconnected** | Some pair has **no** path | |

---

## UNIT 10 — PROPERTIES OF GRAPHS, ROUTES, EULER

### 10.1 Kinds of Graphs
| Kind | Meaning |
|---|---|
| **Simple** | No loops, at most **one** edge between any two vertices |
| **Subgraph** | Made from a **subset** of the vertices and edges of another graph |
| **Connected** (undirected) | You can travel from every vertex to every other vertex along edges |
| **Strongly connected** (directed) | You can travel from every vertex to every other **following the arrows** |
| **Complete graph Kn** | Simple, and **every vertex is joined to every other**. K4 = 4 vertices, every pair joined (**6 edges**; in general n(n − 1)/2) |
| **Weighted graph** | Each edge has a **number** (cost, time, distance). Edge lengths in the drawing are **not** to scale |

> ⚠️ A directed graph where A → B exists but no route goes from B back to A is **not** strongly connected.

### 10.2 Weighted Adjacency Table
![Weighted graph with vertices A to E](ge4-finals/weighted-graph.svg)

|   | A | B | C | D | E |
|---|---|---|---|---|---|
| **A** | — | 5 | — | — | 2 |
| **B** | 5 | — | 3 | — | 3 |
| **C** | — | 3 | — | 2 | — |
| **D** | — | — | 2 | — | 1 |
| **E** | 2 | 3 | — | 1 | — |

- "—" = **not adjacent**.
- **Undirected** graph → the table is **symmetric** about the leading diagonal (row A col B = row B col A).
- **Directed** graph → read **From (row) → To (column)**; the table is **not necessarily symmetric**. Slide example: B→A 4, B→C 5, C→B 3, C→D 6, D→A 3, D→B 5 (row A is all "—", since no arrow leaves A).

### 10.3 Adjacency Matrix
- **Idea:** a grid of **0s and 1s**: entry (row, column) = **number of 1-step routes** from the **row** vertex to the **column** vertex.

![Directed road graph used for the adjacency matrix](ge4-finals/adjacency-digraph.svg)

Roads: A⇄B, A→E, B→C, B→D, B⇄E, C→D, E→D.

| Start ↓ / Finish → | A | B | C | D | E |
|---|---|---|---|---|---|
| **A** | 0 | 1 | 0 | 0 | 1 |
| **B** | 1 | 0 | 1 | 1 | 1 |
| **C** | 0 | 0 | 0 | 1 | 0 |
| **D** | 0 | 0 | 0 | 0 | 0 |
| **E** | 0 | 1 | 0 | 1 | 0 |

- One 1-step route B → D → write **1**. No 1-step route C → E → write **0**.
- Row D is all 0 → you can't leave D (all its roads come in).

### 10.4 Routes: Walk, Trail, Path, Circuit, Cycle
| Route | Rule (each one adds a restriction) |
|---|---|
| **Walk** | Any sequence of vertices where each next one is **adjacent** |
| **Trail** | A walk with **no repeated edge** |
| **Path** | A walk with **no repeated edge AND no repeated vertex** |
| **Circuit** | A trail that **starts and ends at the same vertex** |
| **Cycle** | A circuit with **no repeated vertex** (except start = end) |

- **Length** of a route = **number of edges traversed** ("traversed" = travelled along).

![Graph with vertices A to E used for the route examples](ge4-finals/routes-graph.svg)

**Slide examples** (edges AB, AC, AE, BC, BD, BE, CD, DE):
- A → C → E: **not a walk** (no edge C–E).
- D → C → B → C: walk, **not a trail** (edge BC repeated).
- E → B → A → C → B: **trail** (no repeated edge), **not a path** (B repeated). Length **4**.
- A → C → D and C → B → E → A: **paths**.
- E → B → A → C → B → D → E: **circuit**, not a cycle (B repeated).
- A → B → C → A: **cycle**.

### 10.5 Eulerian Graphs (every EDGE exactly once)
- **Eulerian circuit:** traverses **every edge exactly once** and **returns to the start**.
- **Eulerian trail:** every edge exactly once, but **starts and ends at different vertices**.
- A graph is **Eulerian** if it has an Eulerian circuit; **semi-Eulerian** if it has an Eulerian trail but no circuit.
- Real life: a pamphlet deliverer who must walk **every street** once.

### 10.6 🔑 The Degree Test (fast way)
| Odd-degree vertices (connected graph) | Result |
|---|---|
| **0** | **Eulerian** (circuit exists; start anywhere) |
| **Exactly 2** | **Semi-Eulerian** (trail **starts at one odd vertex, ends at the other**) |
| **More than 2** | Neither |

> "If a connected graph contains **any** vertices of odd degree, it is **not Eulerian**."

**Slide example:** edges A–B, B–C, C–D, B–D, B–E, E–D.

![Degrees of each vertex before and after adding edge A–D](ge4-finals/euler-example.svg)

- **a.** Degrees: A 1, B 4, C 2, D 3, E 2. **Exactly two odd (A and D)** → ✅ **semi-Eulerian**.
- **b.** Start/end at the odd vertices: ✅ **A → B → C → D → B → E → D**
- **c.** Add edge **A–D** → all degrees even → **Eulerian**. Circuit: ✅ **A → B → C → D → B → E → D → A**

### 10.7 Euler vs Hamilton (don't mix them up)
![Euler trail uses every edge once; Hamilton cycle visits every vertex once](ge4-finals/euler-vs-hamilton.svg)

| | Must use… | Exactly once? |
|---|---|---|
| **Euler** trail / circuit | every **EDGE** | each edge once (vertices may repeat) |
| **Hamilton** path / cycle | every **VERTEX** | each vertex once (edges may be skipped) |

> 🔑 **E**uler = **E**dges. **H**amilton = **H**ouses you visit (vertices).

### 10.8 ✍️ The Paris Problem (slide 3, my solution)
Roads: Arc–Hotel, Hotel–Sacré Cœur, Arc–Opéra, Arc–Louvre, Arc–Eiffel, Hotel–Eiffel, Sacré Cœur–Opéra, Opéra–Louvre, Opéra–Orsay, Eiffel–Invalides, Invalides–Orsay, Orsay–Louvre, Orsay–Notre-Dame, Louvre–Notre-Dame (14 roads; crossing lines with a gap are overpasses, not junctions).

| Place | Arc | Hotel | Sacré Cœur | Opéra | Louvre | Eiffel | Invalides | Orsay | Notre-Dame |
|---|---|---|---|---|---|---|---|---|---|
| Degree | 4 | **3** | 2 | 4 | 4 | **3** | 2 | 4 | 2 |

- **a. Evan (visit each landmark once, back to the hotel) = a Hamilton cycle.** ✅ Hotel → Sacré Cœur → Opéra → Louvre → Notre-Dame → Orsay → Invalides → Eiffel → Arc → Hotel.
- **b(i). Heidi (every road once, back to the hotel) = an Euler circuit.** ✅ **Not possible**: Hotel and Eiffel have **odd** degree.
- **b(ii). Every road once, hotel → Eiffel = an Euler trail.** ✅ **Yes**, because the only 2 odd vertices are exactly the start and the end. One route: Hotel → Sacré Cœur → Opéra → Orsay → Notre-Dame → Louvre → Opéra → Arc → Louvre → Orsay → Invalides → Eiffel → Arc → Hotel → Eiffel.

---

## UNIT 11 — LINEAR EQUATIONS AND FUNCTIONS

### 11.1 The Idea
- A **linear equation** in two variables can be written **ax + by = c** (a, b, c constants). Its graph is a **straight line**.
- **Every point on the line is a solution**, and **every solution is on the line**.
- **Slope-intercept form:** **y = mx + b** → **m = slope** (rise ÷ run, how steep), **b = y-intercept** (where the line crosses the y-axis).

![Slope and y-intercept of y = 2x + 1](ge4-finals/slope-intercept.svg)

### 11.2 How to Graph (3 steps)
1. **Solve for y** (get y = mx + b).
2. **Pick 3 x-values** (like 1, 0, −1) and compute y → ordered pairs.
3. **Plot and connect** with a straight line.

**Is it a function? → Vertical line test:** if **no vertical line** hits the graph **more than once**, it's a function.

### 11.3 Slide Examples
**Example 1: 15x + 3y = 9**
- Step 1: 3y = −15x + 9 → divide by 3 → **y = −5x + 3**
- Step 2: x = 1 → y = **−2**; x = 0 → y = **3**; x = −1 → y = **8** → (1, −2), (0, 3), (−1, 8)
- Step 3: plot, connect. ✅ **Function** (slope −5, y-intercept 3).

**Example 1C: x = −2** → every point has x = −2 → a **vertical line**. ✅ **NOT a function** (a vertical line hits it everywhere).

**Example 1D: y = 8** → a **horizontal line**. ✅ **Function**.

![y = −5x + 3 and y = 8 are functions; x = −2 is not](ge4-finals/linear-functions.svg)

**Partner Share 1a: y = 4x** → (1, 4), (0, 0), (−1, −4). ✅ **Function**.

**Partner Share 1b: y + x = 7** → y = −x + 7 → (1, 6), (0, 7), (−1, 8). ✅ **Function**.

**Check It Out 1c: x = ½** → vertical line. ✅ **NOT a function**.

> 🔑 **Every non-vertical line is a function. Only "x = number" (vertical) fails.**

---

## UNIT 12 — LINEAR INEQUALITIES

### 12.1 The Idea
- A **linear inequality** is a linear equation with the **=** replaced by **<, >, ≤ or ≥** (e.g. ax + by > c).
- A **solution** is any ordered pair that makes it **true**.
- Its graph is a **half-plane**: the whole region on one side of the **boundary line** (the graph of the related equation).

### 12.2 Is the Point a Solution? (substitute and check)
| Point; inequality | Substitute | True? |
|---|---|---|
| (−2, 4); y < 2x + 1 | 4 < 2(−2) + 1 → 4 < −3 | ❌ not a solution |
| (3, 1); y > x − 4 | 1 > 3 − 4 → 1 > −1 | ✅ solution |
| (4, 5); y < x + 1 | 5 < 4 + 1 → 5 < 5 | ❌ not a solution (5 is not *less* than 5) |
| (1, 1); y > x − 7 | 1 > 1 − 7 → 1 > −6 | ✅ solution |

### 12.3 Graphing in 3 Steps
| Step | Do this |
|---|---|
| **1** | **Solve for y** (y = mx + b form) |
| **2** | Draw the boundary line: **solid** for **≤ or ≥** (points on the line count); **dashed** for **< or >** (points on the line don't count) |
| **3** | Shade **above** for **y > or y ≥**; shade **below** for **y < or y ≤**. Check with a test point |

![y ≤ 2x − 3 is a solid line shaded below; y < x + 1 is a dashed line shaded below](ge4-finals/inequality-half-planes.svg)

**Slide example 2A: y ≤ 2x − 3**
- Step 1: already solved for y. Step 2: **solid** line y = 2x − 3 (≤). Step 3: **shade below**.
- **Check with (0, 0):** 0 ≤ 2(0) − 3 → 0 ≤ −3 → **false** → the side with (0, 0) is **not** shaded. ✅ Shading is correct.

**From the LP slides:**
- x + y = 3 is just a line; **x + y > 3** → y > −x + 3 → **dashed** line, shade **above**.
- **2x + 3y ≤ 12** → y ≤ −⅔x + 4 → **solid** line, shade **below** (through (0, 4) and (6, 0)).

> 🔑 **Test point tip:** (0, 0) is the easiest test point **if it's not on the line**. It checks the **shading** only, not whether the line should be solid or dashed.
> ⚠️ When solving for y, if you **multiply or divide by a negative**, **flip the sign**: −y > 2x → y < −2x.

---

## UNIT 13 — LINEAR PROGRAMMING (GRAPHICAL / CORNER-POINT METHOD)

### 13.1 The Idea
- **Linear programming (LP)** finds the **best** (maximum profit or minimum cost) way to use **limited resources**. It was invented in the **1940s by George Dantzig** for military planning in **World War II** (distributing men, weapons, and supplies).
- "Programming" here means **making a plan**, not coding.

| Term | Meaning | Example |
|---|---|---|
| **Linear equation** | ax + by = c (graph is a line) | 240x + 160y = z |
| **Linear inequality** | = replaced by <, >, ≤, ≥ | 6x + 5y ≤ 40 |
| **Optimization** | **Maximizing or minimizing** a quantity | maximize profit |
| **Objective function** | The function that describes what you maximize/minimize (e.g. profit) | z = 240x + 160y |
| **Constraints** | The **restrictions** (written as inequalities) | 6x + 5y ≤ 40, x ≥ 0, y ≥ 0 |
| **Feasible region** | Where **all** constraints are true at once | the shaded polygon |
| **Corner principle** | The **max and min** of the objective function occur at the **corner points** of the feasible region (**if the region is bounded**) | test only the corners |

### 13.2 The 5 Steps (from the slides)
1. **List the independent variables** (what the problem asks for: let x = …, y = …).
2. **List the constraints** as linear inequalities (a table helps). "No more than / at most" → **≤**; "at least" → **≥**; counts can't be negative → **x ≥ 0, y ≥ 0**.
3. **Write the objective function** (z = profit per x · x + profit per y · y).
4. **Graph the feasible region.** Use intercepts (x = 0 → y; y = 0 → x); shade the side that satisfies each inequality.
5. **Find all corner points and their z-values.** Where two lines cross, solve them together (elimination). Pick the **largest z (max)** or **smallest z (min)**.

### 13.3 📌 Slide Example 1: The Craftsman
A craftsman makes **coffee tables** (6 hours labor, ₱200 materials, ₱240 profit) and **end tables** (5 hours, ₱100, ₱160 profit). He works **no more than 40 hours** and spends **no more than ₱1,000** a week. How many of each to **maximize weekly profit**?

**Step 1:** x = number of coffee tables, y = number of end tables (per week).

**Step 2:**
| | Hours | Cost | Profit |
|---|---|---|---|
| Coffee table (x) | 6 | ₱200 | ₱240 |
| End table (y) | 5 | ₱100 | ₱160 |
| Limit per week | ≤ 40 | ≤ ₱1,000 | z |

Constraints: **6x + 5y ≤ 40**, **200x + 100y ≤ 1,000**, **x ≥ 0**, **y ≥ 0**

**Step 3:** **z = 240x + 160y**

**Step 4:** intercepts: 6x + 5y = 40 → (0, 8) and (6.67, 0); 200x + 100y = 1,000 → (0, 10) and (5, 0). Stay under **both** lines → use **(0, 8)** and **(5, 0)**.

Crossing point: 200x + 100y = 1,000 → **y = 10 − 2x**. Substitute: 6x + 5(10 − 2x) = 40 → 6x + 50 − 10x = 40 → −4x = −10 → **x = 2.5**, y = 10 − 5 = **5** → **(2.5, 5)**

![Craftsman feasible region with corners (0,0), (5,0), (2.5,5), (0,8)](ge4-finals/lp-craftsman.svg)

**Step 5:**
| Corner | z = 240x + 160y |
|---|---|
| (0, 0) | 0 |
| (5, 0) | 1,200 |
| (0, 8) | 1,280 |
| **(2.5, 5)** | 600 + 800 = **1,400** ← max |

✅ **Make 2.5 coffee tables and 5 end tables per week → max profit ₱1,400.** (The slides say a non-whole answer is fine here; the goal is the maximum.)

### 13.4 📌 Slide Example 3: The Vegetable Farmer
A farmer ships **at most 900 baskets** a day: **at least 550 baskets of lettuce** and **at most 200 baskets of celery**. Profit: **₱200/lettuce**, **₱225/celery**. Maximize profit.

**Step 1:** x = baskets of lettuce, y = baskets of celery.

**Step 2:** **x ≥ 550**, **x ≤ 900**, **y ≤ 200**, **y ≥ 0**, **x + y ≤ 900** (the slide also lists x + y ≥ 0, which is automatic).
- No need for x ≥ 0: x ≥ 550 already covers it. But y ≥ 0 **is** needed, since y ≤ 200 alone allows negatives.

**Step 3:** **z = 200x + 225y**

**Step 4:** corners: (550, 0), (900, 0), (550, 200), and where y = 200 meets x + y = 900 → x = **700** → (700, 200).

![Vegetable farmer feasible region with corners (550,0), (900,0), (700,200), (550,200)](ge4-finals/lp-vegetable.svg)

**Step 5:**
| Corner | z = 200x + 225y |
|---|---|
| (550, 0) | 110,000 |
| (900, 0) | 180,000 |
| (550, 200) | 110,000 + 45,000 = 155,000 |
| **(700, 200)** | 140,000 + 45,000 = **185,000** ← max |

✅ **Ship 700 baskets of lettuce and 200 of celery → max profit ₱185,000.**

### 13.5 📌 Worked Example (exam style)
**Maximize P = 4x + 2y** subject to x ≥ 0, y ≥ 0, **x + y ≤ 5**, **x − y ≤ 1**.

| Line | x = 0 | y = 0 |
|---|---|---|
| x + y = 5 | (0, 5) | (5, 0) |
| x − y = 1 | (0, −1) | (1, 0) |

- Test (0, 0): 0 ≤ 5 ✔ and 0 ≤ 1 ✔ → the region contains the origin.
- Crossing: add the equations → 2x = 6 → **x = 3**, y = **2** → **(3, 2)**

![Feasible region with corners (0,0), (1,0), (3,2), (0,5)](ge4-finals/lp-example1.svg)

| Corner | P = 4x + 2y |
|---|---|
| (0, 0) | 0 |
| (1, 0) | 4 |
| **(3, 2)** | **16** ← max |
| (0, 5) | 10 |

✅ **Max P = 16 at (3, 2).**
> ⚠️ (5, 0) is **not** a corner: 5 − 0 = 5 > 1 breaks x − y ≤ 1. Check every point against **every** constraint.

### 13.6 More Practice (solved)
**A. Maximize P = 4x + 3y**; x, y ≥ 0; 2x + y ≤ 12; x + y ≤ 7.
- Use the smaller intercepts: **(6, 0)** and **(0, 7)**. Crossing: subtract → x = 5, y = 2 → **(5, 2)**.
- Corners: (0,0) → 0 · (6,0) → 24 · **(5,2) → 26** · (0,7) → 21 → ✅ **Max 26 at (5, 2)**
- (7, 0) and (0, 12) are intercepts but not feasible.

**B. Maximize P = 3x + 2y**; x, y ≥ 0; x + y ≤ 4; x + 3y ≤ 6.
- Crossing: subtract → 2y = 2 → y = 1, x = 3 → (3, 1).
- Corners: (0,0) → 0 · **(4,0) → 12** · (3,1) → 11 · (0,2) → 4 → ✅ **Max 12 at (4, 0)** (the max isn't always at the crossing point!)

**C. Maximize P = 5x + 4y**; x, y ≥ 0; 2x + y ≤ 8; x + 2y ≤ 10.
- Crossing: double the 1st → 4x + 2y = 16; subtract x + 2y = 10 → 3x = 6 → x = 2, y = 4 → (2, 4).
- Corners: (0,0) → 0 · (4,0) → 20 · **(2,4) → 26** · (0,5) → 20 → ✅ **Max 26 at (2, 4)**

**Minimizing:** same steps, pick the **smallest** value. For 13.5, min P = **0 at (0, 0)**.

---

## ⚠️ EXAM TRAPS / EASY-TO-CONFUSE
| Confusing pair | How to tell them apart |
|---|---|
| Universe vs population | Universe = the **units** (people, farms). Population = the **values** of a variable (or all members of the group) |
| Descriptive vs inferential | Describe the group you have vs **predict** the bigger population |
| Parameter vs statistic | **P**arameter = **P**opulation · **S**tatistic = **S**ample |
| Primary vs secondary data | Collected yourself (survey, interview) vs already recorded (reports, periodicals) |
| Independent vs dependent | Researcher **controls** it vs it is **measured / influenced** |
| Discrete vs continuous | **Counted** vs **measured** |
| Ordinal vs nominal | Ordinal has **order**. Nominal is **labels only** |
| Interval vs ratio | Ratio has a **true zero**. °C is interval, kg is ratio |
| Mean vs median with outliers | Mean is **pulled** by extreme values; median is **not** |
| Mean with open-ended class | **Can't** compute the mean; the median still works |
| Median of even n | **Average the two middle** values (after sorting!) |
| Bimodal vs no mode | Two values tie for most frequent vs **nothing repeats** |
| Weighted mean | Divide by **Σw**, not by the number of categories |
| Number of classes | k = 1 + 3.322 log N; class size c = range / k |
| Class size | Difference of consecutive **lower limits** (3 for 27–29, 30–32), not UL − LL |
| Class boundary vs limit | Boundary = limit **± 0.5** |
| <cf in a highest-first table | **Always count from the LOWEST class** |
| d1 and d2 | d1 = modal f − f of the class **before**; d2 = modal f − f of the class **after** |
| Clique vs independent set | **All** pairs adjacent vs **no** pairs adjacent |
| Complement | Same vertices; edges **in G′ ⇔ not in G** |
| Even vs odd cycle coloring | Even cycle **2**, odd cycle **3**, Kn **n** |
| Loop vs cycle | Loop = **one edge** back to the same vertex; cycle = **closed path** |
| Walk / trail / path | Walk: anything adjacent · Trail: no repeated **edge** · Path: no repeated edge **or vertex** |
| Circuit vs cycle | Circuit = closed **trail** (vertices may repeat) · Cycle = closed, **no repeated vertex** |
| Eulerian vs semi-Eulerian | **0** odd vertices vs **exactly 2** odd vertices (trail goes odd → odd) |
| Euler vs Hamilton | Every **edge** once vs every **vertex** once |
| Adjacency matrix | **Row = start**, column = finish. Undirected → symmetric |
| Vertical vs horizontal line | x = a (vertical) is **NOT** a function; y = b (horizontal) **is** |
| Solid vs dashed boundary | **≤ / ≥ solid**; **< / > dashed** |
| Shade above vs below | **y > / y ≥ above**; **y < / y ≤ below** (after solving for y) |
| "At most" vs "at least" | At most / no more than → **≤** · At least → **≥** |
| LP intercepts vs corners | An intercept is a corner only if it satisfies **every** constraint |


---

## 📝 PRACTICE QUIZ

```quiz
Q: The whole group of people or things you want to study is called the:
* Population
- Sample
- Parameter
- Statistic

Q: A number that describes a SAMPLE is called a:
* Statistic
- Parameter
- Population
- Variable
> Parameter goes with Population; Statistic goes with Sample.

Q: "The average allowance of ALL 3,000 students in the school is ₱150." The ₱150 is a:
* Parameter
- Statistic
- Sample
- Nominal value
> It describes the whole population, so it is a parameter.

Q: A researcher surveys 100 out of 3,000 students. The 100 students are the:
* Sample
- Population
- Parameter
- Statistic

Q: Which level of measurement has values with a specific order but unequal gaps?
* Ordinal
- Nominal
- Interval
- Ratio

Q: Blood type (A, B, AB, O) is measured at what level?
* Nominal
- Ordinal
- Interval
- Ratio
> Labels only, no order.

Q: Temperature in degrees Celsius is measured at what level?
* Interval
- Ratio
- Ordinal
- Nominal
> Equal gaps, but 0 °C does not mean "no temperature."

Q: Weight in kilograms is measured at what level?
* Ratio
- Interval
- Ordinal
- Nominal
> 0 kg means no weight at all, so it has a true zero.

Q: A customer rates service as poor, fair, good, or excellent. This is:
* Ordinal
- Nominal
- Interval
- Ratio

Q: A basketball player's jersey number is measured at what level?
* Nominal
- Ordinal
- Interval
- Ratio
> It is a number, but only a label.

Q: Which level is the ONLY one with a true zero?
* Ratio
- Interval
- Ordinal
- Nominal

Q: A shoe store wants to know which shoe size to stock the most. Which measure should it use?
* Mode
- Mean
- Median
- Weighted mean
> The most saleable size is the one that appears most often.

Q: Which measure of central tendency is greatly affected by extreme scores?
* Mean
- Median
- Mode
- None of them
> Every value is added into the mean, so one extreme value pulls it.

Q: What is the mean of 70, 72, 77, 78, 86, 84, 79?
* 78
- 77
- 79
- 78.5
> 546 / 7 = 78.

Q: What is the median of 135, 121, 119, 116, 130, 121, 131?
* 121
- 116
- 130
- 125
> Sorted: 116, 119, 121, 121, 130, 131, 135. The 4th value is 121.

Q: For the data 8, 8, 9, 10, 10, which statement is true?
* The mean equals the median
- The mean is greater than the median
- The mode is 9
- There is no mode
> Mean = 9, median = 9, modes = 8 and 10.

Q: What is the median of 4, 8, 10, 12?
* 9
- 8
- 10
- 8.5
> Even count: (8 + 10) / 2 = 9.

Q: For 5, 7, 7, 9, 12, what are the mean, median, and mode?
* Mean 8, median 7, mode 7
- Mean 7, median 7, mode 7
- Mean 8, median 8, mode 7
- Mean 8, median 7, mode 12

Q: A student has 3 units with a grade of 90, 2 units with 85, and 1 unit with 80. What is the weighted mean?
* 86.67
- 85.00
- 87.50
- 86.00
> 520 / 6 = 86.67. The plain average of 90, 85, 80 is 85, which ignores the units.

Q: A store sold 1,000 items at ₱10, 500 at ₱20, 500 at ₱25, and 100 at ₱30. What is the weighted mean price?
* ₱16.90
- ₱21.25
- ₱17.75
- ₱15.50
> 35,500 / 2,100 = 16.90.

Q: The data set 3, 6, 6, 8, 8, 11 is:
* Bimodal
- Unimodal
- Has no mode
- Multimodal with three modes

Q: Which measure is best for a data set with an extreme outlier?
* Median
- Mean
- Weighted mean
- Range

Q: What is the median of 12, 5, 9, 20, 3?
* 9
- 5
- 12
- 9.8
> Sorted: 3, 5, 9, 12, 20. The middle value is 9. 9.8 is the mean.

Q: What is the class mark of the class 39–41?
* 40
- 39.5
- 41.5
- 3
> (39 + 41) / 2 = 40.

Q: What are the class boundaries of the class 39–41?
* 38.5 – 41.5
- 39 – 41
- 39.5 – 40.5
- 38 – 42
> Subtract 0.5 from the lower limit and add 0.5 to the upper limit.

Q: What is the class size of a table with classes 27–29, 30–32, 33–35, ...?
* 3
- 2
- 2.5
- 30
> 30 − 27 = 3. Using 29 − 27 = 2 is the common mistake.

Q: What is the formula for the mean of grouped data?
* Σfx / N
- Σx / N
- Σf / n
- Σfx / i

Q: In a grouped table, the modal class is the class with the:
* Highest frequency
- Highest class mark
- Highest cumulative frequency
- Middle position

Q: A frequency table is listed from the highest class at the top to the lowest at the bottom. Where do you start counting the less-than cumulative frequency?
* From the lowest class
- From the highest class
- From the middle class
- From the modal class

Q: A grouped frequency table has N = 40 and Σfx = 1,624. What is the mean?
* 40.6
- 40.5
- 40.38
- 41.6
> 1,624 / 40 = 40.6.

Q: In a grouped frequency table with class size i = 3, the modal class 39–41 has f = 8. The class below it (36–38) has f = 4 and the class above it (42–44) has f = 6. What is the mode?
* 40.5
- 40.0
- 40.6
- 41.0
> 38.5 + (4 / 6)(3) = 40.5.

Q: In a grouped frequency table with N = 40 and i = 3, the median class is 39–41 with f = 8, and the <cf just before it is 15. What is the median?
* 40.38
- 40.50
- 40.60
- 39.88
> 38.5 + ((20 − 15) / 8)(3) = 40.375.

Q: A frequency table has these classes and frequencies: 10–14: 2, 15–19: 5, 20–24: 8, 25–29: 4, 30–34: 1. What is the mean?
* 21.25
- 22.00
- 21.38
- 20.00
> Σfx = 425, N = 20, so 425 / 20 = 21.25.

Q: A frequency table has these classes and frequencies: 10–14: 2, 15–19: 5, 20–24: 8, 25–29: 4, 30–34: 1. What is the median?
* 21.38
- 21.25
- 22.00
- 21.64
> 19.5 + ((10 − 7) / 8)(5) = 21.375.

Q: A frequency table has these classes and frequencies: 10–14: 2, 15–19: 5, 20–24: 8, 25–29: 4, 30–34: 1. Which is the modal class, and about what is the mode?
* 20–24, about 21.64
- 20–24, exactly 22
- 15–19, about 18.5
- 25–29, about 26.2
> 19.5 + (3 / 7)(5) ≈ 21.64.

Q: In graph theory, a graph is defined as a triple consisting of:
* A vertex set, an edge set, and a relation linking each edge to a pair of vertices
- A vertex set, a color set, and a region set
- An x-axis, a y-axis, and plotted points
- A set of numbers, an operation, and an identity

Q: An edge whose two endpoints are the same vertex is called a:
* Loop
- Multiple edge
- Cycle
- Path

Q: A simple graph is a graph with:
* No loops and no multiple edges
- No edges at all
- Exactly one cycle
- All vertices adjacent to each other

Q: A graph whose vertex set and edge set are both empty is called a:
* Null graph
- Complete graph
- Disconnected graph
- Infinite graph

Q: A graph has 6 edges. What is the sum of the degrees of all its vertices?
* 12
- 6
- 3
- 36
> Handshake theorem: sum of degrees = 2 × edges.

Q: A list of distinct vertices in which consecutive vertices are adjacent is called a:
* Path
- Clique
- Loop
- Map

Q: A graph is connected if:
* There is a path between any two vertices
- Every vertex has a loop
- Every pair of vertices is adjacent
- It has no edges

Q: A set of vertices that are pairwise adjacent is called a:
* Clique
- Independent set
- Null graph
- Cycle

Q: A set of vertices where no two are adjacent is called a(n):
* Independent set
- Clique
- Path
- Complete graph

Q: What is the chromatic number of the complete graph K5?
* 5
- 4
- 3
- 2
> In K_n every vertex touches every other, so it needs n colors.

Q: What is the chromatic number of a cycle with 6 vertices (C6)?
* 2
- 3
- 6
- 4
> Even cycles alternate two colors.

Q: What is the chromatic number of a cycle with 5 vertices (C5)?
* 3
- 2
- 5
- 4
> Odd cycles need a third color.

Q: According to the Four-Color Theorem, what is the most number of colors needed to color any map?
* 4
- 3
- 5
- It depends on the number of regions

Q: In linear programming, the function you want to maximize or minimize is called the:
* Objective function
- Constraint
- Feasible region
- Corner point

Q: The region on the graph where all constraints are satisfied at the same time is the:
* Feasible region
- Objective region
- Null region
- Infinite region

Q: According to the corner-point method, the maximum or minimum value is found at:
* A corner point of the feasible region
- The center of the feasible region
- Any point outside the feasible region
- The origin only

Q: What are the intercepts of the line 2x + y = 12?
* (6, 0) and (0, 12)
- (12, 0) and (0, 6)
- (2, 0) and (0, 1)
- (6, 0) and (0, 6)
> Set y = 0: x = 6. Set x = 0: y = 12.

Q: Where do the lines x + y = 5 and x − y = 1 intersect?
* (3, 2)
- (2, 3)
- (5, 1)
- (4, 1)
> Add them: 2x = 6, so x = 3 and y = 2.

Q: Maximize P = 4x + 2y subject to x, y ≥ 0, x + y ≤ 5, x − y ≤ 1. What is the maximum?
* 16 at (3, 2)
- 20 at (5, 0)
- 10 at (0, 5)
- 4 at (1, 0)
> (5, 0) is not feasible because 5 − 0 > 1.

Q: Maximize P = 4x + 3y subject to x, y ≥ 0, 2x + y ≤ 12, x + y ≤ 7. What is the maximum?
* 26 at (5, 2)
- 28 at (7, 0)
- 24 at (6, 0)
- 21 at (0, 7)
> (7, 0) breaks 2x + y ≤ 12.

Q: Maximize P = 3x + 2y subject to x, y ≥ 0, x + y ≤ 4, x + 3y ≤ 6. What is the maximum?
* 12 at (4, 0)
- 11 at (3, 1)
- 18 at (6, 0)
- 8 at (0, 4)
> Corners: (0,0)=0, (4,0)=12, (3,1)=11, (0,2)=4.

Q: Maximize P = 5x + 4y subject to x, y ≥ 0, 2x + y ≤ 8, x + 2y ≤ 10. What is the maximum?
* 26 at (2, 4)
- 20 at (4, 0)
- 20 at (0, 5)
- 40 at (0, 10)
> The lines cross at (2, 4): 5(2) + 4(4) = 26.

Q: Which point is NOT in the feasible region of x, y ≥ 0, x + y ≤ 5, x − y ≤ 1?
* (4, 1)
- (3, 2)
- (1, 0)
- (0, 5)
> 4 − 1 = 3, which is greater than 1.

Q: For P = 4x + 2y with corners (0,0), (1,0), (3,2), (0,5), what is the MINIMUM value?
* 0 at (0, 0)
- 4 at (1, 0)
- 10 at (0, 5)
- 16 at (3, 2)

Q: Jabez's scores are 70, 72, 77, 78, 86, 84, 79 (mean = 78). If the lowest score is replaced with 20 and the highest with 100, which choice is closest to the new mean?
* 73.86
- 78.00
- 77.91
- 74.70
> Strictly replacing 70 and 86 gives 72.86, which is not a choice. 73.86 is closest and matches 517 / 7. The extreme low score drags the mean down.

Q: A survey of 200 voters finds that 58% support a candidate. The 58% is a:
* Statistic
- Parameter
- Population
- Nominal value

Q: What is the median of 6, 2, 9, 4?
* 5
- 4
- 5.25
- 6.5
> Sorted: 2, 4, 6, 9. (4 + 6) / 2 = 5. 5.25 is the mean.

Q: In graph theory, two vertices joined by an edge are called:
* Adjacent
- Independent
- Isolated
- Parallel

Q: A graph has vertices with degrees 3, 3, 2, 2, 2. How many edges does it have?
* 6
- 12
- 5
- 10
> Sum of degrees = 12, and 12 / 2 = 6.

Q: What is the chromatic number of a triangle (K3)?
* 3
- 2
- 4
- 1

Q: In graph theory, a map is a partition of the plane into:
* Connected regions
- Vertices
- Straight lines
- Equal squares

Q: Maximize P = 2x + 5y subject to x, y ≥ 0, x + y ≤ 6, y ≤ 4. What is the maximum?
* 24 at (2, 4)
- 20 at (0, 4)
- 12 at (6, 0)
- 30 at (0, 6)
> Corners: (0,0)=0, (6,0)=12, (2,4)=24, (0,4)=20. (0, 6) breaks y ≤ 4.

Q: The set of units or entities from which the data are obtained is called the:
* Universe
- Variable
- Constant
- Parameter
> E.g., the set of all students in the class you surveyed.

Q: A characteristic that is observable or measurable in every unit of the universe is a:
* Variable
- Constant
- Sample
- Universe

Q: In a class where every student is 15 years old, "age in years" is a:
* Constant
- Variable
- Parameter
- Sample
> A variable that can take only one value is a constant.

Q: Which type of statistics uses a sample to predict what the whole population is like?
* Inferential statistics
- Descriptive statistics
- Primary statistics
- Categorical statistics

Q: Data taken from government reports and business periodicals are:
* Secondary data
- Primary data
- Qualitative data
- Constant data
> Primary data come from the original source (survey, interview, experiment).

Q: In an experiment, the variable controlled by the researcher is the:
* Independent variable
- Dependent variable
- Constant
- Parameter

Q: The number of patients in a hospital is what kind of variable?
* Quantitative, discrete
- Quantitative, continuous
- Qualitative, nominal
- Qualitative, ordinal
> It is counted, so it is discrete.

Q: The exact height of a survey respondent is what kind of variable?
* Quantitative, continuous
- Quantitative, discrete
- Qualitative, nominal
- Qualitative, ordinal
> It is measured, so it is continuous.

Q: Qualitative data answer the question:
* "What kind?"
- "How much?"
- "How many?"
- "How long?"

Q: Twenty applicants are rated: 7 High, 8 Average, 5 Low. What percent are rated Average?
* 40%
- 35%
- 25%
- 8%
> 8 / 20 × 100% = 40%.

Q: Using k = 1 + 3.322 log N, about how many classes should a grouped frequency table for N = 50 values have?
* 7
- 5
- 6
- 50
> 1 + 3.322(1.699) = 6.64, rounded up to 7.

Q: Presenting data in paragraph form is the:
* Textual method
- Tabular method
- Graphical method
- Categorical method

Q: The ages of 9 employees are 53, 45, 59, 48, 54, 46, 51, 58, 55. What is the median?
* 53
- 52.11
- 54
- 51
> Sorted: 45, 46, 48, 51, 53, 54, 55, 58, 59. The 5th value is 53.

Q: The daily rates of 8 employees are 550, 420, 560, 500, 700, 670, 860, 480. What is the median?
* 555
- 550
- 560
- 592.50
> Sorted, the 4th and 5th values are 550 and 560. (550 + 560) / 2 = 555. 592.50 is the mean.

Q: Which measure of central tendency CANNOT be computed for a frequency distribution with an open-ended class?
* Mean
- Median
- Mode
- All of them can
> The mean needs every value; an open-ended class has no class mark.

Q: The data 20, 18, 19, 25, 20, 21, 20, 25, 30, 29, 28, 29, 25, 25, 27, 26, 22, 20 has what mode?
* 20 and 25 (bimodal)
- 25 only
- 20 only
- No mode
> 20 and 25 each appear 4 times.

Q: A department has 18 instructors earning ₱30,500, 12 earning ₱33,700, 7 earning ₱38,600, and 3 earning ₱45,000. What is the weighted mean salary?
* ₱33,965
- ₱36,950
- ₱34,450
- ₱33,700
> 1,358,600 / 40 = 33,965. ₱36,950 is the plain average of the four salaries.

Q: In the SJS table (N = 50, i = 9), the median class is 45–53 with f = 14, and the <cf before it is 17. What is the median?
* 49.64
- 49.18
- 50.13
- 44.50
> 44.5 + ((25 − 17) / 14)(9) = 49.64.

Q: In the SJS table (i = 9), the modal class 45–53 has f = 14, the class before has f = 9, and the class after has f = 11. What is the mode?
* 50.13
- 49.64
- 49.18
- 49.00
> 44.5 + (5 / 8)(9) = 50.13.

Q: In the Königsberg bridge graph, the vertices have degrees 5, 3, 3, 3. Can you cross every bridge exactly once and return home?
* No, because the vertices have odd degree
- Yes, because the graph is connected
- Yes, because there are 7 edges
- No, because the graph has a loop
> An Eulerian circuit needs every vertex to have even degree.

Q: The complement G′ of a simple graph G has:
* The same vertices, and exactly the edges that are NOT in G
- The same edges, but no vertices
- Only the vertices with odd degree
- All the edges of G plus one more

Q: A graph whose vertices can be split into two independent sets, with every edge going between the sets, is called:
* Bipartite
- Complete
- Null
- Weighted

Q: Committees that share a member cannot meet at the same time. In the graph model, the colors stand for:
* Time slots
- Committee members
- Committees
- Common members
> Committee = vertex, common member = edge, color = time slot.

Q: A walk in which no edge is repeated is called a:
* Trail
- Path
- Cycle
- Loop

Q: A walk in which no edge AND no vertex is repeated is called a:
* Path
- Trail
- Circuit
- Walk only

Q: A trail that starts and finishes at the same vertex is a:
* Circuit
- Path
- Bipartite graph
- Subgraph
> A cycle is a circuit with no repeated vertex.

Q: The length of a route is the:
* Number of edges traversed
- Number of vertices in the graph
- Sum of the degrees
- Number of odd vertices
> E → B → A → C → B has length 4.

Q: A directed graph in which you can travel from every vertex to every other vertex following the arrows is:
* Strongly connected
- Disconnected
- Complete
- Bipartite

Q: The complete graph K4 has how many edges?
* 6
- 4
- 8
- 12
> 4(3) / 2 = 6.

Q: For an UNDIRECTED weighted graph, the weighted adjacency table is:
* Symmetric about the leading diagonal
- Always all zeros
- Never symmetric
- Only filled in the first row

Q: In an adjacency matrix, the entry in row B, column D is 1. This means:
* There is one 1-step route from B to D
- There is one 1-step route from D to B
- B and D have degree 1
- B and D are not connected

Q: A connected graph has exactly two vertices of odd degree. It is:
* Semi-Eulerian
- Eulerian
- Neither Eulerian nor semi-Eulerian
- Disconnected
> The Eulerian trail starts at one odd vertex and ends at the other.

Q: A connected graph has NO vertices of odd degree. It is:
* Eulerian
- Semi-Eulerian
- Not Eulerian
- Bipartite
> Every vertex has even degree, so an Eulerian circuit exists.

Q: An Eulerian circuit traverses:
* Every edge exactly once and returns to the start
- Every vertex exactly once and returns to the start
- Every edge at least twice
- Only the edges with the smallest weights

Q: A graph has edges A–B, B–C, C–D, B–D, B–E, E–D. Where must an Eulerian trail start and end?
* At A and D
- At B and E
- At A and C
- It can start anywhere
> A has degree 1 and D has degree 3, the only odd vertices.

Q: Visiting every VERTEX exactly once and returning to the start is a:
* Hamilton cycle
- Euler circuit
- Euler trail
- Walk
> Euler = every edge; Hamilton = every vertex.

Q: Write 15x + 3y = 9 in slope-intercept form.
* y = −5x + 3
- y = 5x + 3
- y = −5x + 9
- y = −15x + 3
> Subtract 15x, then divide everything by 3.

Q: Which equation does NOT represent a function?
* x = −2
- y = 8
- y = 4x
- y = −x + 7
> x = −2 is a vertical line, so a vertical line hits it more than once.

Q: In y = mx + b, the letter b is the:
* y-intercept
- slope
- x-intercept
- constant of variation

Q: What is the slope of y = −x + 7?
* −1
- 7
- 1
- −7

Q: Is (−2, 4) a solution of y < 2x + 1?
* No, because 4 < −3 is false
- Yes, because 4 < 5
- Yes, because −2 < 4
- No, because 4 > 1
> 2(−2) + 1 = −3.

Q: Is (4, 5) a solution of y < x + 1?
* No, because 5 < 5 is false
- Yes, because 5 < 5
- Yes, because 4 < 5
- No, because 5 > 4
> The point is ON the dashed boundary line, so it is not a solution.

Q: When graphing y > 3x − 1, the boundary line is:
* Dashed, and you shade above
- Solid, and you shade above
- Dashed, and you shade below
- Solid, and you shade below

Q: When graphing y ≤ 2x − 3, the boundary line is:
* Solid, and you shade below
- Dashed, and you shade below
- Solid, and you shade above
- Dashed, and you shade above

Q: Testing (0, 0) in y ≤ 2x − 3 gives 0 ≤ −3, which is false. This means:
* The half-plane containing (0, 0) should NOT be shaded
- The half-plane containing (0, 0) should be shaded
- The boundary line should be dashed
- The inequality has no solutions

Q: The region of the coordinate plane described by a linear inequality is called a:
* Half-plane
- Feasible point
- Boundary line
- Quadrant

Q: Who invented linear programming in the 1940s?
* George Dantzig
- Leonhard Euler
- Benoit Mandelbrot
- Edward Thorndike

Q: "No more than 40 hours" becomes which inequality (x coffee tables at 6 hours, y end tables at 5 hours)?
* 6x + 5y ≤ 40
- 6x + 5y ≥ 40
- 6x + 5y < 40
- 5x + 6y ≤ 40

Q: In LP, "at least 550 baskets of lettuce" becomes:
* x ≥ 550
- x ≤ 550
- x > 550
- x + y ≥ 550

Q: The craftsman problem has corners (0, 0), (5, 0), (2.5, 5), (0, 8) and z = 240x + 160y. What is the maximum profit?
* ₱1,400 at (2.5, 5)
- ₱1,280 at (0, 8)
- ₱1,200 at (5, 0)
- ₱2,000 at (5, 5)
> 240(2.5) + 160(5) = 600 + 800 = 1,400.

Q: Where do 6x + 5y = 40 and 200x + 100y = 1,000 intersect?
* (2.5, 5)
- (5, 2.5)
- (5, 0)
- (0, 8)
> From the 2nd: y = 10 − 2x. Then 6x + 50 − 10x = 40, so x = 2.5 and y = 5.

Q: The vegetable farmer maximizes z = 200x + 225y with corners (550, 0), (900, 0), (700, 200), (550, 200). What is the maximum?
* ₱185,000 at (700, 200)
- ₱180,000 at (900, 0)
- ₱155,000 at (550, 200)
- ₱202,500 at (900, 200)
> 200(700) + 225(200) = 140,000 + 45,000. (900, 200) breaks x + y ≤ 900.

Q: According to the corner principle, the max and min of the objective function occur at the corner points when the feasible region is:
* Bounded
- Unbounded
- Empty
- A straight line
```
