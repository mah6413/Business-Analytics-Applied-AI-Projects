---

# Maxine Humphrey — Applied AI & Business Analytics Portfolio

Welcome to my Applied AI and Business Analytics project portfolio. This repository contains a collection of Python, machine learning, and enterprise AI applications developed as part of the MS in Business Analytics & Applied AI program at the University of Rochester-Simon Business School, as well as independent applied AI system prototypes.

My work focuses on designing intelligent systems that integrate statistical modeling, backend analytics, and large language models (LLMs) to solve real-world business and operational problems.

---

# About Me

I am a DevOps Engineer and graduate student specializing in Applied AI, business analytics, and enterprise AI system development. My technical focus includes:

* Applied AI and LLM system design
* Python programming and analytics
* Statistical modeling and regression analysis
* Enterprise AI assistants and decision support systems
* AI guardrails, validation, and reliability engineering
* Data analysis and business intelligence

My goal is to develop production-ready AI systems that enhance organizational decision-making, operational efficiency, and cybersecurity resilience.

---

# Technical Skills

**Programming Languages**

* Python
* SQL

**AI / Machine Learning**

* Large Language Models (LLMs)
* Regression modeling
* Statistical analysis
* Simulation modeling

**AI System Development**

* Conversational AI systems
* Multi-turn chat architectures
* Tool-integrated AI assistants
* Guardrails and validation systems

**Data Analysis & Visualization**

* Pandas
* Matplotlib
* Statistical modeling and interpretation

**Enterprise Applications**

* Operations analytics
* IT help desk AI assistants
* Decision support systems

---

# Featured Projects

## Case 1: Nexus Logistics Solutions — Employee Training Effectiveness & Utilization Analysis

### Project Overview

Completed as part of the MS in Business Analytics & Applied AI program at the University of Rochester's Simon Business School, this project evaluated Nexus Logistics Solutions' Skill and Competencies Development Program using historical employee enrollment and assessment data from 2019–2023.

The objective was to assess training effectiveness, identify utilization patterns across courses and geographic regions, and inform strategic decisions regarding virtual training delivery.

### Technical Approach

Developed a Python-based analytical workflow in Google Colab that included:

- Integration of six relational datasets containing 19,242 enrollment and assessment records across 10 courses and 46 offices.
- Exploratory data analysis (EDA), missing-value assessment, duplicate detection, and Interquartile Range (IQR) outlier identification.
- Data cleaning, transformation, validation, and relational dataset merging.
- Feature engineering to calculate proficiency gains, practical application gains, overall skill improvement, and employee participation rates.
- Descriptive statistical analysis and data visualization across courses, geographic regions, offices, and time periods.
- Development of business performance metrics and actionable managerial insights.

### Key Findings

- **Overall Training Effectiveness:** Employees demonstrated an average skill improvement of 30.4 percentage points.
- **Proficiency and Application:** Average proficiency increased by 29.1 percentage points, while practical application increased by 31.8 percentage points.
- **Course Effectiveness:** Supply Chain Optimization Strategies (Course 105) achieved the highest average improvement at 70.1 percentage points.
- **Regional Effectiveness:** Europe achieved the highest average skill improvement at 32.0 percentage points.
- **Program Utilization:** Logistics Software Essentials (Course 101) recorded the highest enrollment, with 3,663 enrollments.
- **Enrollment Trends:** Annual enrollment peaked at 4,967 in 2021 before declining to 957 in 2023, warranting further investigation into data completeness.

### Business Recommendations

- Establish standardized training effectiveness and utilization KPIs.
- Investigate geographic disparities in employee participation and learning outcomes.
- Evaluate opportunities to expand virtual training through controlled pilot programs.
- Leverage high-performing courses to identify transferable instructional practices.
- Implement recurring analytics reporting to monitor program effectiveness and employee engagement.

### Technologies & Skills

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Exploratory Data Analysis (EDA)
- Data Cleaning and Transformation
- Feature Engineering
- Statistical Analysis
- Data Visualization
- Business Analytics
- KPI Development

### Individual Contribution

Led the technical data analysis and development of the Google Colab notebook, including data preprocessing, exploratory data analysis, feature engineering, statistical analysis, business metric development, and analytical visualizations to support evidence-based managerial recommendations.

## Principal Component Analysis (PCA) — Consumer Segmentation

Developed a Principal Component Analysis (PCA) model in R to analyze shopping attitudes from **30 consumers across five consumer-attitude dimensions/variables**, reduce dimensionality, and identify underlying behavioral patterns for market segmentation.

**Key capabilities:**

* Analyzed survey data from **30 consumers across five shopping-attitude variables**
* Standardized the five original dimensions to ensure comparability across consumer responses
* Performed correlation analysis to identify relationships among consumer preferences
* Applied PCA using `prcomp()` to reduce **five original dimensions to two principal components**
* Identified two principal components explaining approximately **90.5% of total variance**
* Interpreted PC1 as **Service Sensitivity / Service Expectations** and PC2 as **Discount / Value Orientation**
* Projected all **30 consumers onto a two-dimensional PCA map** for behavioral analysis
* Applied **k-means clustering (k = 3)** to identify distinct consumer segments
* Translated statistical results into interpretable customer profiles and marketing insights

