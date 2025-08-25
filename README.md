This project develops a machine learning-based system to predict healthcare recommendations for individuals using their medical and lifestyle data. The aim is to help healthcare providers deliver tailored advice, improving patient well-being and reducing potential health risks.

Dataset Features:

Recency, Frequency, Monetary, Time – Patient engagement metrics with healthcare services.

Class – Indicator of the patient’s overall health risk category.

Age, Gender – Demographic details.

Blood Pressure, Cholesterol, Heart Rate – Vital signs and cardiovascular health indicators.

Smoking Status, Exercise Level – Lifestyle habits.

Recommendation – Target variable indicating suggested healthcare advice or intervention.

Workflow:

Data Preprocessing – Cleaned missing values, encoded categorical features (Gender, Smoking Status, Exercise Level), and scaled numerical data.

Exploratory Data Analysis (EDA) – Explored correlations between health metrics and recommendations using statistical summaries and visualizations.

Feature Selection – Identified the most influential parameters affecting recommendations.

Model Training – Implemented classification algorithms such as Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting.

Evaluation – Assessed models using Accuracy, Precision, Recall, and F1-score for reliable predictions.

Technologies Used:

Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

Environment: Google Colab

Insights:

Lifestyle habits (smoking status, exercise level) combined with vital signs (blood pressure, cholesterol, heart rate) strongly influence healthcare recommendations.

For example, high cholesterol with low exercise levels frequently results in dietary and physical activity recommendations.

Applications:

Assisting doctors in identifying patient risk categories efficiently.

Providing patients with personalized wellness and preventive care advice.

Supporting early detection of potential health risks to reduce long-term medical costs.

Overall, this project demonstrates a complete supervised machine learning workflow—from data preprocessing to training and evaluation—showing how data-driven healthcare can improve diagnosis, support preventive care, and enhance patient outcomes.
