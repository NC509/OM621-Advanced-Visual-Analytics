# Assignment 3
In this assignment we want to create an interactive Transportation Cost Estimation and Forecasting dashboard in Microsoft Power Bi. The data used is not the same as last time, but it is a similar transportation invoice data set. 

## Data - three data sets

### 1. **tr_data_22_24** - transaction data from 2022 - 2024

- site: a four-character code for the manufacturing site.
- mode: the primary mode of transportation, including the following levels:
    - "exp_air": Expedited Air
    - "std_air": Standard Air
    - "full_container_load": Full Container Load
    - "less_container_load": Less Than Container Load
    - "truck_load": Full Truck Load
    - "less_truck_load": Less Than Truck Load
    - "parcel_grund": Parcel Ground
    - "parcel_air": Parcel Air
    - "other"
- division: a four-character code for division identification. 
- region: The big transportation regions, including the following levels:
    - "AMER": North, Central, and South America
    - "APAC": Asia Pacific region
    - "EMEA": Europe, the Middle East, and Africa
- destination: the destination city
- shipping_date: The YYYY-MM-DD date of shipment
- invoice_date: The YYYY-MM-DD date of the invoice received
- usda_invoice_amount: US Dollar adjusted invoice

### 2. **site_data** - contextual data based on sites.

- manufacturing_site: a four-character code for the manufacturing site.
- city: city locations of site.
- country: country locations of site.
- access_to_tms: assuming this is access to treasury management system.
- shipping_options: options for shipping to customer or distribution center. 
- parcel_1st_choice: 1nd option for parcel's transportation service.
- parcel_2nd_choice: 2nd option for parcel's transportation service. 
- measurement_units: metrics of measurements.
- currency: currency for that site. 

### 3. **division_data** - contextual data based on the divisions.

- division_code: a four-character code for division identification. 
- division_name: name of division based on identification code. 


## Goal
Our goal is to make an intractable dashboard containing four pages that show the analysis and understanding of this transportation data. 
These pages are the following: 

#### Overview: 
- This page displays total costs and average delays across manufacturing sites through carded visuals. 
- Additionally, there is a column chart visual displaying the invoice amounts per modes of transpiration by the region delivered.
- All pages allow the user to filter the year, divisions, sites, destinations, and modes for further analysis. 

#### Delay Analysis: 
- This page shows the average delay by mode of transportation, counts of days delayed by modes of transportation, and the average delay by months based on the mode type.

#### Forecasting by Mode: 
- This page shows the forecast of invoice costs for year 2025. This forecast can be viewed in different ways of modes of transportation, divisions, sites, and destinations.  

#### Data, Terms, & Conditions: 
- Lastly, this page shows the overview of this dashboard, the source, helpful resources used to make the dashboard, and the glossary of features shows. 

## This repository 
- The raw data excel files are under the "Data" folder.
- To view the dashboard please open the "Power BI Dashboard" folder.
  - In this folder, you can view the dashboard through images, or click on the link to view the published version on Power Bi Service.

## Dashboard Overview
<img width="1341" height="757" alt="image" src="https://github.com/user-attachments/assets/f2f1cd3b-6442-4add-bf03-16ce3727a77d" />



