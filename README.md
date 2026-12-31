# SpaceX Falcon 9 First Stage Landing Prediction

## Project Overview
This project is part of the IBM Data Science Professional Certificate Capstone Project. The main objective is to predict whether the first stage of a SpaceX Falcon 9 rocket will land successfully.

The project uses data science techniques, including data collection, data wrangling, exploratory data analysis, data visualization, and machine learning.

## Project Objectives
- Collect SpaceX launch data using the SpaceX REST API.
- Extract additional launch information through web scraping.
- Clean and preprocess the collected data.
- Perform exploratory data analysis using Python and SQL.
- Visualize launch data and identify important patterns.
- Build an interactive dashboard using Plotly Dash.
- Develop machine learning classification models to predict landing success.

## Project Workflow

### 1. Data Collection
- SpaceX API data collection
- Web scraping using BeautifulSoup

### 2. Data Wrangling
- Data cleaning
- Handling missing values
- Feature engineering
- Data preprocessing

### 3. Exploratory Data Analysis
- Data analysis using Python
- SQL queries for launch data analysis
- Data visualization using Matplotlib, Seaborn, and Plotly

### 4. Interactive Visualizations
- Launch site visualization using Folium
- Interactive dashboard using Plotly Dash
- Payload mass and launch outcome analysis

### 5. Machine Learning
- Data preparation and feature selection
- Classification model development
- Model evaluation using validation and test datasets
- Comparison of classification algorithms

## Technologies and Tools
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Dash
- Folium
- BeautifulSoup
- SQL
- Scikit-learn
- GitHub

## Repository Structure

```text
SpaceX-Falcon-9-First-Stage-Landing-Prediction/
│
├── Notebooks/
│   ├── Data_Collection_API.ipynb
│   ├── Web_Scraping.ipynb
│   ├── Data_Wrangling.ipynb
│   ├── EDA_SQL.ipynb
│   ├── EDA_Data_Visualization.ipynb
│   ├── Folium_Maps.ipynb
│   └── Machine_Learning_Prediction.ipynb
│
├── Dashboard/
│   ├── spacex-dash-app.py
│   ├── spacex_launch_dash.csv
│   └── dashboard_screenshot.png
│
├── Presentation/
│   ├── SpaceX_Capstone_Presentation.pptx
│   └── Data Science Capstone Project Report.pdf
│
├── README.md
└── requirements.txt
```

## Dashboard
The interactive dashboard was developed using Plotly Dash. It allows users to:
- Select different launch sites.
- View successful launches by launch site.
- Compare successful and failed launches.
- Filter launch data based on payload mass.
- Explore the relationship between payload mass and launch outcomes.

## Results and Conclusion
The project applies data science and machine learning techniques to explore SpaceX Falcon 9 launch data and predict first-stage landing outcomes. The analysis helps identify patterns and factors associated with successful landings.

## How to Run the Dashboard

1. Clone this repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

2. Navigate to the Dashboard folder:

```bash
cd Dashboard
```

3. Install the required libraries:

```bash
pip install pandas dash plotly
```

4. Run the dashboard:

```bash
python spacex-dash-app.py
```

5. Open the local URL displayed in the terminal.

## Author
IBM Data Science Professional Certificate Capstone Project
Jayodya Chathumini Karavita
## Acknowledgements
- IBM Skills Network
- SpaceX API
- Wikipedia
- IBM Data Science Professional Certificate learning materials
