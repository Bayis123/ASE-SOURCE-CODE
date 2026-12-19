Slide 1 – Title & Introduction
"Good morning everyone, and thank you for being here.

My name is Rayyan, and I'm supervised by Miss Bushra at the University of West London.

Today, I'll be presenting my research project, titled An Explainable Machine Learning Framework for Credit Risk Prediction.

The main idea behind this project is quite simple: how can we use machine learning to predict credit risk accurately while still being able to understand and explain why a particular prediction was made?"
Slide 2 – Introduction & Background
"Before getting into the project itself, let's understand why this topic matters.

Whenever someone applies for a loan or credit card, the bank needs to assess one important thing: how likely is this person to repay the money?

This is what we call credit risk prediction.

Traditionally, banks have relied on statistical models and financial information to make these decisions. While these methods are relatively easy to understand, they can sometimes struggle to identify more complicated patterns in financial data.

Machine learning offers a better way to identify these patterns and potentially improve predictions.

However, there's one major challenge. Some advanced machine learning models are difficult to understand, even when they make accurate predictions.

This is where Explainable AI, or XAI, comes in. It helps us understand not just what a model predicts, but also why it makes that prediction."
Slide 3 – Research Problem
"So, this brings us to the main problem behind my research.

Imagine a bank uses a machine learning model to predict that someone has a high risk of defaulting on a loan.

The prediction might be accurate, but the next question is: why?

What exactly caused the model to assign that person a high-risk score?

Was it their repayment history, their financial situation, or something else?

Without a clear explanation, it becomes difficult for banks to justify decisions, identify potential bias, or properly audit the model.

So, the challenge isn't simply to build a model that predicts credit risk. It's to build one that can also explain its decisions in a way that people can understand and trust."
Slide 4 & 5 – Literature Survey & Research Gap
"To understand what has already been done in this area, I reviewed several research papers published from 2020 onwards.

These studies show that machine learning has made significant progress in credit risk prediction. Researchers have explored different classification models, feature importance techniques, and explainability methods such as SHAP and counterfactual explanations.

However, while reviewing these studies, I identified a few areas that still need improvement.

First, many studies focus mainly on model performance rather than providing a complete, usable system.

Second, there's limited benchmarking across multiple credit datasets.

Third, many explanations focus on overall model behaviour rather than explaining individual applicants' predictions.

There's also the challenge of computational complexity, as some approaches involve additional processing that can make implementation more difficult.

And finally, there's still room for better integration of class imbalance handling, explainability and fairness evaluation within the same framework.

These gaps helped shape the direction of my project and what I want the proposed framework to achieve."
Slide 6 – Aim & Objectives
"Based on these research gaps, I've defined the main aim of my project.

I want to design and evaluate an explainable machine learning framework that can predict credit default, handle imbalanced data, and provide understandable and fair explanations.

To achieve this, I've divided the work into six main objectives.

These include reviewing existing research, preparing two credit datasets, comparing four machine learning models, integrating SHAP for explanations, evaluating fairness, and finally developing an interactive prototype using Streamlit.

Together, these objectives will help me move from the research stage towards a working system."
Slide 7 – Datasets Used
"Now, moving on to the datasets I'll be using.

I've selected two well-known datasets from the UCI Machine Learning Repository.

The first is the German Credit dataset. It contains information about 1,000 loan applicants, with 20 attributes, and approximately 30% of the applicants classified as having bad credit.

The second is the Taiwan Default of Credit Card Clients dataset. This is considerably larger, containing 30,000 clients and 23 features. It also includes information about repayment history, bill statements and previous payments over six months.

Around 22.1% of the clients defaulted on their payments in the following month.

I chose these two datasets because they allow me to test the framework across different credit-related scenarios rather than relying on just one dataset.

They also provide sensitive attributes that can be considered during the fairness evaluation."
Slide 8 – Proposed System Architecture
"Now that we've covered the data, let's look at how the proposed system will actually work.

The process starts with the user entering applicant information manually or uploading a CSV file containing multiple applicants.

The system then preprocesses the data and handles the class imbalance before passing it to four different machine learning models.

These are Logistic Regression, Decision Tree, Random Forest and XGBoost.

Each model will generate predictions and default probabilities.

After that, SHAP will help explain the predictions by identifying which features contributed towards increasing or decreasing the risk.

At the same time, the framework will evaluate fairness-related factors.

Finally, all these results will be brought together in an interactive dashboard, where users can view predictions, explanations and evaluation results."
Slide 9 – Class Imbalance & Fairness
"Two important challenges that I need to consider throughout this project are class imbalance and fairness.

Let's start with class imbalance.

In both datasets, applicants who default are the minority. This means a model could achieve a seemingly good accuracy simply by predicting that most applicants will not default.

But that wouldn't necessarily make it a good model.

To address this, I'll experiment with techniques such as class weighting and SMOTE, making sure SMOTE is applied only within the training folds to prevent data leakage.

I'll also evaluate the models using metrics such as Recall, F1-score, ROC-AUC and PR-AUC, rather than depending on accuracy alone.

The second challenge is fairness.

A model should not unfairly disadvantage applicants based on sensitive characteristics.

For this, I'll examine fairness metrics such as demographic parity, equal opportunity and disparate impact.

I'll also use SHAP to better understand which features are influencing predictions and investigate possible mitigation techniques, including reweighing and threshold adjustment.

The important thing here is to evaluate both predictive performance and fairness, while being transparent about any trade-offs."
Slide 10 & 11 – Implementation Procedure & Expected Prototype
"Moving on to implementation, the framework will be developed using Python and several machine learning and explainability libraries.

I'll be using tools such as Scikit-learn, XGBoost, Imbalanced-learn, Fairlearn, SHAP and Streamlit.

The implementation will follow six main stages.

First, I'll set up the environment and load the datasets.

Second, I'll perform preprocessing and handle class imbalance.

Third, I'll train and tune the four machine learning models.

Fourth, I'll evaluate their predictive performance and fairness.

Fifth, I'll integrate SHAP to generate explanations.

And finally, I'll bring everything together into a Streamlit application.

On the next slide, you can see an example of what the final prototype is expected to look like.

The dashboard will display an applicant's predicted default probability and risk classification.

More importantly, it will also explain the prediction.

For example, recent missed payments or high credit utilisation could increase the predicted risk, while a stronger repayment history could reduce it.

These values are illustrative, but they demonstrate how the system will present predictions alongside explanations that users can actually understand."
Slide 12 & 13 – Governance, Summary & Project Plan
"Before concluding, there's one more important aspect I want to highlight: responsible use of the system.

Since this project deals with financial decisions, the goal is not to create a system that blindly makes decisions about applicants.

Instead, the framework is intended to support human decision-making by providing predictions, explanations and fairness-related information.

I'll also ensure that the public datasets are used responsibly and that the evaluation considers both technical performance and the usefulness of the explanations.

Finally, looking at the project timeline, the work is planned from December 2026 until May 2027.

The first semester focuses on completing the research foundation, literature review and proposal.

The second semester will focus on implementation, model training, fairness evaluation, SHAP integration, developing the Streamlit prototype and conducting the final evaluation.

This gives me a structured path from the initial research through to the completed framework."
Slide 14 – References & Closing
"These are the four main research studies that helped establish the foundation for this project.

They provided the research background and helped me identify the gaps that my proposed framework aims to address.

And that brings me to the end of my presentation.

Thank you for your time and attention. I'd be happy to answer any questions or receive your feedback."
