# 🔭 Space Data Explorer: Exoplanet Discovery Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-purple)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

This project explores NASA's Exoplanet Archive dataset to analyze patterns in the discovery and characteristics of planets outside our solar system.

Using Python-based data analysis tools, the project investigates how exoplanet discoveries have evolved over time, how astronomers detect distant planets, and how planetary properties relate to their host stars.

The goal of this project is to practice **exploratory data analysis (EDA)** while working with real astronomical data.

## Dataset

The dataset comes from **NASA's Exoplanet Archive**, which contains information about confirmed exoplanets and their host stars.
The dataset used in this project is available at:
https://www.kaggle.com/datasets/kaggleprollc/planetary-systems-dataset-nasa

Download the dataset and place it inside the `data/` folder before running the notebook.

## Project Workflow

The analysis follows a typical data science exploratory workflow:

1. Dataset overview and structure inspection  
2. Data cleaning and handling missing values  
3. Exploratory data analysis  
4. Visualization of distributions and relationships  
5. Correlation analysis between planetary and stellar properties  
6. Interpretation of key patterns

## Visualizations

The project includes multiple visualizations exploring different aspects of exoplanet discovery.

1. Exoplanet Discoveries Over Time
Shows the rapid increase in discoveries after 2010 due to missions like Kepler.

2. Discovery Methods
Highlights how the **Transit Method** dominates modern exoplanet detection.

3. Planet Size and Mass Distributions
Explores the diversity of planetary sizes and masses found across different star systems.

4. Distance of Planetary Systems
Demonstrates how observational limits influence which planetary systems we can detect.

5. Planet Mass vs Orbital Period
Reveals patterns such as **hot Jupiters**, massive planets orbiting very close to their stars.

6. Stellar Temperature vs Planet Mass
Shows the diversity of planetary systems across different stellar environments.

7. Correlation Heatmap
Summarizes relationships between planetary and stellar properties.

## Tools and Libraries

The project was implemented using:
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Insights

Some key observations from the analysis include:
- Exoplanet discoveries increased dramatically after 2010 due to space telescope missions.
- The **Transit Method** accounts for the majority of detected planets.
- Many detected planets fall into the **super-Earth** or **mini-Neptune** categories.
- Detection methods are biased toward planets orbiting relatively nearby stars.
- Planetary systems show significant diversity in orbital characteristics and host star properties.

