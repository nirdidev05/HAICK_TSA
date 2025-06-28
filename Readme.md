# MarketPulse: Advanced Financial Prediction Solution

## Overview
Welcome to **MarketPulse**, a cutting-edge financial prediction system that secured **1st place** in the Haick25 TSA Challenge. This project leverages advanced machine learning techniques and multimodal data integration to predict financial asset prices (price1, price2, price3) by combining historical price data with processed news embeddings and sentiment analysis.



## Features
- **Advanced News Processing**: Utilizes TF-IDF embeddings with PCA dimensionality reduction to extract sentiment, volatility, urgency, and market impact from news data.
- **Enhanced Prediction Model**: Implements an `EnhancedStablePredictor` class that integrates trends, news-driven impacts, and adaptive correlations for stable and accurate predictions.
- **Validation Tools**: Includes `NewsImpactAnalyzer` and `ModelPerformanceValidator` for sensitivity analysis and regime change detection.
- **Robust Design**: Features clipping mechanisms to ensure predictions stay within realistic bounds (40% to 250% of the last known value).

