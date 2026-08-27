# 📦 Global Supply Chain Shipment Pricing & Delivery Analysis

## 📌 Project Overview
This project analyzes international medical supply chain shipments to evaluate cost efficiency across various transportation modes and measure global delivery performance compliance.

## 🔗 Dataset Source
* **Dataset Name:** Supply Chain Shipment Pricing Data
* **Source Platform:** [Kaggle - Apoorv Vatsky](https://www.kaggle.com/datasets/apoorvwatsky/supply-chain-shipment-pricing-data)

## 🛠️ Tools & Technologies Used
* **Data Manipulation & Analysis:** Python (Pandas, NumPy)
* **Data Visualization:** Python (Matplotlib, Seaborn)

## 📊 Key Findings & Insights
1. **Shipping Cost by Mode:** *Air Charter* represents the highest average freight cost ($21,052), while *Truck* and standard *Air* shipments offer significantly lower average costs (~$10,100 to $10,400).
2. **Delivery Performance:** The global supply chain achieved an **88.5% on-time delivery rate**.
3. **Delay Severity:** For the **11.5%** delayed shipments, the average delay duration reached **21.4 days**, highlighting significant operational bottlenecks in cross-border logistics.

## 📁 Project Structure
* `data/`: Contains raw CSV data files (excluded via `.gitignore`).
* `output/`: Contains exported charts, including `avg_cost_by_shipment_mode.png`.
* `supply_chain_analysis.ipynb`: Jupyter Notebook containing data cleaning, cost analysis, and delivery timing logic.