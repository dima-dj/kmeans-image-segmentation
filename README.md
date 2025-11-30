# K-Means Image Segmentation: Feature Engineering Comparison

This project demonstrates **K-Means clustering** for image segmentation with different feature engineering approaches, including RGB, HSV, and RGB+XY (spatial coordinates). It evaluates the impact of feature choices on clustering quality and segmentation results.

## Features

- **Multiple Feature Options**:  
  - **RGB**: Uses only the raw color values.  
  - **HSV**: Uses Hue, Saturation, and Value to better separate colors perceptually.  
  - **RGB + Coordinates (XY)**: Combines color with normalized spatial positions for improved spatial coherence in segmentation.  

- **Preprocessing**:  
  - Optional **Gaussian blur** to reduce noise and smooth the image.  
  - Optional **morphological postprocessing** to clean cluster masks and remove small artifacts.  

- **K-Means Clustering**:  
  - Supports multiple values of **K** (number of clusters).  
  - Computes **inertia** (sum of squared distances to cluster centers) and **silhouette score** (cluster separation quality).  

- **Automatic K Evaluation**:  
  - **Silhouette score** is used to evaluate cluster quality.  
  - Inertia (elbow method) provides a secondary check.  
  - Best K is selected heuristically based on silhouette scores.  

- **Visualization**:  
  - Displays original image alongside segmented results for different K values and feature types.  
  - Annotates silhouette scores for easy comparison.  

- **Analysis**:  
  - Compares clustering performance across RGB, HSV, and RGB+XY features.  
  - Helps identify which feature combination produces the most meaningful segmentation.  

## Key Takeaways

- **RGB** is simple but can produce noisy clusters if color alone is insufficient.  
