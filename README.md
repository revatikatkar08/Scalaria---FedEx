# Scalaria---FedEx
FedEx Logistics: Shipment Delivery and Cost Analysis

Author: Revati Katkar

EDA of FedEx Logistics case study data covering 10,324 shipment lines. Includes data cleaning, 15 visualisations, a presentation and an interactive dashboard on delivery delays, freight and insurance costs. Finds 88.5% of lines were on time and suggests ways to improve delivery and control costs. Built with Python, Pandas and Seaborn.


Overview -->
Exploratory Data Analysis (EDA) of case study data with 10,324 shipment line items, mainly HIV medicines and test kits, delivered between 2006 and September 2015.

Objective -->
To find what affects on-time delivery and logistics cost, and suggest improvements.


Work Done -->
Cleaned and prepared the raw data
Created 15 visualisations with insights
Built a presentation and an interactive dashboard


Key Findings -->
1. 88.5% of shipment lines were delivered on time
2. Ocean (82.5%) and truck (83.9%) were less punctual than air (90.4%)
3. Orders from the Regional Distribution Centre were on time 82.8% of the time
4. Congo DRC, Mozambique and Zambia were weakest among countries with 100+ lines
5. Air freight had the highest cost per kg


Recommendations -->
Improve dispatch at the Regional Distribution Centre
Add buffer time for weak countries and slower modes
Move planned, non-urgent cargo from air to cheaper modes
Raise early alerts for shipments at risk

Tools Used -->
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook


Files -->
       File	                                    Description
FedEx_EDA_Project.ipynb     	            Code, charts and insights
SCMS_Delivery_History_Dataset.csv	        Raw dataset
FedEx_SCMS_Cleaned.csv	                  Cleaned dataset
FedEx_EDA_Presentation.pptx	              Project presentation
FedEx_Dashboard.html	                    Interactive dashboard (download and open in a browser; needs internet)
requirements.txt	                        Python libraries needed


<img width="612" height="457" alt="image" src="https://github.com/user-attachments/assets/74af069d-d709-41e2-a6a6-77c73139d440" />


How to Run -->
1. Download or clone this repository.
2. Open a terminal (or Anaconda Prompt) in the project folder.
3. Install the libraries: pip install -r requirements.txt
4. Start Jupyter: jupyter notebook
5. Open FedEx_EDA_Project.ipynb.
6. Select Kernel → Restart & Run All.

