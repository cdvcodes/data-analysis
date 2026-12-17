# ServiceNow Incident SLA Classification Model

A classification pipeline that predicts ServiceNow incident ticket SLA risk/status from ticket attributes and text so support teams can prioritize at-risk tickets before deadlines slip.

## Problem Framing

Support and managed service teams often handle high volumes of incoming incidents where urgent or SLA-sensitive tickets get buried behind routine requests. This project will leverage AI and machine learning to identify ServiceNow SLA breaches to build a predictive warning system for IT support teams to intervene before missing a deadline.
## Data and Features

* **Source:** Sample ServiceNow incident ticket dataset from kaggle. https://www.kaggle.com/datasets/mithilkotawadekar/incident-event-log-dataset
* * **Features used:**
  * Ticket metadata & timing: priority, impact, urgency, category, creation/update timing, and elapsed/remaining SLA window features (computed strictly from pre-outcome fields to prevent target leakage).
* **Target:** SLA status or SLA breach-risk class (binary or multi-class depending on your dataset labels).

## Evaluation Metrics

Track metrics that reflect both overall classification quality and missed high-risk tickets:

* **Macro / Weighted F1** across SLA classes to account for class imbalance.
* **At-Risk / Breach Recall & Precision** so missed high-risk tickets (false negatives) and false alarms (false positives) are explicitly reported.
* **Baseline Comparison & Error Slice:** Compare against a simple majority/rule baseline and inspect top misclassified tickets by priority, category, or SLA window to guide next iterations.
