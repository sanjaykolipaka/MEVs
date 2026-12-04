# MEVs
MEV Selection Engine for IFRS 9/ECL AI Agent - Developer Design Document 

Comprehensive guide for developers to build an AI agent that selects macroeconomic variables using correlation, lag analysis, scoring and ranking. 

Objective 

Identify and rank MEVs for credit risk and ECL modelling. 

Required Inputs 

Loan level data, default status, portfolio default rate and macroeconomic variables. 

Sample Dataset 

Year 

Default Rate 

GDP 

Unemployment 

2015 

0.50 

8.0 

4.5 

2016 

0.70 

7.8 

4.8 

2017 

0.90 

7.5 

5.0 

2018 

1.20 

7.2 

5.2 

2019 

1.40 

6.8 

5.5 

Correlation Calculation Example 

Mean GDP = 6.61, Mean Default Rate = 1.37 

Year 

GDP 

DR 

GDP-Mean 

DR-Mean 

Product 

2015 

8.0 

0.50 

1.39 

-0.87 

-1.209 

2016 

7.8 

0.70 

1.19 

-0.67 

-0.797 

GDP-Mean = GDP - Average GDP. DR-Mean = Default Rate - Average Default Rate. Product = (GDP-Mean)*(DR-Mean). 

Pearson Correlation = Sum(Product) / sqrt(Sum(GDP-Mean^2) * Sum(DR-Mean^2)) 

Example correlation result: -0.903 

Correlation Interpretation 

-0.903 indicates a very strong negative relationship. GDP up means defaults tend to move down. 

Scoring Process 

Score = ABS(Correlation) * 100 

Variable 

Correlation 

Score 

GDP 

-0.903 

90.3 

Unemployment 

0.944 

94.4 

Inflation 

0.63 

63.0 

Lag Analysis 

Test current and lagged MEVs and choose the highest absolute correlation. 

Final Ranking Formula 

Final Score = 50% Correlation Score + 30% Stability Score + 20% Data Quality Score 

AI Agent Workflow 

Data Ingestion -> Data Quality Checks -> Correlation Engine -> Lag Engine -> Ranking Engine -> Selected MEVs -> TTC to PIT Modelling -> Overlay Recommendation -> ECL Impact -> Narrative Generator 
