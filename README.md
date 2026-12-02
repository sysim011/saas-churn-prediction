## SaaS Customer Churn Prediction | Retention & Revenue Optimization

## 1. Project overview

Customer churn is a major concern for subscription-based businesses, as losing customers directly affects recurring revenue and long-term growth.

This project explores how customer behaviour, subscription characteristics and support interactions can be used to predict churn and identify customers who may need retention interventions.

Beyond building a predictive model, the project focuses on how churn predictions can help businesses estimate revenue at risk, prioritize customers and make better use of limited retention resources.

## 2. Business objectives

- Predict the probability of an active customer account churning within the next 30 days
- Understand the customer characteristics and behavioural patterns associated with churn
- Segment customers by churn risk and estimate monthly recurring revenue (MRR) at risk
- Identify the most effective customer targeting strategy under limited retention capacity
- Estimate the potential financial returns of retention interventions under different scenarios

## 3. Dataset

The project uses a synthetic relational SaaS dataset covering January 2024 to December 2025. It simulates customer subscription lifecycles, product usage, support interactions and churn behaviour.

| Dataset | Records | Description |
|---|---:|---|
| Accounts | 5,000 | Customer profiles and acquisition information |
| Subscriptions | 6,401 | Subscription history, pricing and billing information |
| Feature usage | 314,808 | Product usage and technical errors |
| Support tickets | 20,494 | Customer support interactions and satisfaction |
| Churn events | 2,028 | Customer churn records |

The analytical dataset is built at the account-month level. Each row represents an active customer account at a monthly snapshot date.

Features are constructed using information available up to the snapshot date, while the target indicates whether the account churns within the following 30 days.

## 4. Analytical approach

### Data understanding and validation

- Understand the relationships between the five source tables
- Check for missing values, duplicates and referential integrity issues
- Validate subscription lifecycles and temporal consistency

### Data preparation and feature engineering

- Construct monthly snapshots of active customer accounts
- Define the 30-day forward churn target
- Build historical features using observation windows of up to 90 days
- Construct features related to customer profiles, subscriptions, product engagement and support interactions
- Use time-based training, validation and test splits to reduce the risk of data leakage

### Exploratory data analysis

- Examine customer churn trends and recurring revenue exposure
- Compare churn rates across customer and subscription segments
- Explore product usage, engagement trends and feature adoption
- Investigate product errors, support requests and customer satisfaction

### Model development and evaluation

- Train and compare Logistic Regression and XGBoost
- Evaluate model performance using ROC-AUC and Average Precision
- Calibrate predicted churn probabilities
- Select a classification threshold based on validation performance
- Evaluate model performance on a held-out temporal test dataset
- Use SHAP to understand overall feature importance and individual predictions

### Retention strategy and financial analysis

- Segment customers into different churn risk tiers
- Estimate expected MRR at risk
- Compare customer targeting strategies using historical churn outcomes
- Simulate retention ROI under different intervention effectiveness assumptions
- Estimate the minimum intervention effectiveness required to break even
- Develop business recommendations and propose an experiment to validate retention effectiveness

## 5. Key findings

### Customer churn indicators

Several behavioural and subscription characteristics show noticeable differences between churning and non-churning customers.

Customers who subsequently churn tend to:

- Use the product less frequently
- Adopt fewer product features
- Remain inactive for longer periods
- Experience more product errors
- Submit more support requests
- Report lower customer satisfaction
- Have auto-renewal disabled

SHAP analysis also identifies recent product usage as the most influential individual feature in the selected model.

These findings suggest that monitoring changes in customer engagement, alongside subscription behaviour and support interactions, could help identify customers who may need additional attention.

### Model performance

Logistic Regression was selected as the final model based on its validation performance, interpretability and computational efficiency.

| Test metric | Logistic regression | XGBoost |
|---|---:|---:|
| ROC-AUC | 0.6700 | 0.6571 |
| Average precision | 0.0746 | 0.0708 |
| Average precision lift | 2.02× | 1.91× |

Although the model's predictive performance is modest, its Average Precision is approximately twice that of the random baseline.

Probability calibration reduces the test Brier score from 0.2680 to 0.0351, slightly outperforming the constant-probability baseline of 0.0357.

Given these results, the model is better suited to ranking customers by churn risk than making definitive predictions about which customers will churn.

### Customer risk segmentation

Customers are grouped into four risk tiers based on their calibrated churn probabilities.

| Risk tier | Observed test churn rate | Churn lift |
|---|---:|---:|
| Low | 1.76% | 0.48× |
| Medium | 3.52% | 0.95× |
| High | 7.13% | 1.93× |
| Critical | 12.00% | 3.24× |

Actual churn rates increase consistently across the four risk tiers. Critical-risk customers have approximately 6.82 times the churn rate of low-risk customers.

This suggests that despite its limited classification performance, the model can still distinguish between customers with different levels of churn risk.

### Revenue exposure

At the latest scoring snapshot, the model estimates the following customer and revenue exposure over the next 30 days:

| Metric | Result |
|---|---:|
| Active accounts | 3,077 |
| Total MRR | $2,609,083 |
| Expected churned accounts | 136.6 |
| Expected MRR at risk | $109,411 |
| Expected MRR at risk (% of total MRR) | 4.19% |

High- and critical-risk customers make up only 20.34% of active accounts but represent 33.74% of expected revenue exposure.

