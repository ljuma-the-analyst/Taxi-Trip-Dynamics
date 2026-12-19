## Exploratory Data Analysis of NYC Yellow Taxi Trips: Demand, Fares, and Travel Patterns

### Project Overview
New York City's yellow taxi transportation system generates substantial trip-level data that can be analysed to understand travel behaviors, fare characteristics, passenger activity, and operational patterns.

Understanding these patterns can provide insights into transportation demand and highlight opportunities for improved operational planning.

This project conducts an **exploratory data analysis (EDA) of a 2017 Yellow Taxi Trip dataset**, focusing on trip distances, fare amounts, recorded tips, passenger counts, and temporal travel patterns. The analysis incorporates data validation, cleaning, descriptive statistics, and visualisation to identify patterns and potential anomalies.

The project follows **PACE framework** **(Plan, Analyse, Construct, Execute)** to provide a structured approach to data exploration, interpretation, and communication

### Recorded Tip Amounts by Vendor
![Tip Amount by Vendor](Tip%20amount%20by%20Vendor.png)

Lower recorded tip amounts occur more frequently across both vendors.
### Trip Frequency by hour of day
![Trip Frequency by hour of day](Trip%20frequency%20by%20hour%20of%20day.png)
The above Bar plot analysis reveals distinct peaks in taxi demand during morning and evening rush hours, suggesting a fleet usage pattern heavily correlated with professional commuting behaviour. The sustained activity throughout mid-day suggests an additional steady demand for urban logistics. These findings indicate that scheduling maintenance during the low-demand troughs (e.g., between 3:00 AM and 5:00 AM) would minimise impact on revenue-generating hours

### Objectives
- Assess completeness and identify records with inconsistent values.
- Evaluate trip duration, distance, and passenger-count distributions.
- Describe hourly and day-of-week trip activity.
- Explore fare amounts, total passenger charges, and recorded tipping patterns.
- Compare average distances across drop-off location identifiers.
- Summarise evidence, limitations, and operational questions for future study.

### Ethical Consideration
Although this project uses historical taxi trip records, responsible data handling and interpretation remain essential. The analysis focuses on trip-level operational characteristics rather than identifying individual passengers or drivers. Findings are presented in aggregate form to minimise potential privacy concerns.

### Key analytical findings
- Trip profile: Short-distance trips dominate the observed distance distribution, with a comparatively long tail of longer journeys.
- Timing: Pickup activity varies by hour and day; the observed sample shows relatively high activity during the middle and later parts of the week.
- Passenger charges: total_amount is right-skewed, and Thursday has the largest daily sum within the analysed sample.
- Passengers and tips: Single-passenger trips are common. A recorded zero tip does not rule out cash tipping.
- Destinations: Average trip distances differ across drop-off zone identifiers; the analysis does not measure geographical uniformity.

### Executive Summary
This exploratory analysis characterises a sample of 2017 NYC yellow taxi trips through quality checks, derived durations, and comparisons of distances, passenger counts, recorded tips, trip timing, and passenger charges. The findings describe patterns in the analysed records and suggest questions for more representative operational research; they are not evidence of causal drivers or confirmed fleet-wide performance.

### Potential Business Insights
Scheduling: Test whether the observed hourly and weekday patterns persist in a larger, representative dataset before adjusting vehicle or driver availability.
Maintenance planning: Assess whether recurring low-activity windows offer opportunities for maintenance without compromising service standards.
Trip economics: Examine long-distance trips alongside operating costs, trip types, and actual operator earnings before introducing incentives.
Tipping analysis: Stratify future recorded-tip comparisons by payment type and number of trips.
Destination analysis: Join zone identifiers to a verified zone lookup before interpreting location-specific patterns.

### Conclusions
The notebook demonstrates a structured exploratory workflow and highlights useful descriptive patterns in taxi trip records. Its strongest operational value is identifying questions for deeper analysis rather than asserting definitive policy, demand, or profitability findings.
