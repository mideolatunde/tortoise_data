#  Nightingale Dataset Recreation

## &#128279; Project Overview
The study focuses on the exploratory data analysis of Hermann's tortoise living on a small island called Golem 
Grad in Lake Prespa, located in North Macedonia. 

## &#128279; Authors
* Ayomide Olatunde

## &#128279; Table of Contents
* [Authors](#-authors)
* [Table of Contents](#-table-of-contents)
* [Dataset Description](#-dataset-description)
* [Tools & Libraries Used](#-tools--libraries-used)
* [Workflow Implemented](#-workflow-implemented)
* [Key Insights](#-key-insights)
* [Learning Outcomes](#-learning-outcomes)
* [How to Run the project](#-how-to-run-the-project)
* [Contact](#-contact)


## &#128194; Dataset Description
**Source**: clutch_size.csv, tortoise_body_condition.csv  
**Records**: 59 entries in the clutch dataset and 10174 entries in tortoise body.  
**Columns**: 7 columns in the clutch dataset and 9 columns in the tortoise body.  

#### **Columns**  
The clutch dataset had the following columns:  
- individual - The ID of the individual tortoise. 
- age - The age of the individual tortoise. 
- date - The date when the record was collected. 
- locality - character The location where the tortoise was recorded (e.g., island or mainland). 
- eggs - The number of eggs laid in the clutch.
- body_mass_grams - The body mass of the tortoise measured in grams. 
- straight_carapace_length_mm - The length of the tortoise's carapace (shell) measured in millimeters.

The tortoise body dataset had all the columns above except the 'eggs', 'age' and 'date' columns. It also included the following:  
- year - The year the measurement was taken. 
- year_recode - Per-individual observation index: 1 for the first year an individual was observed, 2 for the second, and so on, ordered by year recapture. 
- season - The season during which the observation was recorded (e.g., spring or summer).

## &#128736; Tools & Libraries Used

#### **Programming Language** : `Python 3.10+` 

#### Libraries
- `pandas & janitor` – Data manipulation & cleaning

- `plotnine` – Data Visualization

#### Environment
- `Jupyter Notebook` - Interactive analysis & documentation

- `github`


## &#129529; Workflow Implemented

The following steps were performed for this project:
1. Data Inventory  
- Checked for the missing values & duplicates.
- Checked the statistical description of the numerical columns.

2. Data Cleaning 
- Dropped missing records
- Cleaned the column headers 

3. Data Visualization  
- Visualised the multiple plots.


## 🔍 Key Insights  
- Tortoise like to recapture more during **Spring**
- It is easier to recapture Male tortoises.
- Female tortoises captured have a median body mass greater and carapace length than the male tortoises WHILE On the island, female tortoises captured have body mass and carapace lenghth similar to the male tortoises. 
- There are 44 tortoises that laid eggs on the mainland and 9 tortoises that laid eggs on the Island
- Suggested that the tortoise on the Island have less access to food than tortoises on the Mainland.
- Overall, the female tortoises that lay eggs on the island are fewer, have lesser body mass, produce smaller clutches of eggs and have low surivial rate

## &#128161; Learning Outcomes
Through this project, I demonstrated proficiency in:

#### Technical Skills
- Data cleaning.
- Data visualization (Lets-plot)
- Python programming for data science
- Jupyter Notebook documentation


#### Tools Mastered
- Python (Pandas, Janitor, Lets-plot)
- Jupyter Notebook
 

## &#128640; How to Run the Project
1. **Python Installation** (3.10 or higher)
```windows cmd
py -m python --version
```

2. **Required Libraries**
```windows cmd
py -m pip install pandas janitor lets-plot
```

#### Step-by-Step Instructions

1. **Clone/Download Repository**
- Download the project folder
- Ensure all files are in the same directory

2. **Launch Jupyter Notebook**
```windows cmd
py -m jupyter lab
```

3. **Open the Notebook**
- Open `clutch_size.csv & tortoise_body_condition.csv` In Jupyter.

4. **Run all cells at once or Run cells individually**

#### Troubleshooting

**Issue**: "File not found" error
**Solution**: Ensure `clutch_size.csv & tortoise_body_condition.csv` are in the same directory as the notebook or copy the file path with the `/`

**Issue**: Import errors
**Solution**: Install missing libraries using `py -m pip install [library-name]`


## &#128222; Contact
- **Email**: ayomideeli2002@gmail.com
- **LinkedIn**: https://linkedin.com/in/ayomide-olatunde-2859141a8
- **GitHub**: https://github.com/mideolatunde

- **Institution**: She Code Africa
- **Course**: She Code Africa Academy Program (Data Science Track)
- **Facilitator**: Ifeoma Egbogah

**#tidytuesday** 


