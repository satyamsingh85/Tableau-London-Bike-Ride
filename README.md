# London Bike Rides Analysis Dashboard

A Tableau dashboard designed to analyze and visualize London bike rides data, focusing on moving averages over time and environmental factors like temperature and wind speed.

## 📊 Project Overview

This dashboard helps users understand ridership trends in London by applying data analytics techniques such as moving averages and density heatmaps. It provides actionable insights into how weather conditions influence public cycling behavior.

---

## 🛠️ Key Features

* **KPI Summary**: Displays total bike rides dynamically based on selected timelines.
* **Moving Average Trend Line**: Visualizes a 2-week moving average of rides over a multi-year period to identify seasonality and long-term trends.
* **Interactive Parameters**: Allows users to dynamically change the moving average duration and period directly from the dashboard.
* **Temperature vs. Wind Heatmap**: A multi-dimensional cross-tab heatmap correlating wind speed (kph) and temperature (°C) against total ride volume to pinpoint optimal riding conditions.

---

## 💻 Tech Stack & Tools

* **Data Visualization**: Tableau Public / Tableau Desktop
* **Data Sources**: London Bike Sharing Dataset (e.g., Kaggle)
* **Key Analytical Functions**: Window Calculations (Moving Average), Parameter Controls, Heatmap Matrix.

---

## 📁 Repository Structure

```text
├── README.md               # Project documentation
├── London_Bike_Rides.twbx  # Tableau Packaged Workbook file
└── datasets/               # Folder for source data (optional)
```

---

## 🚀 How to View the Dashboard

1. **Tableau Public**: [Insert your Tableau Public link here]
2. **Local Desktop**: 
   * Download the `.twbx` file from this repository.
   * Open it using **Tableau Desktop** or **Tableau Reader**.

---

## 📈 Key Insights from Visuals

* **Seasonality**: Bike rides spike dramatically during summer months (June–August) and drop significantly during winter.
* **Weather Preferences**: Higher ridership is concentrated in moderate temperatures (14.3°C to 17.9°C) combined with low-to-moderate wind speeds (10.7 kph to 17.9 kph).

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

---

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.
