# WONG SI IEONG — Data Science Portfolio

**Live site:** <https://wongsiieong.github.io/data-science-portfolio/> · **GitHub:** <https://github.com/wongsiieong>

**Jump to:** [About](#about) · [Skills](#skills) · [Projects](#projects) · [Feedback](#feedback) · [Featured project](#featured) · [Assignment 01](#a1) · [Assignment 02](#a2) · [Team project](#team) · [Reproducibility](#repro) · [Data sources](#sources) · [Contact](#contact)

### Portfolio at a glance

- **Individual work** — an education, salary and working-hours analysis on 385 workers, written as a notebook that runs from a clean kernel, with two figures and a stated limitation.
- **Pair work (Pair 06)** — a London crime-and-house-price study across 32 boroughs, reported as a rank correlation (ρ = 0.47) and then adjusted for earnings (0.24), plus ten lab notebooks and five Dash projects.
- **Team work (Team 05)** — a six-person project on the same London data, where I was scribe and liaison and wrote the interpretation that ties each member's results together.
- **What ties it together** — every claim on this page can be traced to a number printed by a notebook, and every project links to a public repository that can be re-run.

<a id="feedback"></a>

## Feedback and Improvement

Two reviews shaped this page.

**1. Sample composition (commit [`227fca9`](https://github.com/wongsiieong/data-science-portfolio/commit/227fca9)).** A classmate reviewed the first version and said the page described the five education groups in text but did not show how large each group is, so the reader could not see the sample behind the comparison. I added a treemap of the education groups next to the violin plots in the featured project.

**2. Homepage organisation (commit [`350740e`](https://github.com/wongsiieong/data-science-portfolio/commit/350740e)).** A second review of the homepage said that the Assignment 02 lab charts sat inside the London findings without labels, that the four-panel subplot exercise did not help the crime-and-price question, and that the findings reported Spearman results without a chart showing crime against price. I moved the lab charts into a separate module-work block with one-sentence captions naming the axes, removed the four-panel figure, and placed the crime-versus-price scatter beside the findings with a caption that points to the upward slope.

<a id="about"></a>

## About Me
I am a Data Science student at the University of Macau. I am developing skills in Python, data analysis, and visualization, and my projects focus on turning a research question into a clear, reproducible analysis. This portfolio collects work at three levels — individual, pair and team — so that the same habits can be checked across different kinds of collaboration.

<a id="skills"></a>

## Technical Skills
- **Programming**: Python, pandas, numpy, basic SQL
- **Visualization**: matplotlib, seaborn, squarify
- **Tools**: Jupyter Notebook, Anaconda, Git/GitHub
- **Data analysis**: data cleaning, exploratory data analysis, statistical plotting

<a id="projects"></a>

## Projects

| Project | Level | Status |
|---|---|---|
| [Education, Salary and Working Hours](#featured-project-education-salary-and-working-hours-analysis) | Individual analysis | Completed |
| [Assignment 01 analysis notebooks](#assignment-01-analysis-notebooks) | Individual coursework | Completed |
| [Air Quality in Macau — Preliminary Proposal](#assignment-01-preliminary-proposal-air-quality-in-macau) | Individual proposal | Proposal completed |
| [Crime and House Prices in London Boroughs — Pair Proposal](#assignment-02-pair-project-crime-and-house-prices-in-london-boroughs) | Pair (Pair 06) | Completed |
| [Crime and House Prices in London Boroughs — Team Project](#team-project-crime-and-house-prices-in-london-boroughs) | Team (Team 05) | Completed |

<a id="featured"></a>

## Featured Project: Education, Salary and Working Hours Analysis

### Research Question
Does a higher education level correspond to a higher annual salary, and how does education relate to weekly working hours? The analysis compares workers across five education groups, from "No diploma" to "Bachelor's degree or higher".

### Approach
I used pandas to load the course dataset and filter to workers aged under 65. I then summarized each education group by sample size, salary median and mean, and weekly hours median and mean. A treemap shows how the sample is distributed across education groups, and violin plots compare the salary and weekly hours distributions between groups.

### Visualization
![Treemap showing the share of each education group in the sample](images/treemap_education.png)

![Violin plots comparing annual salary and weekly hours by education level](images/violin_salary_hours.png)

### Findings
- Workers with a **Bachelor's degree or higher** have the highest salary distribution: median 61,000 and mean about 89,963 (n = 195).
- The other four groups have salary medians between about 20,400 and 38,000. Salary does not increase monotonically with education, and the "No diploma" group is small (n = 11).
- Weekly working hours are similar across groups (median 37–40 hours); the data do not show a clear monotonic relationship between education and hours.

### Limitation
This is observational data, so the plots show correlation rather than causation. Age, industry, and location are not controlled for. The dataset contains zero salary and zero hour values that were kept rather than separately coded, and some education groups are small. The currency unit is not stated in the source file.

### Project Repository
[View the code and README](https://github.com/wongsiieong/data-science-project)

### Status
Completed

<a id="a1"></a>

## Assignment 01: Analysis Notebooks

Ten lab notebooks, a practice project and a final project were completed for Assignment 01. Two figures from the notebook outputs are shown here; the full notebooks are in the [Assignment 01 repository](https://github.com/wongsiieong/assignment-01-data-analysis).

- [Final project notebook — King County house pricing](https://github.com/wongsiieong/assignment-01-data-analysis/tree/main/house-pricing-final)
- [Practice project notebook — medical insurance charges](https://github.com/wongsiieong/assignment-01-data-analysis/tree/main/insurance-practice)

### Final project: house prices against floor area

The final project asks which features relate to house sale prices in King County, and how well regression models predict price. The scatter below plots sale price against the size of the above-ground floor, with a fitted line as a visual guide. Single-feature and multiple linear regression, a scaling–polynomial pipeline, Ridge regression and a degree-2 polynomial Ridge were compared on a train/test split; the best multiple-feature model reached an R-squared of about 0.75, and Ridge on the test set about 0.65.

![House price against above-ground floor area, King County sales, with a fitted line](images/assignment-01/house-price-vs-floor-area.png)

### Practice project: insurance charges against BMI

The practice project asks which factors relate to medical insurance charges. The regression plot below shows charges against body mass index, with the fitted line and its confidence band. Smoker status has the strongest correlation with charges (r about 0.79), and the notebook compares linear, multiple and polynomial fits on a train/test split.

![Insurance charges against BMI, with a fitted line and confidence band](images/assignment-01/insurance-charges-vs-bmi.png)

### Status
Completed

## Assignment 01: Preliminary Proposal — Air Quality in Macau

### Research Question
How does air quality in Macau vary over time, and which air pollutants (PM2.5, O3, NO2) have the greatest influence on the Air Quality Index (AQI)?

### Scope and Data Sources
The proposal names Macau as the region and air quality as the domain, and works only from open data: the IQAir Macau monitoring page and the OpenAQ platform, which allows city readings to be exported as CSV. The unit of analysis is a monitoring station reading over time, not a household or a district average.

### Planned Analysis
1. Download the station readings and load them with pandas, recording rows, columns, data types and missing values.
2. Clean the series: handle missing readings, correct formats, and keep outliers flagged rather than silently removed.
3. Run exploratory analysis: AQI over time, comparison between roadside and general stations, and monthly and seasonal patterns.
4. Correlate each pollutant with the AQI, then fit a linear or polynomial regression of AQI on the pollutant levels.
5. Produce the final visual set and a short written summary of findings and limitations.

### Planned Visualizations
- A daily AQI time series, to show seasonal and yearly movement.
- A box plot comparing roadside and general stations, to show that station type changes what is recorded.
- A correlation heatmap between pollutants and the AQI, to show which pollutant carries the index.

Each of the three answers a different part of the question; the set is not the same chart in three colours.

### Criteria for Success
- Data downloaded and cleaned, with no remaining missing values and every step documented in the notebook.
- Three to four labelled visualizations that answer the question.
- The research question answered explicitly in the summary, supported by the figures and the model.
- A reasonable R-squared reported together with its limitations.
- A checklist used to verify each deliverable before submission.

### Deliverables
- A Jupyter notebook with code, executed outputs and figures.
- The final visual set that tells the air-quality story.
- A short written summary of findings and limitations.

### Status
Proposal completed and submitted. The analysis has not been run yet, so this page reports the plan and the criteria, not results.

### Document
[Preliminary project proposal (Word)](files/CISC7204-Assignment01-MC632743-PreliminaryProjectProposal.docx)

[Same proposal as PDF](files/CISC7204-Assignment01-MC632743-PreliminaryProjectProposal.pdf)

<a id="a2"></a>

## Assignment 02: Pair Project — Crime and House Prices in London Boroughs

### Pair and Scope
Pair 06 is FAN ZIQIAN (MC635822) and WONG SI IEONG (MC632743). Assignment 02 covers Modules 01 to 05 — ten lab notebooks, five Dash projects — and a revised pair project proposal rebuilt from the Assignment 01 individual draft.

### Research Question
In London, do administrative areas with more recorded crime have lower average house prices? The pair tests the common-sense claim on 32 boroughs, using 2016–2018 means and a population-adjusted crime rate.

### My Contribution
My part was the written and administrative side: I rewrote the individual draft into a pair proposal, rebuilt the figure commentary sentence by sentence so that each sentence states what the axes carry and what the coefficient is, wrote the caption, set the cover page and the two-person division table, fixed the file name, checked the data citations against the London Datastore, GLA and HM Land Registry pages, and confirmed the Moodle upload for both members. I also led the Module 01 and Module 02 notebooks and reviewed the later modules. The cleaning, the join, the correlation code and the scatter code were FAN's.

### Findings

![Figure 1. Crime rate against average house price for the 32 London boroughs](images/team/crime_vs_house_price.png)

*Figure 1. Each point is one borough; the horizontal axis is recorded crimes per 1,000 residents and the vertical axis is the average house price, both 2016–2018 means. The fitted line slopes upward, which runs against the claim that more crime means cheaper housing. This is Figure 1 of the pair proposal; the team notebook reproduces it.*

- Spearman ρ between the crime rate and average price is **0.47** (n = 32, p = 0.007), the opposite of the claim.
- Median earnings correlate with price (**0.51**, p = 0.003) and with the crime rate (**0.59**, p = 3.9e-04); partialling earnings out lowers the crime–price coefficient to **0.24**.
- The raw crime count, without population adjustment, reaches only **0.25** (p = 0.164).

![Figure 2. Crime–price correlation before and after earnings are partialled out](images/team/earnings_on_both_sides.png)

*Figure 2. Bars compare the crime–price rank correlation before and after median earnings are partialled out: 0.47 falls to 0.24. The fall shows that earnings move with both variables; it is not an effect of crime on price.*

### Limitation
The proposal reports a rank association on borough means. It does not estimate an effect on a household, and it does not treat the association as causal.

### Lab exercises: Modules 01–05

These figures are outputs from the Assignment 02 lab notebooks and Dash exercises. They are module work, not evidence for the London question above; each caption states what the axes carry. The full notebooks and the five Dash projects are in the [Assignment 02 repository](https://github.com/wongsiieong/assignment-02-data-visualization), with the Dash apps in the [dash folder](https://github.com/wongsiieong/assignment-02-data-visualization/tree/main/dash).

**Automobile sales over time**

![Automobile sales during recession periods, with the 1981–82 and 2007–09 recessions marked](images/assignment-02/sales-recession-periods.png)

*Horizontal axis: year; vertical axis: average automobile sales. The shaded bands mark the 1981–82 and 2007–09 recessions. Module 05 time-series exercise.*

**Advertising spend against sales**

![Average automobile sales against average advertising expenditure in non-recession years](images/assignment-02/sales-vs-advertising.png)

*Horizontal axis: average advertising expenditure; vertical axis: average automobile sales in non-recession years. Module 05 scatter exercise.*

**Recession and non-recession average sales**

![Average automobile sales in recession and non-recession periods](images/assignment-02/average-sales-recession.png)

*Horizontal axis: period (recession or non-recession); vertical axis: average automobile sales. Module 05 bar exercise.*

**Sales by vehicle type**

![Vehicle-wise sales in recession and non-recession periods](images/assignment-02/vehicle-type-recession.png)

*Horizontal axis: vehicle type within each period; vertical axis: average automobile sales. Module 05 grouped-bar exercise.*

**GDP in the two periods**

![GDP variation in recession and non-recession periods, shown as two subplots with confidence bands](images/assignment-02/gdp-recession-subplots.png)

*Two panels; horizontal axis: period, vertical axis: GDP, with confidence bands. Module 05 subplot exercise.*

**Unemployment rate and sales by vehicle type**

![Effect of the unemployment rate on sales, by vehicle type](images/assignment-02/unemployment-vehicle-type.png)

*Horizontal axis: unemployment rate; vertical axis: automobile sales, with one line per vehicle type. Module 05 multi-line exercise.*

**Estimated fire area by year**

![Estimated fire area by year in the Australian wildfire data](images/assignment-02/fire-area-by-year.png)

*Horizontal axis: year; vertical axis: mean estimated fire area, using the Australian wildfire practice data. Practice-notebook line exercise.*

**Fire radiative power against confidence**

![Mean estimated fire radiative power against mean confidence](images/assignment-02/fire-power-vs-confidence.png)

*Horizontal axis: mean estimated fire radiative power; vertical axis: mean confidence. Practice-notebook scatter exercise used as a data-quality check, not a finding about fire behaviour.*

### Deliverables and Links
- [Revised pair project proposal (Word)](files/CISC7204-Assgn02-Pair06-RevisedProjectProposal.docx)
- [Assignment 02 notebooks and Dash projects](https://github.com/wongsiieong/assignment-02-data-visualization)

### Status
Completed

<a id="team"></a>

## Team Project: Crime and House Prices in London Boroughs

### Research Question
In London, do boroughs with a higher recorded crime rate have lower average house prices? The analysis compares the 32 London boroughs using 2016–2018 means.

### My Role
I was the scribe and liaison for Team 05, and my main responsibility was the written interpretation. Each member reported their own analysis part, and I assembled these paragraphs into one coherent interpretation that follows the notebook in the same order as its cells: the reader moves from the baseline scatter and correlations, through the earnings adjustment and robustness checks, to the within-borough change, without the narrative jumping ahead of the results. I checked that every statement in the write-up matched a number the clean-kernel rerun still printed, and kept the wording at the level of association rather than causation. Beyond the interpretation, I prepared the meeting minutes, kept the video recordings, did the caption pass, and assembled the forum package. As liaison, I circulated the draft and collected each owner's review of their own paragraph. The data processing, modelling, and code were produced jointly by the team; my role was to turn those results into a clear, consistent write-up.

### Team Members and Division of Work
- **FAN ZI QIAN** (MC635822) — Coordinator, tracker: aggregation, baseline correlations, Figure 1, fitted line; coverage note, sample rules, baseline and closing paragraphs.
- **WONG SI IEONG** (MC632743) — Scribe, liaison: interpretation assembled from each owner's paragraph; minutes, video recordings, caption pass. *(Detailed in My Role above.)*
- **HE YING** (MC631173) — Analyst, reviewer: earnings-adjusted association and the residual figure; earnings join, missing years, filled rubric.
- **LI LU SHI** (MC639271) — Robustness, references, packaging: analysis without Westminster, count versus rate; reference list, new-row check, submission file.
- **WANG WEI CHENG** (MC644348) — Reporter: within-borough changes and the change figure; year-pair rule, checklist, introductory video.
- **LI SI WEI** (MC638482) — Developer: notebook pipeline and one clean-kernel rerun; correlation table in that notebook.

### Approach
The team averaged monthly house prices to calendar years, summed crime counts, and computed a crime rate per 1,000 residents. Association was measured with Spearman's rank correlation, and a partial Spearman correlation residualised both rank series on median earnings. Tools: Python, pandas, NumPy, SciPy, and Matplotlib.

### Visualization

The baseline scatter is Figure 1 in the Assignment 02 findings above, and the earnings comparison is Figure 2. The team notebook reproduces both, and the team report carries the same captions.

### Findings
- The crime rate and average price have a Spearman ρ of **0.47** (n = 32, p = 0.007). The association is positive: boroughs with more recorded crime per resident tend to have higher prices, not lower ones.
- Median earnings move with both price (ρ = 0.51, p = 0.003) and the crime rate (ρ = 0.59, p = 3.9e-04). After earnings are partialled out, the crime–price correlation falls to **0.24**.
- The raw crime count, without population adjustment, only reaches ρ = 0.25 (p = 0.164).

### Limitation
The result describes 32 boroughs in 2016–2018. It does not show that crime causes high prices, and it does not describe a street or a household. Earnings sit on both sides of the comparison, so the positive association is not a clean measure of crime's effect.

### Project Repository
[View the team repository](https://github.com/DeoxysD/cisc7204-london-boroughs)

### Status
Completed

<a id="repro"></a>

## Reproducibility

Each project lives in its own public repository, with a `requirements.txt` and a README that states the research question, the data, the method and the commands needed to re-run the analysis.

| Repository | What it contains | How to re-run |
|---|---|---|
| [data-science-project](https://github.com/wongsiieong/data-science-project) | Education–salary notebook, dataset, two figures, requirements | `pip install -r requirements.txt`, then run `education_salary_analysis.ipynb` top to bottom |
| [assignment-01-data-analysis](https://github.com/wongsiieong/assignment-01-data-analysis) | Ten lab notebooks, final house-pricing project, practice insurance project | Open the two project folders and run the notebooks in order |
| [assignment-02-data-visualization](https://github.com/wongsiieong/assignment-02-data-visualization) | Visualisation notebooks, five Dash apps, final automobile-sales and wildfire practice work | `pip install -r requirements.txt`; run notebooks, then `python app.py` inside each Dash folder |
| [cisc7204-london-boroughs](https://github.com/DeoxysD/cisc7204-london-boroughs) | Team data, notebooks, codebook and figures for the London study | Follow the team README and codebook; the analysis notebook is in `notebooks/` |

The notebook outputs shown on this page come from executed notebooks. The team analysis was re-run from a clean kernel before the final archive was submitted, so the figures and the numbers in the report are produced by the same code.

<a id="sources"></a>

## Data Sources and Permissions

- **Education, salary and working hours** — dataset supplied for the CISC7204 teaching exercise at the University of Macau; used for academic analysis only, contains no personal identifiers.
- **London crime and house prices** — public borough-level data from the London Datastore, the Greater London Authority and HM Land Registry, aggregated to 2016–2018 means by the team.
- **Macau air quality (proposal only)** — the Assignment 01 proposal names the IQAir Macau monitoring page and OpenAQ as open sources; no readings are published here because the analysis has not been run.

No passwords, API keys or restricted datasets are included in any repository.

<a id="contact"></a>

## Contact

**WONG SI IEONG** — mc63274@um.edu.mo — GitHub [@wongsiieong](https://github.com/wongsiieong)

### Note on AI use

AI tools were used for drafting, formatting and language checking. Every number on this page was checked against the output of the notebook it comes from, and the code was executed before publication.

*Last updated: 30 November 2026.*
