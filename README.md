# Real-World E-Commerce Logistics Analytics & Predictive ML Pipeline

##  Project Overview
This project leverages the real-world Olist Brazilian E-Commerce dataset (containing 90,000+ relational transactional records) to locate operational fulfillment delays and train an advanced machine learning classification algorithm to predict shipment latency before orders leave a fulfillment center.

##  Tech Stack & Skills Demonstrated
- **Data Engineering:** SQL, SQLite3 (Relational Schema Queries, Multi-table Joins)
- **Advanced Querying:** SQL Window & Temporal Functions (`julianday`, `CASE WHEN`, Aggregations)
- **Data Manipulation & Viz:** Pandas, Matplotlib (Object-Oriented Subplots, Custom Layouts)
- **Machine Learning:** Scikit-Learn (Logistic Regression, `train_test_split`, Binary Classification)

##  Core Milestones & Business Value Delivered
1. **Logistics Health Assessment:** Structured temporal SQL queries to convert raw timestamps into operational day intervals, pinpointing a critical logistics bottleneck where **8.11% of all customer orders arrive late**.
2. **Executive Data Visualization:** Engineered an optimized, presentation-ready dashboard visualization segmenting on-time versus late fulfillment percentages for corporate stakeholders.
3. **Predictive Analytics Engine:** Evaluated transaction pricing and freight financial variables to train a classification workflow, successfully forecasting shipping latency with a **92.06% model prediction accuracy score**.

##  How To Run the Notebook
1. Open the `.ipynb` notebook file inside any Jupyter environment, Kaggle Notebooks, or Google Colab.
2. Ensure you have the `olist.db` SQLite database file attached to your workspace input directory.
3. Run the cells sequentially to reproduce the analytics schema, data visualization, and linear classification models.
