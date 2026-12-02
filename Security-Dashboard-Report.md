# Task 5: Security Monitoring Dashboard Using Elastic

## 1. Introduction

The purpose of this project is to create a Security Monitoring Dashboard using Elastic Security and Kibana.

The dashboard provides a visual representation of security-related events collected in the Elastic environment. It helps security analysts monitor event activity, understand event categories, and identify which hosts are generating events.

## 2. Objective

The main objectives of this task are:

- To create visualizations using Elastic Lens.
- To monitor security events over a selected time period.
- To understand the distribution of events by category.
- To identify hosts generating security events.
- To combine multiple visualizations into one dashboard.

## 3. Tools Used

- **Elastic Security:** Security monitoring and event data.
- **Kibana:** Dashboard creation and data visualization.
- **Lens:** Point-and-click visualization editor.

## 4. Visualizations Created

Three visualizations were created using the Security solution default data view.

### 4.1 Security Event Activity Over Time

This visualization displays the number of security events over time.

- Horizontal axis: `@timestamp`
- Vertical axis: Count of records
- Time range: Last 30 days

**Purpose:** To understand event activity over time and observe changes in the number of recorded events.

### 4.2 Security Events by Category

This visualization displays security events grouped by their categories.

The observed categories include:

- IAM
- Configuration
- Process
- Authentication
- Network
- File
- Driver

- Data field: `event.category`
- Metric: Count of records
- Visualization: Donut chart

**Purpose:** To understand the distribution of security events across different categories.

### 4.3 Security Events by Host

This visualization displays the number of events associated with different hosts.

- Data field: `host.name`
- Metric: Count of records
- Visualization: Bar chart

**Purpose:** To identify which hosts are generating security events and compare their event counts.

## 5. Dashboard Creation

All three visualizations were added to a single dashboard named:

**Security Monitoring Dashboard**

The dashboard provides a combined view of:

1. Security event activity over time.
2. Security events by category.
3. Security events by host.

The dashboard time range was set to Last 30 days.

## 6. Results

The dashboard was successfully created using Elastic and Kibana.

The selected time range displayed 498,670 records in the initial event activity visualization.

The dashboard provides a clear overview of security event activity and helps organize security information into meaningful visual representations.

## 7. Conclusion

This task provided practical experience in creating visualizations and dashboards using Elastic Lens.

By combining event activity, event categories, and host-based visualizations, a Security Monitoring Dashboard was created to support security monitoring and analysis.

This project demonstrates the importance of data visualization in understanding security events and presenting monitoring information in an organized manner.
