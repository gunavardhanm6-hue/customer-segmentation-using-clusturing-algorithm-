Skip to content
fayiz77
Customer-segmentation-using-Clustering-algorithm
Repository navigation
Code
Issues
Pull requests
Actions
Projects
Wiki
Security
Insights
Settings
Owner avatar
Customer-segmentation-using-Clustering-algorithm
Public
fayiz77/Customer-segmentation-using-Clustering-algorithm
Go to file
t
Name		
fayiz77
fayiz77
Add customer segmentation pipeline with K-Means
60a9221
 · 
last week
README.md
Update README.md
last week
code
Add customer segmentation pipeline with K-Means
last week
Repository files navigation
README
Customer-segmentation-using-Clustering-algorithm
Customer Segmentation using Clustering Algorithms
📌 Project Overview
This project focuses on grouping customers into distinct segments based on their purchasing behavior and demographics. By identifying these clusters, businesses can create targeted marketing strategies and improve customer retention.

🚀 Key Features
Data Preprocessing: Handled missing values, scaling, and feature engineering.
Exploratory Data Analysis (EDA): Visualized distributions and correlations using Seaborn and Matplotlib.
Clustering Algorithms: Implemented K-Means, Hierarchical Clustering, or DBSCAN.
Optimal Cluster Selection: Used the Elbow Method and Silhouette Scores to find the best 
K
 value.
🛠️ Tech Stack
Language: Python
Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
Tools: Jupyter Notebook, Git
🧪 Technical Implementation
This project implements a complete pipeline to segment 2,138 customers based on 15 psychographic variables (e.g., brand loyalty, health consciousness, and tech-savviness).

Key Workflow:
Mock Data Generation: Simulated customer personas (Traditionalist, Modern Spender, Value Seeker, and Skeptic) with Gaussian noise to mimic real-world survey data.
Dimensionality Reduction: Utilized PCA (Principal Component Analysis) to project 15D data into 2D for cluster visualization.
Clustering: Applied K-Means Clustering with StandardScaler to ensure feature parity.
Statistical Validation: Replicated research-grade validation using One-Way ANOVA to rank variables by their "F-Statistic" (identifying which features most effectively separate the segments).
Visualization Dashboard:
The script generates a three-part diagnostic dashboard:

PCA Scatter Plot: Visualizes the spatial separation of clusters.
ANOVA Bar Chart: Ranks features by statistical significance.
Profile Plot: Compares the mean ratings (1-5) across clusters to define "Archetypes."
📊 Results
The model successfully identified [Number] distinct customer segments, such as "High-Spenders" and "Budget-Conscious" customers.

📂 How to Run
Clone the repo: git clone https://github.com/your-username/customer-segmentation.git
Install dependencies: pip install -r requirements.txt
Run the notebook: jupyter notebook
About
No description, website, or topics provided.
Resources
 Readme
 Activity
Stars
 0 stars
Watchers
 0 watching
Forks
 0 forks
Releases
No releases published
Create a new release
Packages
No packages published
Publish your first package
Contributors
1
@fayiz77
fayiz77 Fayiz arfah
Footer
© 2026 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Community
Docs
Contact
Manage cookies
Do not share my personal information
