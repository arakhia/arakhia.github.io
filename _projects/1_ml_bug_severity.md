---
layout: page
title: ML Default Bug Severity Classification
description: Machine learning research for classifying bug report with "default" severity levels.
# img: assets/img/bug_severity.jpg
importance: 1
category: Projects
---

Source code and dataset accompanying the research paper *"A machine learning approach for classifying the default bug severity level"*.

## Overview
Bug triage relies heavily on accurately identifying severity levels early. This project extracts real-world bug reports and priority-change histories from Jira across five major open-source repositories and evaluates multiple machine learning approaches to classify default bug severity.

## What's Included
- **Data Extraction (`data_queries.sql`):** SQL queries pulling Jira issue reports and changelog histories for *RichFaces*, *JBoss Tools*, *Grails*, *Hadoop Common*, and *HBase*.
- **Model Comparison & Validation:** Jupyter notebooks comparing multiple classifiers (`Experiment1 All Models Comparision.ipynb`) and running 10-fold cross-validation (`Experiment1_10Fold.ipynb`).
- **Sentiment Analysis:** Python script (`Sentiment Analysis Experiment.py`) exploring sentiment signals alongside bug metadata.

## Tech Stack
Python · Jupyter Notebook · SQL

## Links
- [View repository on GitHub](https://github.com/arakhia/ML-Default-Bug-Severity-Classification)