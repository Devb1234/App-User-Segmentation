# App User Segmentation

This project analyzes user behavior data to segment app users using clustering techniques.

## Files
- `notebook.ipynb`: Main analysis and segmentation notebook
- `userbehaviour.csv`: User behavior dataset
- `requirements.txt`: Python dependencies

## Usage
1. Install dependencies from `requirements.txt`.
2. Open `notebook.ipynb` and run the cells to perform segmentation and visualize results.

## Segmentation Approach
- Data is scaled using MinMaxScaler
- KMeans clustering is applied to segment users
- Visualizations are created using Plotly

## Output
- Segmented user groups: Retained, Churn, Needs Attention
- Interactive plots for insights
