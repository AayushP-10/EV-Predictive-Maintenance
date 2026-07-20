# EV Predictive Maintenance

![Snowflake](https://img.shields.io/badge/Data%20Platform-Snowflake-blue.svg)
![Snowflake Cortex](https://img.shields.io/badge/AI-Snowflake%20Cortex-purple.svg)
![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![SQL](https://img.shields.io/badge/Language-SQL-orange.svg)
![Streamlit](https://img.shields.io/badge/Application-Streamlit-red.svg)

EV Predictive Maintenance is a Snowflake-based data and AI application for monitoring electric-vehicle telemetry, identifying abnormal operating conditions, estimating failure risk, and generating maintenance recommendations.

The system processes battery, motor, and vehicle-usage signals to calculate explainable health metrics, classify maintenance risk, estimate remaining useful life, and provide natural-language insights through Snowflake Cortex AI. The results are presented through an interactive Streamlit dashboard for fleet and maintenance teams.

> **Project attribution:** This repository documents my completed hands-on implementation of the open-source [Snowflake EV Predictive Maintenance](https://github.com/vmgit0/Snowflake-EV-Predictive-Maintenance) project. I completed the workflow to understand Snowflake data modeling, telemetry analytics, predictive-maintenance logic, Cortex AI integration, and Streamlit application development.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Solution Architecture](#solution-architecture)
- [Core Capabilities](#core-capabilities)
- [Technology Stack](#technology-stack)
- [Dataset](#dataset)
- [Data Workflow](#data-workflow)
- [Vehicle Health Metrics](#vehicle-health-metrics)
- [Failure-Risk Assessment](#failure-risk-assessment)
- [Snowflake Cortex AI](#snowflake-cortex-ai)
- [Streamlit Dashboard](#streamlit-dashboard)
- [Results](#results)
- [Business Value](#business-value)
- [Project Limitations](#project-limitations)
- [Potential Enhancements](#potential-enhancements)
- [What I Learned](#what-i-learned)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

Electric vehicles continuously produce telemetry related to battery condition, motor performance, vehicle usage, temperature, voltage, current, and operating stress.

Individually, these measurements provide limited value. Maintenance teams need a consolidated view that can answer questions such as:

- Is the battery showing signs of degradation?
- Is the motor operating under excessive stress?
- Which vehicles require immediate inspection?
- What factors are contributing to the detected risk?
- How much useful operating life may remain?
- What maintenance action should be taken next?

EV Predictive Maintenance converts telemetry measurements into health indicators and maintenance-risk classifications.

The application combines:

- Snowflake data storage
- SQL-based telemetry transformations
- Explainable health-score calculations
- Anomaly and risk detection
- Remaining useful life estimation
- Snowflake Cortex-generated explanations
- Interactive Streamlit reporting

---

## Business Problem

Traditional vehicle maintenance is often reactive. A component is inspected or replaced after a warning appears, performance declines, or a breakdown occurs.

This approach can lead to:

- Unexpected vehicle downtime
- Higher repair costs
- Disrupted fleet operations
- Missed early signs of component degradation
- Unnecessary part replacement
- Increased manual telemetry analysis
- Inconsistent maintenance prioritization

Predictive maintenance uses historical and current vehicle signals to identify potential issues before they become critical.

This project demonstrates how EV telemetry can be transformed into explainable maintenance intelligence that helps teams prioritize vehicles for inspection and take preventive action.

---

## Solution Architecture

```mermaid
flowchart LR
    A[EV Telemetry Dataset] --> B[Snowflake Internal Stage]
    B --> C[Raw Telemetry Tables]
    C --> D[SQL Cleaning and Transformation]
    D --> E[Battery Health Metrics]
    D --> F[Motor Health Metrics]
    D --> G[Usage Stress Metrics]

    E --> H[Vehicle Health Layer]
    F --> H
    G --> H

    H --> I[Anomaly Detection]
    H --> J[Failure-Risk Scoring]
    J --> K[Remaining Useful Life Estimate]

    I --> L[Snowflake Cortex AI]
    J --> L
    K --> L

    L --> M[Root-Cause Explanations]
    L --> N[Maintenance Recommendations]
    L --> O[Vehicle Quality Insights]

    H --> P[Streamlit Dashboard]
    M --> P
    N --> P
    O --> P
```

### Processing Flow

1. EV telemetry data is loaded into Snowflake.
2. SQL transformations clean and standardize the raw measurements.
3. Battery, motor, and usage-health indicators are calculated.
4. Anomalous operating conditions are identified.
5. Vehicle failure risk is classified as High, Medium, or Low.
6. Remaining useful life is estimated.
7. Snowflake Cortex converts the calculated signals into readable explanations and maintenance recommendations.
8. Streamlit displays the results through an interactive monitoring interface.

---

## Core Capabilities

### Telemetry Analysis

The project analyzes vehicle signals related to:

- Battery voltage
- Battery current
- Battery temperature
- State of charge
- Charging behavior
- Motor temperature
- Motor speed
- Motor load
- Vehicle speed
- Usage intensity
- Operating stress
- Component wear
- Remaining useful life

### Explainable Health Indicators

Instead of returning only a final risk classification, the application calculates separate health indicators for major areas of the vehicle:

- Battery Health Index
- Motor Stress Index
- Usage Stress Score

These metrics make it easier to understand why a vehicle received a particular risk classification.

### Anomaly Detection

The system identifies telemetry values and operating patterns that fall outside expected ranges.

Detected anomalies can indicate:

- Battery degradation
- Excessive battery temperature
- Abnormal voltage or current
- Motor overheating
- Motor overload
- Aggressive or excessive usage
- Accelerated component wear
- Reduced remaining useful life

### Failure-Risk Classification

Vehicles are grouped into three maintenance-priority categories:

- **High Risk:** Immediate inspection or preventive maintenance may be required
- **Medium Risk:** The vehicle should be monitored and scheduled for further evaluation
- **Low Risk:** No immediate maintenance action is indicated

### Remaining Useful Life

The system includes an estimate of remaining useful life to help maintenance teams determine how urgently a vehicle or component should be inspected.

### AI-Generated Recommendations

Snowflake Cortex uses the calculated health indicators and failure-risk outputs to generate:

- Root-cause explanations
- Preventive-maintenance recommendations
- Inspection priorities
- Suggested replacement decisions
- Vehicle-quality summaries

---

## Technology Stack

### Data Platform

- Snowflake
- Snowflake databases and schemas
- Internal Snowflake stages
- Snowflake tables and views
- SQL transformations

### AI

- Snowflake Cortex AI
- Natural-language insight generation
- Root-cause explanations
- Maintenance recommendations
- Vehicle-quality summaries

### Application

- Python
- Streamlit
- Snowpark active session
- Interactive filters
- Vehicle-level monitoring
- Risk and health visualizations

### Analytics

- Telemetry analysis
- Rule-based anomaly detection
- Health-score calculation
- Failure-risk classification
- Remaining useful life estimation
- Explainable predictive-maintenance logic

---

## Dataset

The project uses the **EV IoT Predictive Maintenance Dataset** available on Kaggle.

### Source

[EV IoT Predictive Maintenance Dataset](https://www.kaggle.com/datasets/datasetengineer/eviot-predictivemaint-dataset/data)

The dataset contains electric-vehicle telemetry and operating measurements used to evaluate battery condition, motor stress, usage patterns, component health, and failure risk.

### Data Usage

The dataset is used for educational and portfolio purposes.

Refer to the Kaggle dataset page for its original description, ownership, and usage terms.

---

## Data Workflow

### 1. Raw Data Loading

The source telemetry file is uploaded to a Snowflake internal stage and loaded into a raw table.

This layer preserves the original data before health metrics or maintenance rules are applied.

### 2. Data Preparation

SQL transformations prepare the telemetry for analysis by:

- Selecting required measurements
- Standardizing data types
- Handling invalid or missing values
- Creating calculated fields
- Organizing telemetry for downstream scoring
- Preparing reusable analytical views

### 3. Health-Metric Calculation

The cleaned signals are converted into separate battery, motor, and usage-health indicators.

### 4. Risk Scoring

The calculated health metrics are combined with failure probability and remaining useful life to assign a maintenance-risk level.

### 5. AI Insight Generation

Snowflake Cortex receives the calculated metrics as structured context and produces readable explanations and recommended actions.

### 6. Dashboard Presentation

The Streamlit application displays the health indicators, failure-risk results, root-cause analysis, and maintenance recommendations.

---

## Vehicle Health Metrics

## Battery Health Index

The Battery Health Index summarizes telemetry associated with battery condition and degradation.

It can reflect factors such as:

- Battery temperature
- Voltage behavior
- Current behavior
- State of charge
- Charging patterns
- Battery stress
- Degradation indicators

A declining score can indicate that the battery requires closer monitoring or inspection.

## Motor Stress Index

The Motor Stress Index represents operating pressure on the vehicle’s motor.

It considers signals related to:

- Motor temperature
- Motor speed
- Motor load
- Operating intensity
- Performance degradation
- Overload conditions

High motor stress may indicate overheating, sustained overload, or abnormal operating behavior.

## Usage Stress Score

The Usage Stress Score measures how driving and utilization patterns may contribute to component wear.

It helps identify:

- Excessive vehicle usage
- Aggressive operating patterns
- Sustained high-load conditions
- Usage-related degradation
- Abnormal wear behavior

Together, these three metrics provide an explainable view of vehicle condition rather than returning only a final prediction.

---

## Failure-Risk Assessment

The project estimates maintenance risk over a 30-day planning window.

Each evaluated vehicle is classified as:

### High Risk

The available signals indicate a higher probability of failure or a short remaining useful life.

Recommended response:

- Prioritize immediate inspection
- Review the AI-generated root cause
- Validate battery and motor measurements
- Schedule preventive maintenance
- Consider component replacement when necessary

### Medium Risk

The vehicle shows signs of degradation or elevated stress but may not require immediate service.

Recommended response:

- Increase monitoring frequency
- Schedule inspection
- Compare recent telemetry with historical behavior
- Track whether the health indicators continue to decline

### Low Risk

The available telemetry does not indicate an immediate maintenance concern.

Recommended response:

- Continue regular monitoring
- Maintain the standard service schedule
- Re-evaluate when new telemetry becomes available

The application also displays:

- Failure probability
- Remaining useful life
- Battery health
- Motor stress
- Usage stress
- Suggested maintenance action

---

## Snowflake Cortex AI

Snowflake Cortex is used to convert structured health and risk outputs into natural-language explanations.

The predictive and anomaly logic is calculated through SQL-based telemetry rules and health metrics. Cortex is then used to interpret those outputs and communicate them in a more readable format.

This separation keeps the final recommendation connected to measurable vehicle signals.

### AI Quality Insights

The quality-insight layer summarizes the overall condition of the vehicle using its battery, motor, usage, and risk measurements.

![AI Quality Insight](assets/Quality.png)

### Maintenance Recommendations

The maintenance layer suggests practical preventive actions based on the calculated risk level, failure probability, and remaining useful life.

![Maintenance Recommendation](assets/Maintenance.png)

### Root-Cause Analysis

The root-cause layer explains which telemetry conditions contributed most strongly to the detected vehicle-health issue.

![Root Cause Analysis](assets/RootCause.png)

### Responsible Use

The generated explanations are intended to support maintenance analysis, not replace inspection by a qualified technician.

Before using a recommendation operationally, the underlying telemetry, health metrics, and vehicle condition should be independently validated.

---

## Streamlit Dashboard

The Streamlit application provides an interactive interface for reviewing vehicle condition and maintenance priorities.

The dashboard presents:

- Vehicle telemetry
- Health indicators
- Failure probability
- Risk classification
- Remaining useful life
- AI-generated quality insights
- Root-cause explanations
- Maintenance recommendations

![EV Predictive Maintenance Application](assets/App.png)

The dashboard helps users move from raw telemetry to an understandable maintenance decision without manually reviewing every source measurement.

---

## Results

### Data Processing

- Loaded EV telemetry into Snowflake
- Organized raw and analytical data layers
- Applied reusable SQL transformations
- Calculated vehicle-level health indicators
- Prepared risk outputs for dashboard consumption

### Vehicle Health Analysis

- Identified battery-degradation patterns
- Detected elevated motor stress
- Highlighted usage patterns associated with increased wear
- Combined multiple component signals into an explainable vehicle-health view

### Maintenance Risk

- Classified vehicles into High, Medium, and Low risk
- Estimated failure probability
- Included remaining useful life in maintenance prioritization
- Connected detected risk with specific health indicators

### AI-Generated Insights

- Produced vehicle-quality summaries
- Generated likely root-cause explanations
- Suggested preventive-maintenance actions
- Converted technical telemetry outputs into readable recommendations

### Application Delivery

- Built an interactive Streamlit application
- Presented telemetry, risk, and maintenance information in one interface
- Enabled vehicle-level analysis
- Reduced the need to manually interpret multiple health measurements

---

## Business Value

The project demonstrates how telemetry analytics can support a shift from reactive maintenance to preventive maintenance.

Potential benefits include:

- Earlier identification of component degradation
- Lower risk of unexpected vehicle breakdowns
- Reduced vehicle downtime
- Better maintenance prioritization
- More consistent fleet reliability
- Improved technician access to relevant information
- Reduced manual telemetry review
- More informed repair and replacement decisions
- Better planning of service capacity
- Potential reduction in maintenance and operational costs

---

## Key Outcome

EV Predictive Maintenance connects four stages of the maintenance workflow:

1. **Detect** abnormal telemetry and health conditions  
2. **Explain** which signals contributed to the issue  
3. **Estimate** failure risk and remaining useful life  
4. **Recommend** an appropriate preventive-maintenance action  

The result is an end-to-end Snowflake application that turns EV telemetry into explainable maintenance intelligence.

---

## Project Limitations

- The project uses a static public dataset rather than a live vehicle stream.
- The current implementation demonstrates telemetry monitoring but is not connected to production EV hardware.
- Failure-risk calculations depend on the available dataset and implemented rules.
- The results have not been validated against real fleet-maintenance outcomes.
- The project does not claim production-level prediction accuracy.
- Remaining useful life is an analytical estimate, not a guaranteed failure date.
- Cortex-generated explanations may require human review.
- The application is intended for demonstration and educational use.
- Additional validation, security, monitoring, and testing would be required for production deployment.

---

## Potential Enhancements

### Streaming Ingestion

- Add Kafka or MQTT vehicle telemetry
- Use Snowpipe Streaming for continuous ingestion
- Process telemetry at regular intervals
- Support late and out-of-order events
- Add ingestion monitoring and retry handling

### Snowflake Automation

- Add Streams and Tasks
- Use Dynamic Tables for incremental transformations
- Schedule health-score refreshes
- Materialize Cortex results to control repeated AI usage
- Add automated warehouse suspension and cost controls

### Data Quality

- Add freshness checks
- Add null and range validation
- Detect schema changes
- Quarantine invalid telemetry
- Track data-quality failures
- Create Data Metric Functions

### Predictive Modeling

- Train and compare supervised machine-learning models
- Evaluate precision, recall, F1 score, and ROC-AUC
- Add time-based validation
- Compare model predictions with rule-based risk scoring
- Monitor prediction drift
- Validate remaining useful life estimates

### AI Evaluation

- Create a benchmark set of maintenance cases
- Compare generated explanations with approved answers
- Test whether recommendations remain grounded in telemetry
- Track hallucination and unsupported-claim rates
- Measure response latency and Cortex usage
- Add human feedback and approval

### Governance

- Add role-based access controls
- Mask sensitive vehicle or driver attributes
- Log AI-generated recommendations
- Track who reviewed each maintenance decision
- Add data lineage
- Apply retention policies

### Dashboard Improvements

- Add fleet-level summary KPIs
- Add vehicle comparison
- Add telemetry trends over time
- Add geographic fleet views
- Add maintenance-history data
- Add downloadable service reports
- Add alert acknowledgement and resolution status

---

## What I Learned

Completing this project helped me gain hands-on experience with:

- Loading external telemetry data into Snowflake
- Designing raw and analytical data layers
- Writing SQL transformations for vehicle telemetry
- Building explainable battery, motor, and usage-health metrics
- Translating multiple technical measurements into maintenance risk
- Estimating remaining useful life
- Separating predictive logic from generative-AI explanations
- Using Snowflake Cortex for grounded insight generation
- Creating root-cause and recommendation prompts
- Connecting Streamlit to an active Snowflake session
- Designing a dashboard for technical and non-technical users
- Communicating model limitations and operational recommendations
- Understanding how data engineering, analytics, and AI can support predictive maintenance

---

## Project Status

This repository represents a completed portfolio implementation of the EV predictive-maintenance workflow.

The project is intended to demonstrate Snowflake, SQL, Cortex AI, telemetry analysis, predictive-maintenance concepts, and Streamlit application development.

Additional model validation, streaming infrastructure, data-quality monitoring, security controls, and production testing would be required before using the system for operational fleet-maintenance decisions.

---

## Acknowledgements

This project uses the [EV IoT Predictive Maintenance Dataset](https://www.kaggle.com/datasets/datasetengineer/eviot-predictivemaint-dataset/data) from Kaggle.

The implementation was inspired by the open-source [Snowflake EV Predictive Maintenance](https://github.com/vmgit0/Snowflake-EV-Predictive-Maintenance) project. Credit remains with the original creator for the underlying project concept and reference implementation.

---

## License

Review and preserve the license and copyright terms from any source project or code used in this implementation.

Dataset use remains subject to the terms provided by the original Kaggle publisher.