# AI-Powered Semiconductor Manufacturing Quality Analysis

## 1. Project Overview

This project analyses semiconductor manufacturing production data to
identify quality issues, monitor production performance, and generate
business insights.

It uses SQL, Python, Power BI, and the OpenAI API to analyse production
failures, compare tool-wise and shift-wise performance, and provide an
AI-powered question-and-answer feature.

## 2. Business Objectives

-   Analyse semiconductor manufacturing quality data.
-   Identify production failures across different tools and shifts.
-   Calculate defect percentages and monitor quality performance.
-   Identify tools and shifts that require further investigation.
-   Present key findings through an interactive Power BI dashboard.
-   Enable users to ask questions about production data using AI.

## 3. Dataset Description

The dataset contains semiconductor production information, including:

-   Lot and wafer details
-   Tool and recipe
-   Production shift and timestamp
-   Thickness, conductivity, and resistivity
-   Particle count, temperature, and pressure
-   Units inspected, failures, and disposition

## 4. Technologies Used

  Technology             Purpose
  ---------------------- -------------------------------------------
  SQL                    Data extraction and querying
  Python                 Data cleaning, analysis, and calculations
  Pandas                 Data manipulation and aggregation
  Matplotlib / Seaborn   Data visualisation
  Power BI               Interactive dashboard
  DAX                    Dynamic calculations and measures
  OpenAI API             AI-powered question understanding

## 5. Data Analysis and Processing

Python and Pandas were used to:

-   Clean and prepare production data.
-   Perform tool-wise failure analysis.
-   Analyse shift-wise production failures.
-   Calculate overall defect percentage.
-   Analyse production disposition.
-   Identify tools with the highest and lowest failures.
-   Generate visualisations to identify patterns and trends.

SQL was used to retrieve and analyse production information through
queries and aggregations.

## 6. Power BI Dashboard

An interactive Power BI dashboard was developed to present important
production quality metrics.

The dashboard includes:

-   Production and failure KPIs.
-   Tool-wise performance analysis.
-   Shift-wise failure analysis.
-   Defect percentage analysis.
-   Production disposition insights.
-   Interactive filters and visualisations.

## 7. AI Integration

An AI-powered question-and-answer feature was developed using the OpenAI
API.

Users can ask questions about semiconductor production data using
natural language.

### How It Works

1.  The user enters a question.
2.  The OpenAI model identifies the relevant question category.
3.  Python selects the appropriate calculation.
4.  Python performs the calculation using the production dataset.
5.  The result is returned to the user.

### Supported Questions

-   What is the total number of failures?
-   What are the shift-wise failures?
-   What is the overall defect percentage?
-   What are the tool-wise failures?
-   Which tool has the highest failures?
-   Which tool has the lowest failures?

This approach combines AI-based question understanding with Python-based
numerical calculations.

## 8. Key Project Outcomes

-   Analysed production quality and failure patterns.
-   Compared tool-wise and shift-wise performance.
-   Developed an interactive dashboard for business reporting.
-   Integrated AI to make production data easier to explore using
    natural-language questions.
-   Demonstrated how AI and traditional data analytics can work
    together.

## 9. Future Enhancements

-   Expand the number of supported natural-language questions.
-   Improve AI-generated business explanations.
-   Add automated quality alerts.
-   Integrate more detailed production and maintenance data for deeper
    analysis.

------------------------------------------------------------------------

**Project Title:** AI-Powered Semiconductor Manufacturing Quality
Analysis\
**Domain:** Semiconductor Manufacturing / Data Analytics\
**Tools:** SQL, Python, Pandas, Power BI, DAX, and OpenAI API
