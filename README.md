**1. OBJECTIF.**

Insightfully analyze the data in the Kenya National Bureau of Statistics (KNBS) National Agriculture Production Report 2025, focusing on Industrial Crops
The main goal is to Clean, Explore, Analysis and Model the data to extract the insights about agriculture production trend in Kenya and to build the predictive model that classifies whether the the season is **GOOD** or **BAD** based on the production and environments variables.

**2. TASKS.**

* DATA COLLECTION & DATA INGESTION : Obtain the data from KNBS Agriculture Production Report
* DATA PREPROCESSING & DATA PREPARATION : Remove the errors, Handle the missing values, Correct the inconsistencies, Remove the outliers.
* DATA EXPLORATORY & VISUALIZATION : Summarize, Identify the patterns, Trends and visualize data to uncover insights.
* FEATURE ENGINEERING : Create new useful variables that can be used for training and testing the model.
* MODEL BUILDING : Train a machine learning models to predict **GOD** vs **BAD** season.
* MODEL EVALUATION & VALIDATION : Assess model accuracy, precision, recall and F1_Score
* HYPOTHESIS : About Crop performance or yield variations
* INSIGHTS & REPORTING : Interpret result and prepare a PowerPoint presentation.

**3. DATASET DESCRIPTION.**

This dataset contains agriculture production data for industrial crops (Tea, Coffee, Sugarcane, Cotton, etc.) across Kenya counties form 2020 to 2025

**4. COLUMNS.**

- Year: Year of production (2020-2025)
- County: County name in Kenya
- Crop: Type of industrial crop
- Farm_Type: Category of farm (Estate, Commercial, Smallholder)
- Area_Ha: Lanf area under cultivation (in hectares)
- Production_Tonnes: Total production output in tonnes
- Irrigated: Whether irrigation was used (Yes/No)
- Season: Season of planting/harvest (Long rains, Short rains, Dry)
- Input_Used: Main input applied (Fertilizer, Seeds, Labor, etc.)
- Note: Season outcome indicator (Good season / Bad season) the target variable for prediction

**5. EXPECTED OUTPUT.**

* Clean dataset ready for analysis
* Visualization showing production and yield trends by crop, county and year.
* A predictive model that classifies the season as 'GOOD' or 'BAD'.
* PowerPoint slides summarizing all finding, treands, and conclusions.
