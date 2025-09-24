# UPI Transactions Dashboard

### Dashboard Link : https://app.powerbi.com/groups/me/reports/

## Problem Statement

This dashboard provides a comprehensive analysis of UPI (Unified Payments Interface) transactions. The primary goal is to uncover patterns and trends in transaction data to understand user behavior and system performance. It helps in identifying key metrics such as total transaction volume, success rates, popular payment methods, and high-traffic merchants. By analyzing this data, we can identify peak transaction times, preferred banks, and the demographic distribution of users, which can help in optimizing services and marketing strategies.

The dashboard reveals a transaction success rate of approximately 67.5%, indicating that nearly one-third of transactions are either failing or pending. This is a critical area for investigation to improve system reliability and user experience.


### Steps followed 

- Step 1: Load the dataset, a CSV file named UPI Transactions.csv, into Power BI Desktop.

- Step 2: Open the Power Query Editor. In the 'View' tab, enable "Column Quality," "Column Distribution," and "Column Profile" to check for any inconsistencies, errors, or empty values in the dataset.

- Step 3: Ensure that column profiling is based on the entire dataset to get an accurate overview of the data quality.

- Step 4: The data was observed to be clean, with appropriate data types assigned to each column. No significant errors or missing values required treatment.

- Step 5: In the report view, a custom theme was applied from the 'View' tab to ensure a consistent and visually appealing design.
 - Total Transaction Amount 

- Step 6: Added visual filters (Slicers) for key dimensions: Transaction Type, BankNameSent, City, and Gender to allow for interactive data exploration.

- Step 7: Created four Card visuals to display key performance indicators (KPIs):

- Average Transaction Amount
![Snap_Count](https://github.com/user-attachments/assets/c4219cac-8a57-4983-892c-c04e220ee454)

- Step 8: Added a variety of charts to visualize the data from different perspectives:

A Donut Chart to show the proportion of transaction amounts by PaymentMethod (UPI ID, QR Code, Phone Number).

A Pie Chart to visualize the distribution of transactions by Status (Success, Failed, Pending).

- Average Amount status 
![Amount_status](https://github.com/user-attachments/assets/acd2566a-9f7e-4002-ae36-7c9232672cb3)

Bar Charts to compare the Amount by Gender and Amount by BankNameSent.

A Treemap to display the Amount transacted with different MerchantName.

A Map visual to show the geographical distribution of transaction Amount by City.

Line Charts to analyze trends of Amount over TransactionDate and TransactionTime.

- Step 9: Created new measures using DAX to calculate the main KPIs.

Total Amount:

Code snippet

             Total Amount = SUM('UPI Transactions'[Amount])
Total Transactions:

Code snippet

            Total Transactions = COUNT('UPI Transactions'[TransactionID])
Success Rate:

Code snippet

     Success Rate = CALCULATE(COUNT('UPI    Transactions'[TransactionID]), 'UPI Transactions'    [Status] = "Success") / COUNT('UPI Transactions'[TransactionID])
Step 10: Added a title and descriptive labels for all visuals to make the dashboard easy to understand.

Step 11: The final report was published to the Power BI Service to enable sharing and collaboration
 
![Publish_Message]

# Snapshot of Dashboard (Power BI Service)

![dashboard_snapo](https://github.com/user-attachments/assets/e9e214fa-0160-49f3-865b-d5be891e4105)

 # Report Snapshot (Power BI DESKTOP)
![Dashboard_upload]( https://github.com/user-attachments/assets/f2740478-b1a7-4e3b-a490-c8db4793d214)

# Insights

Insights
This single-page report provides several key insights into the UPI transaction data:

- [1] Key Performance Indicators (KPIs)
Total Transaction Amount: A total of ₹2.2 Million was transacted.

Total Transactions: There were a total of 618 transactions.

Success Rate: 67.48% of transactions were successful, highlighting a need to investigate the 32.52% of failed and pending transactions.

Average Transaction Amount: The average amount per transaction was ₹3.5k.

- [2] Transaction Analysis
Transaction Status: While a majority of transactions were successful, a significant portion failed or remained pending, which could impact user trust.

Transaction Type: The volume of Payments is significantly higher than that of Transfers.

Payment Methods: UPI ID is the most popular payment method by transaction amount, followed by QR Code and Phone Number.

- [3] Customer and Merchant Insights
Top Banks: SBI Bank, HDFC Bank, and ICICI Bank are the top three banks from which transactions were initiated.

Gender-based Analysis: The total transaction amount from males is slightly higher than that of females.

Top Merchants: Amazon, Flipkart, and Zomato are the merchants with the highest transaction volumes, indicating strong user engagement in e-commerce and food delivery.

Geographical Trends: Transactions are spread across major cities like Mumbai, Delhi, and Bangalore, with the map visual showing hotspots of activity.

- [4] Time-based Trends
The line chart for "Amount by time" shows that transaction activity peaks during the afternoon and evening hours, which could be a crucial time for ensuring system stability.
