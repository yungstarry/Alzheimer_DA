# Alzheimer’s Disease Data Insights

![Dashboard](az.png)

## Introduction
This project analyzes MRI images related to Alzheimer’s Disease.  
The dataset contained only images.  
Python was used to extract data from images.  
Power BI was used for visualization and analysis.  

## About the Data
Source: Kaggle Alzheimer’s MRI Image Dataset.  
Format: Image files categorized by labels.  
Labels included NonDemented, MildDemented, ModerateDemented, and VeryMildDemented.  

## Methodology

### Data Collection
Images downloaded from Kaggle.  
Data organized by class labels.  

### Data Cleaning & Transformation
Python scripts processed the images.  
Extracted values included pixel intensity, entropy, edge density, and brightness.  
Data exported into structured CSV for analysis.  

### Exploratory Data Analysis
Analyzed key metrics from images.  
Grouped values by dementia stage.  

### Visualization
Used Power BI for dashboards.  
Compared healthy scans and diseased scans.  
Displayed statistical measures across categories.  

### Statistical Analysis
Calculated mean, standard deviation, entropy, and pixel intensity distributions.  
Compared central brightness and disorder progression levels.  

### Interpretation & Recommendations
Higher entropy and pixel variance aligned with advanced dementia stages.  
Radiance and brightness differences provided insights into disease progression.  

## Data Structure Image
![Data Structure](structure.png)

## Data Model Overview
![Data Model](model.png)

## Analysis
The dataset provided measurable differences between dementia stages.  
Mean pixel intensity was lower for diseased scans.  
Entropy increased with higher disorder levels.  
Edge density and brightness variation correlated with disease progression.  

## Dashboards
![Dashboard](az0.png)
![Dashboard](az1.png)

## Insights
- Healthy scans showed higher brightness stability.  
- Diseased scans had higher entropy and irregular patterns.  
- Central brightness values differed significantly by label.  
- Structural clarity reduced in diseased scans.  

## Recommendations
- Use extracted image metrics for early detection support.  
- Train classification models using these features.  
- Extend analysis with time-series patient data.  
- Combine with clinical records for stronger diagnostic tools.  

[Click here to interact with the Dashboard on Power Bi Service](https://app.powerbi.com/view?r=eyJrIjoiYTE3OTJiNjItZDcwOC00ZDEyLWI1NzYtNTBjMjVmNzhiZTFlIiwidCI6IjhmNzg3ODg0LTA2MTctNDEzMi05MzFhLTQyYjljM2ViNjM3YiJ9)