However, medium-risk customers collectively account for the largest share of expected revenue exposure due to their population size.

This highlights the need to consider both customer churn risk and revenue value when deciding how to allocate retention resources.

### Retention targeting strategy

If the business can only target 10% of its active customers each month, which customers should it prioritize?

Four targeting strategies are compared using historical churn outcomes:

| Strategy | Churn capture | Revenue capture |
|---|---:|---:|
| Random | 9.99% | 9.99% |
| Risk-based | 23.25% | 17.23% |
| Revenue-based | 9.91% | 54.16% |
| Revenue-risk-based | 12.81% | 56.30% |

Risk-based targeting identifies the largest proportion of actual churn observations, making it more suitable when identifying potential churners is the main priority.

Revenue-risk-based targeting captures the largest amount of churned MRR by considering both the likelihood of churn and the revenue contribution of each customer.

Compared with revenue-only targeting, incorporating churn probabilities improves historical revenue capture by 3.96%. While the additional improvement is relatively modest, it shows that churn predictions can provide value beyond customer revenue alone.

### Retention ROI simulation

To understand whether targeted retention interventions could be financially worthwhile, three intervention effectiveness scenarios are evaluated.

The base-case scenario uses the following assumptions:

- Intervention cost per account: $50
- Intervention effectiveness: 20%
- Gross margin: 80%
- Additional retained duration: 6 months

Under these assumptions, revenue-risk-based targeting produces the following projected outcomes:

| Metric | Projected outcome |
|---|---:|
| Targeted accounts | 307 |
| Expected saved MRR | $11,907 |
| Intervention cost | $15,350 |
| Six-month gross profit benefit | $57,153 |
| Net benefit | $41,803 |
| ROI | 272.33% |
| Break-even intervention effectiveness | 5.37% |

Revenue-risk-based targeting generates the highest projected ROI across all three effectiveness scenarios.

Under the base-case scenario, incorporating churn probabilities generates an additional $2,625 in projected net benefit compared with revenue-only targeting, without increasing intervention costs.

These figures are based on illustrative business assumptions rather than actual retention outcomes. The effectiveness and financial returns of the proposed interventions would need to be validated through experimentation.

## 6. Business recommendations

Based on the analysis, the following actions are recommended:

- Prioritize customers based on expected MRR at risk when revenue protection is the main business objective
- Tailor retention interventions to individual customer needs, such as declining engagement, limited feature adoption, recurring product errors or unresolved support issues
- Allocate personalized customer success resources to accounts with higher expected revenue exposure
- Use lower-cost automated engagement campaigns to address broader customer churn risk
- Conduct an A/B test to determine whether targeted retention interventions actually reduce churn and generate sufficient financial returns
- Monitor customer behaviour, model performance, probability calibration and retention outcomes over time

The aim is to use churn predictions as a decision-making tool rather than simply flagging customers as potential churners.

## 7. Project structure

| Notebook | Description |
|---|---|
| `01_data_understanding.ipynb` | Data understanding and quality validation |
| `02_data_preparation.ipynb` | Snapshot construction, target definition, feature engineering and temporal splitting |
| `03_exploratory_analysis.ipynb` | Customer behaviour, churn patterns and revenue exposure |
| `04_model_development.ipynb` | Model training, evaluation, calibration and explainability |
| `05_retention_strategy.ipynb` | Risk segmentation, customer targeting, ROI simulation and business recommendations |

## 8. Tools and technologies

- Python
- Pandas and Numpy
- Matplotlib and Seaborn
- Scikit-learn and XGBoost
- SHAP
- VsCode/Jupyter Notebook
- Git and Github

## 9. Getting started

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open the notebooks in Jupyter Notebook or VS Code and run them sequentially, starting from `01_data_understanding.ipynb` through to `05_retention_strategy.ipynb`.

## 10. Limitations

- Synthetic data: the dataset may not fully reflect real-world SaaS customer behaviour, and the findings depend on the underlying simulation assumptions
- Model performance: the model has modest predictive ability, limiting its accuracy when identifying individual customers who will churn
- Probability calibration: calibrated probabilities may still overestimate or underestimate actual churn risk, particularly when customer behaviour changes over time
- Causality: the observed churn indicators and SHAP results do not establish causal relationships between customer behaviour and churn
- Intervention effectiveness: customers with higher churn risk are not necessarily more responsive to retention interventions
- Financial assumptions: projected ROI depends on assumed intervention costs, effectiveness, gross margin and additional retained duration
- Targeting strategy: historical churn and revenue capture measure the ability to identify at-risk customers, rather than the actual amount of churn or revenue loss prevented

The proposed retention strategies and financial projections should therefore be validated through controlled experiments before being implemented at scale.

## 11. Conclusion

Although the churn prediction model has modest predictive performance, it demonstrates useful risk-ranking ability and provides a starting point for more targeted customer retention efforts.

The analysis also shows that the most effective targeting strategy depends on the business objective. Prioritizing customers with the highest churn probability identifies more potential churners, while combining churn probability with customer revenue provides greater revenue coverage.

Rather than treating model accuracy as the final outcome, this project explores how predictive modelling can support practical business decisions, from understanding customer behaviour and identifying revenue exposure to allocating retention resources and evaluating potential financial returns.

The next step would be to validate the proposed retention interventions through experimentation and use the results to refine the targeting strategy.