**Consumer segments identified:**

* **Service-Oriented Shoppers** — prioritize respectful treatment, personalized assistance, and salesperson interaction
* **Discount / Bargain Seekers** — prioritize value and bargains while placing less importance on store presentation
* **Independent Department-Store Shoppers** — demonstrate lower discount orientation while preferring less salesperson interaction

**Technologies:** R, R Markdown, `prcomp()`, k-means clustering, correlation analysis, PCA, statistical modeling, data visualization

**Business value:** Demonstrates how dimensionality reduction and unsupervised learning can transform complex consumer survey data into actionable customer segments. By representing **30 consumers across five original dimensions using two principal components that preserve approximately 90.5% of total variance**, the analysis simplifies multidimensional customer data while retaining most of its informational value. The project demonstrates how PCA can identify the underlying factors driving consumer preferences, reduce redundant variables, and support customer segmentation, marketing strategy, targeting, positioning, and data-driven decision-making.

## Policy Content & Briefing Assistant (RAG System)

Developed a Retrieval-Augmented Generation (RAG) assistant that helps policy and advocacy teams generate briefings, summarize documents, and answer questions using trusted policy sources.

**Key capabilities**:

* Retrieval of relevant policy documents using vector embeddings

* Context-grounded policy briefing generation

* Natural language question answering over policy materials

* Summarization of complex legislation and policy reports

* Guardrails to ensure responses are grounded in retrieved sources

**Technologies**: Python, Langchain, Retrieval-Augmented Generation (RAG), vector embeddings, LLM integration, prompt engineering

**Business value:** 
Demonstrates how AI assistants can support policy and government affairs teams by transforming large collections of policy documents into a searchable knowledge system that enables faster analysis, briefing preparation, and informed decision-making.

## Operations Assistant AI System

Developed an AI-powered operations assistant that integrates large language models with backend analytics functions.

**Key capabilities:**

* Demand forecasting integration
* Production risk analysis
* Material requirement calculations
* Natural language interaction with business analytics tools

**Technologies:** Python, Langchain, LLM integration, analytics functions

**Business value:**
Demonstrates how AI assistants can support operations managers by translating natural language questions into data-driven business insights.

---

## AI IT Help Desk Assistant with Guardrails

Designed an enterprise AI help desk assistant with validation, safety guardrails, and controlled output handling.

**Key capabilities:**

* IT support ticket assistance
* Response validation logic
* Refusal handling for unsupported requests
* Structured and reliable output generation

**Technologies:** Python, LLM architecture, validation systems

**Enterprise relevance:**
Demonstrates implementation of reliable and safe AI assistants suitable for enterprise deployment.

---

## Multi-Turn Conversational AI System

Built a conversational AI assistant capable of maintaining context across multiple interactions.

**Key capabilities:**

* Context retention across conversations
* Stateful conversation management
* Structured conversational flows

**Enterprise applications:**

* Customer support assistants
* IT help desk bots
* HR support systems

---

## Price Elasticity and Regression Modeling

Developed a regression-based analytics model to analyze price elasticity and demand relationships.

**Key capabilities:**

* Linear regression modeling
* Demand sensitivity analysis
* Business decision support

**Business impact:**
Supports pricing strategy and revenue optimization decisions.

---

## Data Analysis and Visualization with Python

Performed structured data analysis and visualization to support business insights.

**Key capabilities:**

* Data cleaning and analysis
* Statistical interpretation
* Visual reporting

---

## Python Simulation and Algorithmic Modeling

Developed simulation-based Python models demonstrating probabilistic and logical system behavior.

**Skills demonstrated:**

* Algorithm design
* Control flow logic
* Simulation modeling

---

# AI Engineering Competencies Demonstrated

This portfolio demonstrates applied experience in:

* Designing enterprise AI assistants
* Integrating AI systems with backend analytics functions
* Implementing validation and guardrails for AI safety
* Applying statistical modeling to business problems
* Developing production-style AI architectures

---

# Real-World Applications

The systems and techniques demonstrated in this portfolio are applicable to:

* Enterprise AI assistant development
* Cybersecurity AI systems
* IT and HR support automation
* Operations and supply chain analytics
* Business intelligence and decision support

---

# Repository Structure

```
Business-Analytics-Applied-AI-Projects/

Operations Assistant Bot
IT Help Desk AI with Guardrails
Multi-Turn Chat System
Price Elasticity Regression Model
Data Analysis and Visualization
Python Simulation Models
```

---

# Education

MS, Business Analytics & Applied AI
University of Rochester — Simon Business School
Expected Graduation: 2026

MBA,
Rochester Institute of Technology

BA, International Relations
University of Rochester

---

# Career Focus

I am focused on roles involving:

* Applied AI Engineering
* Cybersecurity AI
* AI Systems Engineering
* AI Solutions Engineering
* Enterprise AI Development

---

# Contact

LinkedIn: https://www.linkedin.com/in/maxine-h-4aa9b454/ 
GitHub: github.com/mah6413

---

# Summary

This portfolio reflects my commitment to building intelligent, reliable, and enterprise-ready AI systems that combine machine learning, analytics, and real-world business applications.

---

