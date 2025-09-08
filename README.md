FMCG Competitor Price Monitoring and Analytics Dashboard

Project Overview

This project delivers an automated competitor price and promotion monitoring solution for the FMCG retail sector, designed around Unilever brands (Dove, Persil, etc.) and their competitors. The system collects and analyzes daily product data from Amazon UK and Tesco, transforming raw web data into actionable insights. The project demonstrates how data engineering, analytics, and visualization can be combined to support pricing, promotion, and availability decisions for category managers and sales teams in a highly competitive retail environment.


Objectives
	•	Automate competitor price monitoring across key FMCG categories.
	•	Capture base price, promotional price, availability, and stock counts for 40+ SKUs.
	•	Compute unit price metrics, promotion depth, and stock flags to enable fair comparisons.
	•	Build an interactive Power BI dashboard to visualize pricing trends, promotion intensity, and stock risks.
	•	Provide business-ready insights to support strategic decisions and reduce manual competitor tracking effort.

Methodology
	1.	Data Collection:
	•	Web scraping using Python (Requests, BeautifulSoup) from Amazon UK and Tesco.
	•	Daily retrieval of product details including pricing, promotions, and availability.
	2.	Data Processing:
	•	Cleaning and transformation using Pandas.
	•	Calculation of unit price (e.g., £ per 100ml, £ per wash), promotion depth (%), and low stock alerts.
	3.	Data Storage:
	•	Structured CSV outputs for historical logging and analysis.
	4.	Visualization:
	•	Development of a Power BI dashboard with pages for Overview, Pricing & Promotions, and Stock & Availability.
	5.	Insights & Recommendations:
	•	Identification of competitor price gaps, promo coverage, and stock availability trends.
	•	Strategic recommendations for pricing adjustments and promotional planning.

Key Deliverables
	•	Python Scraper: Automated script for data extraction and processing.
	•	Data Outputs: Structured CSV datasets with historical logs and alerts.
	•	Power BI Dashboard: Interactive visuals for pricing, promotions, and stock monitoring.
	•	Business Presentation Deck: Executive summary of findings and recommendations.

🖥Dashboard Insights

The Power BI dashboard provides:
	•	KPI Overview: % SKUs on promotion, average unit price, % SKUs out of stock.
	•	Trend Analysis: Daily price changes by brand and retailer.
	•	Promotion Insights: Promo coverage, discount depth, and retailer comparison.
	•	Competitive Benchmarking: Price gaps between Amazon and Tesco.

<img width="1241" height="698" alt="Screenshot 2025-09-02 at 20 55 34" src="https://github.com/user-attachments/assets/718d8cdb-3051-4b72-a7ee-4a7bc33a8fd0"/>



Tech Stack
	•	Python: Requests, BeautifulSoup, Pandas, lxml
	•	Power BI: Interactive dashboarding and business storytelling
	•	Data Storage: CSV (structured logs)
	•	Version Control: GitHub for reproducibility and sharing

Skills Demonstrated
	•	Web Scraping & Data Automation
	•	Data Cleaning & Transformation (Pandas)
	•	Pricing & Promotion Analytics
	•	Competitor Benchmarking & Retail Intelligence
	•	Dashboard Design & Visualization (Power BI)
	•	Business Insights & Storytelling

Future Enhancements
	•	Extend monitoring to Sainsbury’s and Asda for broader market coverage.
	•	Automate scheduling with Airflow/Cron for near real-time updates.
	•	Incorporate price elasticity modeling to estimate sales impact.
	•	Use NLP techniques to classify and track promotion types (e.g., BOGO, bundles).
