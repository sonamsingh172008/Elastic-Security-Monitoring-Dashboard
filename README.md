# Elastic Security Monitoring Dashboard

## Project Overview

This project demonstrates the creation of a Security Monitoring Dashboard using Elastic Security, Kibana, and Lens visualizations.

The dashboard provides a visual overview of security events, their categories, and the hosts generating those events.

## Objectives

- Create security visualizations using Elastic Lens.
- Monitor security events over time.
- Analyze events based on their categories.
- Identify hosts generating security events.
- Combine visualizations into a single dashboard.

## Tools Used

- Elastic Security
- Kibana
- Elastic Lens

## Visualizations

Three visualizations were created:

### 1. Security Event Activity Over Time
Displays the number of security events over time using the `@timestamp` field.

### 2. Security Events by Category
Displays security events grouped by categories such as IAM, configuration, process, authentication, network, file, and driver.

### 3. Security Events by Host
Displays the number of events associated with different hosts using the `host.name` field.

## Dashboard

All three visualizations were combined into one dashboard named **Security Monitoring Dashboard**.

The dashboard uses a Last 30 days time range.

## Screenshots

Project screenshots are available in the `screenshots/` folder.

## Project Report

For detailed documentation, see [Task-5-Security-Dashboard-Report.md](Task-5-Security-Dashboard-Report.md).

## Conclusion

This project provided practical experience in creating security visualizations and dashboards using Elastic. It demonstrates how event data can be organized into meaningful visual representations to support security monitoring and analysis.
