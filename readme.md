Restaurant Insights & Machine Learning Project Series

**Author:** Simhadri Kondapally  
**Role:** Data Science Student | Aspiring Full Stack Developer  
**Dataset Source:** [Google Drive - Restaurant Dataset](https://drive.usercontent.google.com/download?id=15ZOqfBTam2MlGjQ8HF1NVrH8UaOnZoay&export=download)



Project Storytelling

This project series is designed as a **complete end-to-end machine learning journey** using restaurant data.  
It covers **data preprocessing, prediction, recommendation, classification, and geographical analysis** — simulating how a junior data scientist approaches real-world problems.

Each task focuses on a different ML technique and domain application — from **regression to recommendation**, **classification**, and **geospatial visualization**.

---

TASK 1: Predicting Restaurant Ratings

Objective
Predict the **aggregate restaurant rating** based on various restaurant attributes such as cuisine type, cost, city, and votes.

Steps
1. **Data Preprocessing:**  
   - Loaded dataset using pandas  
   - Handled missing values and encoded categorical features  
2. **Feature Engineering:**  
   - Selected relevant features and normalized them  
3. **Model Building:**  
   - Trained models using **Linear Regression** and **Decision Tree Regressor**
4. **Evaluation:**  
   - Used **Mean Squared Error (MSE)** and **R² Score**  
5. **Feature Importance:**  
   - Identified influential features affecting restaurant ratings

Storytelling Insight
You explored how different restaurant features influence overall customer satisfaction.  
Cities with higher costs or votes tend to have better ratings.  
Feature importance plots showed **votes, cost, and city** as key predictors of ratings.

Tools & Libraries
`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

---

TASK 2: Restaurant Recommendation System

Objective
Create a **content-based recommendation system** that suggests restaurants similar to a user's preferences.

Steps
1. **Data Cleaning:**  
   - Handled missing categorical data  
2. **Feature Selection:**  
   - Used features such as `Cuisines`, `City`, and `Cost`
3. **Feature Vectorization:**  
   - Applied **CountVectorizer** to convert text features into numeric form  
4. **Similarity Calculation:**  
   - Computed **Cosine Similarity** between restaurants  
5. **Recommendation Function:**  
   - Created a user-input system to recommend top 5 similar restaurants

Storytelling Insight
The system successfully recommends restaurants based on **user-defined cuisine, city, and price range**.  
For example, if a user likes *Italian food in Hyderabad*, it finds other restaurants offering similar experiences.

Tools & Libraries
`pandas`, `numpy`, `sklearn.feature_extraction.text`, `cosine_similarity`, `matplotlib`, `seaborn`

---

TASK 3: Cuisine Classification

Objective
Classify the **type of cuisine** a restaurant serves using its attributes (like cost, rating, location, etc.)

Steps
1. **Preprocessing:**  
   - Cleaned and encoded data  
2. **Model Building:**  
   - Used **Logistic Regression** and **Random Forest Classifier**
3. **Evaluation Metrics:**  
   - Accuracy, Precision, Recall, Classification Report  
4. **Confusion Matrix:**  
   - Visualized predictions across multiple cuisine categories  
5. **Bias Analysis:**  
   - Compared performance across different cuisines

Storytelling Insight
The model highlights that **common cuisines** (e.g., North Indian, Chinese) are predicted with higher accuracy,  
while **rare cuisines** show lower accuracy — suggesting **class imbalance** in the dataset.

Tools & Libraries
`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`


TASK 4: Location-Based Analysis

Objective
Perform a **geographical and statistical analysis** of restaurants to understand spatial distribution and performance.

Steps
1. **Geospatial Data Exploration:**  
   - Used **Latitude** and **Longitude** for mapping  
2. **City Grouping:**  
   - Grouped by `City` and analyzed restaurant counts  
3. **Statistical Analysis:**  
   - Computed average rating, cost, and cuisine diversity by city  
4. **Visualization:**  
   - Bar charts for top cities, cost, and ratings  
   - Interactive **Folium maps** and **heatmaps** for restaurant density

Storytelling Insight
The **heatmap** shows restaurant clusters in major cities like **Delhi, Mumbai, Hyderabad, and Bangalore**.  
Metro cities have **higher restaurant density**, **greater cuisine diversity**, and **higher cost range** compared to smaller cities.

Tools & Libraries
`pandas`, `numpy`, `matplotlib`, `seaborn`, `folium`, `folium.plugins.HeatMap`



Combined Learnings

| Aspect             | Technique               | Key Outcome                              |
|--------------------|-------------------------|------------------------------------------|
| **Regression**     | Predicting ratings      | Found cost & votes as strong predictors  |
| **Recommendation** | Content-based filtering | Suggested similar restaurants by cuisine |
| **Classification** | Cuisine prediction      | Random Forest performed best             |
| **Geographical**.  | Mapping & clustering    | Identified hotspots and trends by city   |



Future Enhancements

- Integrate collaborative filtering for user-personalized recommendations  
- Use XGBoost or LightGBM for better accuracy  
- Add sentiment analysis from user reviews  
- Build a Streamlit web app for interactive visualization  



Tech Stack Summary

| Category         | Tools / Libraries                     |
|------------------|---------------------------------------|
| Data Handling    | `pandas`, `numpy`                     |
| Visualization    | `matplotlib`, `seaborn`, `folium`     |
| Machine Learning | `scikit-learn`                        |
| Text Processing  | `CountVectorizer`, `CosineSimilarity` |
| Mapping          | `folium`, `HeatMap`                  |


