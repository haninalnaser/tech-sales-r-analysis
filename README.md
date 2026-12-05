# Tech Sales Representative Performance Analysis
 
An exploratory business analytics project in R examining which workforce characteristics are associated with Net Promoter Score (NPS) among 21,990 technology sales representatives.
 
## Key Takeaway
 
Salary has the strongest raw correlation with NPS (r = 0.550), but once other factors are controlled for in a multiple regression, **certifications, feedback, experience, and personality type carry most of the weight**, and salary's effect shrinks. Together the predictors explain about 51% of the variation in NPS. Age matters little. These are associations in observational data, not proof of cause and effect.
 
## Business Question
 
Which characteristics of a sales representative (salary, certifications, employee feedback, experience, age, education, personality type, and business type) are most associated with customer-driven NPS, and where should an organization look first when investigating performance?
 
## Key Findings
 
| Factor | Correlation with NPS (r) | Variance explained (r²) | Interpretation |
|---|---|---|---|
| Salary | 0.550 | ~0.30 | Strongest association |
| Certifications | 0.455 | ~0.21 | Strong positive association |
| Employee feedback | 0.278 | ~0.08 | Moderate positive association |
| Years of experience | 0.203 | ~0.04 | Small positive association |
| Age | 0.037 | ~0.00 | Essentially no linear association |
 
- **Personality groups:** Diplomat (6.79) and Explorer (6.78) representatives had much higher average NPS than Analyst (4.93) and Sentinel (4.90) representatives. ANOVA and Kruskal-Wallis both found the difference significant (p < 0.001), and the effect is large: personality type alone explains about 15% of the variation in NPS (eta² = 0.148).
- **Multiple regression:** A model using all variables explains about 51% of the variation in NPS (adjusted R² = 0.506). Holding the other variables constant:
  - Each additional **certification** is associated with about +0.48 NPS points, the largest standardized effect (β = 0.37).
  - Each additional point of **feedback score** is associated with about +0.55 NPS points (β = 0.21).
  - Each additional **$10,000 in salary** is associated with about +0.20 NPS points (β = 0.21). Salary's raw correlation (0.55) is much stronger than its effect here because it overlaps with certifications and experience.
  - Each additional **year of experience** is associated with about +0.17 NPS points (β = 0.19).
  - **Diplomat and Explorer** representatives score about 1.6 points higher than Analysts; Sentinels do not differ from Analysts.
  - Age (β = -0.02) and business type (p = 0.21) add essentially nothing. Multicollinearity is not a concern (all VIF values below 2.3).
 
## Visualizations
 
![Salary vs. NPS](figures/salary_vs_nps.png)
*NPS rises with salary; the fitted line shows a clear positive relationship.*
 
![Certificates vs. NPS](figures/certificates_vs_nps.png)
*Representatives with more certifications tend to have higher NPS.*
 
![Average NPS by Personality Type](figures/nps_by_personality.png)
*Average NPS differs across personality groups, with Diplomat and Explorer highest.*
 
## Methods
 
1. **Import and inspection:** loaded the `TechSales_Reps` sheet, reviewed structure and summary statistics.
2. **Data quality:** checked dimensions, missing values by variable, and category counts. No missing values were found in any of the 11 variables, so all 21,990 rows were used in every analysis.
3. **Descriptive statistics:** mean, median, and standard deviation for numeric variables; proportions for categorical variables.
4. **Visualization:** histograms, bar charts, scatterplots, and boxplots.
5. **Correlation analysis:** correlation matrix across all numeric variables, with correlations against NPS ranked.
6. **Group comparisons:** average NPS by business type, gender indicator, education indicator, and personality type.
7. **Inference and modeling:** one-way ANOVA with Tukey HSD and Kruskal-Wallis for personality groups (with eta squared as the effect size), and a multiple linear regression of NPS on all other variables, with VIF checks for multicollinearity and residual diagnostics.
 
## Business Value
 
The results suggest where to focus further investigation into compensation, certification and training programs, and performance management. For example, certifications show the strongest association with NPS after controlling for other factors, which could justify testing whether a certification-support program improves outcomes.
 
## Recommendations
 
1. Pilot a certification support program and track NPS before and after, since certifications show a strong association.
2. Do not assume that raising pay alone will raise NPS. Salary's effect shrinks substantially once certifications, feedback, and experience are accounted for, so test pay changes separately from development programs.
3. Treat age as a low-priority factor in performance management, given its near-zero association.
 
## Limitations
 
- **Association, not causation.** Correlation does not establish that salary, certifications, or any other factor causes higher NPS. Higher-performing reps may also earn more.
- **Cross-sectional data.** The data is a single snapshot, so it cannot show change over time.
- **Possible confounding.** Variables such as salary, certifications, and experience likely overlap with each other.
- **Large-sample caution.** With nearly 22,000 observations, very small differences can be statistically significant, so effect sizes matter more than p-values.
- **Responsible use.** Gender and personality variables were analyzed descriptively only. These results should not be used to make hiring, promotion, or evaluation decisions about individuals.
- *[Add how NPS was measured, e.g. customer-reported survey, if known.]*
 
## Tools
 
R, RStudio, `readxl`, `car`, base R graphics
 
## Repository Files
 
```
.
├── tech_sales_analysis.R   # Full analysis script
├── figures/                # Charts generated by the script
└── README.md               # Project documentation
```
 
## Data
 
The source dataset (`BigDataFiles.xlsx`, sheet `TechSales_Reps`) is not included in this repository. 
 
| Variable | Description |
|---|---|
| `Age` | Representative age |
| `Years` | Years of experience |
| `Certficates` | Number of certifications (spelling matches the source workbook) |
| `Feedback` | Employee feedback score |
| `Salary` | Salary |
| `NPS` | Net Promoter Score (outcome variable) |
| `Business` | Business type |
| `Female` | Gender indicator |
| `College` | Education indicator |
| `Personality` | Personality type (Analyst, Diplomat, Explorer, Sentinel) |
 
## How to Run
 
1. Install R and RStudio.
2. Install the required packages: `install.packages(c("readxl", "car"))`
3. Place `BigDataFiles.xlsx` in the same folder as `tech_sales_analysis.R`.
4. Open the script in RStudio and run it from top to bottom. Charts are saved to the `figures/` folder.

 ## Author
 
*Hanin AlNaser* · M.S. Business Analytics, Anderson University · *alnaserhanin16@gmail.com*
 
