# Assignment 2: 

In this assignment we want to continue with the idea of Transportation Cost Estimation and Forecasting task from the previous assignment. In the first assignment we focused on the essential context, but now we want to apply this to given transaction data. We have this dataset from a data partner at the request of our main stakeholder, the director of supply chain. 

## Data
The provided data contained the following features and observations: 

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
- region: the big transportation regions, including the following levels:
    - "AMER": North, Central, and South America
    - "APAC": Asia Pacific region
    - "EMEA": Europe, the Middle East, and Africa
- destination: the destination city
- shipping_date: The YYYY-MM-DD date of shipment
- invoice_date: The YYYY-MM-DD date of the invoice received
- usda_invoice_amount: US Dollar adjusted invoice

## Goal:
Our goal is to discover and visualize historical findings within this data set that answers the following questions: 
1. Which manufacturing site has placed the most transportation tasks?
1. Does the answer change when you break the visualization down by region?
1. Which transportation mode has been utilized the most?
1. How is delay distributed across regions? How about across Sites?
1. Is there a relationship between the delay feature and invoice amount? Does this relationship hold across different regions? How about different manufacturing sites?
1. What is the distribution of delay across different transportation modes?
1. Lastly, is there seasonality for invoice cost amounts over the time recorded?

## This Repository
- The raw data and meta data can be found within the "Data" folder. 
- These questions are explored and answered within python notebook. This notebook can be found in the "Notebook" folder.
- To view the images generated from the notebook, please view the "Plots/Images" folder. 

## Source
This data was provided from the Master of Science Business Analytics program, OM621 Advanced Visual Analytics course. 
