# Restaurant Data Analysis Project

A data analytics project analyzing restaurant trends, cuisines, geographic distribution, and customer preferences using Python and Jupyter Notebooks.

## Project Name
**Restaurant Data Analysis**

## Aim
To analyze restaurant data and extract meaningful insights about cuisine preferences, geographic distribution, restaurant ratings, and service offerings to inform business decisions and understand market dynamics.

## Objective
- Analyze the top cuisines and their market share across restaurants
- Examine the relationship between online delivery availability and restaurant performance
- Study geographic distribution patterns of restaurants globally
- Investigate cuisine combinations and their impact on ratings
- Analyze restaurant chains and review patterns
- Understand price range, delivery, and booking relationships

## File Structure

```
Cognifyz program/
├── Dataset .csv                  # Restaurant dataset (9,551 records)
├── README.md                     # Project documentation
├── Task-1/
│   ├── top_cuisines.ipynb        # Analysis of top cuisine types
│   ├── price_range_distribution.ipynb
│   ├── city_analysis.ipynb
│   └── online_delivery.ipynb     # Online delivery adoption analysis
├── Task-2/
│   ├── geographic_analysis.ipynb # Restaurant location mapping
│   ├── cuisine_combination.ipynb # Cuisine pairing analysis
│   └── restaurant_ratings.ipynb
│   └── restaurant_map.html       # Interactive map of restaurant locations
└── Task-3/
    ├── restaurant_chains.ipynb   # Chain restaurant analysis
    ├── votes_analysis.ipynb      # Customer votes distribution
    └── price_delivery_booking.ipynb
```

## Project Details

### Dataset
The dataset contains 9,551 restaurant records with the following attributes:
- Restaurant ID, Name, Address
- Location: Country Code, City, Latitude, Longitude
- Cuisines offered
- Average Cost for two
- Services: Table booking, Online delivery
- Rating: Aggregate rating (scale 0-5)
- Votes: Customer review counts

### Key Findings

#### Task 1: Cuisine Analysis
- **Top 3 Cuisines:** North Indian (3,960), Chinese (2,735), Fast Food (1,986)
- Combined market share: ~91% across all restaurants
- Higher-rated cuisines (Japanese, Continental) have higher average costs

#### Task 2: Geographic & Combination Analysis
- Restaurants span global coordinates: Longitude -157.95 to 174.83, Latitude -41.33 to 55.98
- Top cities: New Delhi (5,240), Gurgaon (1,070), Noida (986)
- Single cuisine restaurants tend to have higher ratings than multi-cuisine

#### Task 3: Restaurant Services Analysis
- Only 25.7% of restaurants offer online delivery
- Delivery restaurants average rating: 3.25 vs 2.47 for non-delivery
- Strong correlation between table booking and online delivery availability

## Technologies Used
- Python 3.14.3
- Libraries: pandas, matplotlib, seaborn, folium, scikit-learn
- Jupyter Notebooks for analysis and visualization