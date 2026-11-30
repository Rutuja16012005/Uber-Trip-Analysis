# Uber-Trip-Analysis

# Uber Trip Analysis | Power BI Dashboard

## Project Overview
This project analyzes Uber trip data to understand booking trends, revenue, and trip efficiency.
The dashboard is built on Uber trip data for June 2024 (01-06-2024 to 30-06-2024).

## Dataset
- **File:** Uber_Trip_Details.xlsx
- **Sheet:** Trip Details
- **Total Rows:** 1,03,728 Trips
- **Columns:** Trip ID, Pickup Time, Drop Off Time, passenger_count, trip_distance, PULocationID, DOLocationID, fare_amount, Surge Fee, Vehicle, Payment_type

## Tools & Technologies Used
- **Power BI Desktop** - Dashboard and Data Visualization
- **DAX (Data Analysis Expressions)** - KPIs and Dynamic Measures
- **Power Query** - Data Cleaning and Transformation
- **Data Modeling** - Inactive Relationship (Pickup vs Drop-off Location)
- **Excel / CSV** - Raw Data Source
- **Bookmarks & Buttons** - Data Details, Clear Slicers, View Full Data

## Key Metrics (KPIs)
- **Total Bookings:** 104K
- **Total Booking Value:** $1.55M
- **Total Trip Distance:** 349K miles
- **Average Trip Distance:** 3 miles
- **Average Booking Value**
- **Average Trip Time**

## Dashboard Pages

### 1. Overview Analysis
- Booking analysis by Payment Type (Card, Cash, Wallet)
- Booking analysis by Trip Type (Day / Night)
- Total Bookings by Day
- Vehicle Type Analysis - Matrix View with Conditional Formatting
- Location Analysis - Most Frequent Pickup / Drop-off, Farthest Trip, Top 5 Locations
- Dynamic Title, Slicers (Date, City), Tooltips

### 2. Time Analysis
- Global Dynamic Measure Selector - Total Bookings / Total Booking Value / Total Trip Distance
- Analysis by Pickup Time (10-Minute Intervals) - Area Chart
- Analysis by Day Name - Line Chart
- Analysis by Hour and Time - Heatmap (Matrix Grid)

### 3. Details Tab
- Detailed Grid Table with Key Fields
- Drill-Through Functionality
- View Full Data Bookmark

## Key Features
- Disconnected Table used for Measure Selector
- USERELATIONSHIP used to activate Inactive Relationship
- Clear Filters Button
- Data Details Bookmark
- Dynamic Title and Tooltips

## Key Insights
- Identified peak booking hours and days
- High-demand locations can be used to improve driver availability
- Vehicle preference varies by location



![Overview](overview.png)

![Time Analysis](time.png)

![Details Analysis](details.png)

