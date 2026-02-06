# Personalized Country Recommendation System

**Course:** Data Mining  
**Faculty:** CST, SEE University  
**Semester:** 6th Semester (2024/2025)

## About

This project is a personalized country recommendation system that helps users find countries matching their lifestyle preferences. We built it as our final project for the Data Mining course, and it combines machine learning techniques with a web interface to make the recommendations interactive and easy to use.

The system analyzes quality of life data from countries around the world and uses cosine similarity to match user preferences with country characteristics. Instead of just showing rankings, we wanted to create something that actually understands what matters to different people - whether that's safety, climate, healthcare, or cost of living.

## Problem Statement

Choosing a country for relocation, travel, or investment is complicated. There are so many factors to consider, and everyone has different priorities. We wanted to solve this by creating a data-driven tool that gives personalized recommendations based on what actually matters to you.

## How It Works

The recommendation engine uses **cosine similarity** to compare your preferences with country data. Here's why we chose this approach:

- It handles multiple dimensions at once (safety, healthcare, climate, etc.)
- Scale invariant - doesn't matter if factors are measured differently
- Gives interpretable scores from 0 to 1
- Fast enough for real-time recommendations

You rate different quality of life factors on a scale of 1-5, and the system calculates which countries best match your preference pattern.

## Features

- **Interactive Web Interface** - Simple sliders to input your preferences
- **Real-time Recommendations** - Get results instantly 
- **Country Clustering** - We grouped countries into 5 clusters using K-Means to find patterns
- **Detailed Analysis** - See exactly how each country scores on different factors
- **Data Visualization** - Charts and plots to explore the dataset

## Dataset

We used the `Quality_of_Life.csv` dataset which includes metrics for countries worldwide:
- Purchasing Power
- Safety
- Healthcare Quality
- Climate
- Cost of Living
- Traffic/Commute Time
- Pollution Levels

## Technical Implementation

### Libraries & Tools
- **pandas & numpy** - Data manipulation
- **scikit-learn** - Machine learning (cosine similarity, K-Means clustering, PCA)
- **matplotlib & seaborn** - Data visualization
- **Flask** - Web application backend
- **ngrok** - Public URL for testing

### Key Components

1. **Data Preprocessing** - Cleaned missing values, normalized features using MinMax scaling
2. **Feature Engineering** - Selected 7 key quality of life indicators
3. **Recommendation Engine** - Custom class using cosine similarity
4. **Clustering Analysis** - K-Means with k=5, visualized using PCA
5. **Web Application** - Flask backend with responsive HTML/CSS/JS frontend

## Running the Project

The entire system is in a Jupyter notebook (`personalized-country-recommender.ipynb`). Just run all cells in order:

1. Load and clean the data
2. Normalize features
3. Build the recommendation engine
4. Create the Flask app
5. Launch with ngrok (optional for public access)

Once running, open the URL in your browser and start rating your preferences!

## Results

The system successfully recommends countries based on user input. During testing, we found that:
- Countries cluster naturally into regions with similar characteristics
- The similarity scores accurately reflect preference matching
- Users can explore different preference combinations easily

## What We Learned

This project taught us a lot about real-world data mining:
- How to handle messy data with missing values
- The importance of feature normalization
- How cosine similarity works in practice
- Building end-to-end ML applications with web interfaces
- Working with clustering algorithms and interpreting results

## Future Improvements

If we had more time, we'd add:
- More quality of life factors (education, culture, job market)
- Filtering options (by region, language, etc.)
- User accounts to save preferences
- Comparison view for multiple countries
- Better visualizations of why each country was recommended

## License

This project was created for educational purposes as part of university coursework.