# Titanic Dataset - Exploratory Data Analysis (EDA)

## Internship Task 2: Exploratory Data Analysis

This project performs Exploratory Data Analysis (EDA) on the Titanic Dataset to understand the structure of the data, identify missing values, detect outliers, analyze feature distributions, and discover relationships between variables that influence passenger survival.

---

## Objective

The goal of this analysis is to:

* Understand dataset characteristics
* Identify missing values and data quality issues
* Analyze feature distributions
* Detect outliers
* Explore relationships between variables
* Discover factors affecting passenger survival
* Generate meaningful insights before data preprocessing and model development

---

## Dataset Information

**Dataset:** Titanic Dataset

**Total Records:** 891 Passengers

**Features Included:**

| Feature     | Description                       |
| ----------- | --------------------------------- |
| PassengerId | Unique Passenger Identifier       |
| Survived    | Survival Status (0 = No, 1 = Yes) |
| Pclass      | Passenger Class                   |
| Name        | Passenger Name                    |
| Sex         | Gender                            |
| Age         | Passenger Age                     |
| SibSp       | Number of Siblings/Spouses Aboard |
| Parch       | Number of Parents/Children Aboard |
| Ticket      | Ticket Number                     |
| Fare        | Passenger Fare                    |
| Cabin       | Cabin Number                      |
| Embarked    | Port of Embarkation               |

---

# Exploratory Analysis Performed

## 1. Missing Value Analysis

Missing values were identified to understand data completeness before preprocessing.

### Missing Values Found

| Feature  | Missing Values |
| -------- | -------------- |
| Age      | 177            |
| Cabin    | 687            |
| Embarked | 2              |

### Visualization

A Missing Values Heatmap was generated to visualize the distribution of missing records across all features.

### Observation

* Cabin contains a very high percentage of missing values.
* Age contains a moderate number of missing values.
* Embarked contains only a few missing values.
* Other features are complete.

---

## 2. Survival Distribution Analysis

The survival distribution was analyzed to understand the balance of target classes.

### Observation

* Majority of passengers did not survive.
* Survival classes are moderately imbalanced.
* Approximately 38% of passengers survived.

### Insight

The dataset indicates that survival was relatively rare during the disaster.

---

## 3. Age Distribution Analysis

A histogram with Kernel Density Estimation (KDE) was created for Age.

### Observation

* Most passengers were between 20 and 40 years old.
* The distribution is slightly right-skewed.
* Very young children and elderly passengers were fewer in number.

### Insight

The passenger population was dominated by young adults.

---

## 4. Fare Distribution Analysis

A histogram with KDE was created for Fare.

### Observation

* Fare is highly right-skewed.
* Most passengers paid lower ticket prices.
* A few passengers paid extremely high fares.

### Insight

The Fare feature contains significant outliers and does not follow a normal distribution.

---

## 5. Outlier Detection

Boxplots were used to identify outliers.

### Age Boxplot

#### Observation

* Most ages fall within a reasonable range.
* A small number of elderly passengers appear as outliers.

### Fare Boxplot

#### Observation

* Fare contains many extreme values.
* One fare exceeds 500 units.
* Several high-fare passengers appear as significant outliers.

### Insight

Fare exhibits substantial variability and contains numerous extreme observations.

---

## 6. Pairwise Relationship Analysis

A Pairplot was generated for:

* Survived
* Pclass
* Age
* Fare

### Observation

* Fare and Passenger Class show visible separation patterns.
* Higher fare passengers generally belong to higher classes.
* No strong linear relationship exists between Age and Survival.

### Insight

Passenger Class and Fare appear to be important predictors of survival.

---

## 7. Survival by Gender Analysis

A grouped count plot was generated to compare survival rates across genders.

### Observation

* Female passengers had significantly higher survival rates.
* Male passengers experienced much higher mortality.

### Insight

Gender was one of the strongest factors affecting survival.

---

## 8. Correlation Analysis

A correlation matrix was generated using numerical features.

### Key Correlations

| Features           | Correlation |
| ------------------ | ----------- |
| Fare vs Pclass     | -0.55       |
| Survived vs Fare   | 0.26        |
| Survived vs Pclass | -0.34       |
| SibSp vs Parch     | 0.41        |
| Age vs Pclass      | -0.37       |

### Insights

#### Passenger Class vs Fare (-0.55)

Higher-class passengers generally paid higher fares.

#### Survival vs Fare (0.26)

Passengers paying higher fares had better survival chances.

#### Survival vs Passenger Class (-0.34)

First-class passengers survived more frequently than lower-class passengers.

#### SibSp vs Parch (0.41)

Families traveling together often had both siblings/spouses and parents/children onboard.

---

# Major Findings

### Data Quality Findings

* Age contains missing values.
* Cabin contains extensive missing values.
* Embarked contains minimal missing values.

### Distribution Findings

* Age is moderately right-skewed.
* Fare is heavily right-skewed.

### Outlier Findings

* Fare contains multiple extreme outliers.
* Age contains a few elderly outliers.

### Survival Findings

* Females had substantially higher survival rates.
* Higher-class passengers survived more frequently.
* Passengers paying higher fares had better survival chances.

### Relationship Findings

* Passenger Class and Fare are strongly related.
* Fare and Survival show a positive relationship.
* Family-related features show moderate correlation.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# Project Structure

```text
Titanic-EDA/
│
├── Titanic_Dataset.csv
├── Titanic_EDA.ipynb
├── README.md
│
└── Visualizations
    ├── Missing Values Heatmap
    ├── Survival Distribution
    ├── Age Distribution
    ├── Fare Distribution
    ├── Age Boxplot
    ├── Fare Boxplot
    ├── Pairplot
    └── Correlation Matrix
```

---

# Conclusion

The exploratory analysis successfully identified missing values, outliers, feature distributions, and relationships within the Titanic dataset.

Key factors influencing survival include:

* Gender
* Passenger Class
* Fare

The analysis also revealed significant missing data in Cabin, moderate missing values in Age, and strong skewness in Fare.

These findings provide a solid foundation for data preprocessing, feature engineering, and predictive model development.

