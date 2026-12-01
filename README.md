Retail Transaction Anomaly Detection:

Overview-

I'm using the UCI Online Retail dataset to investigate unusual purchasing activity and build an invoice-level anomaly detection system in Python.

My goal is to understand the data before deciding how to model it. This means examining how transactions are recorded, identifying legitimate business processes, and testing whether more complex methods offer anything beyond simple statistical baselines.

The dataset covers a UK online retailer from 2010 to 2011. It has no confirmed fraud labels, so anomalous does not mean fraudulent.

What I'm investigating-

The invoice will be my main unit of analysis since it represents a purchasing event more completely than an individual line item. I'll use its individual line items to build features and understand why an invoice stands out.

I'm focusing on five questions:

1. What kinds of transactions are recorded, and how can sales, cancellations, and adjustments be distinguished?
2. What makes an invoice unusual, and what information can its line items provide?
3. How far can transparent rules and statistical methods get?
4. Do machine-learning models improve over those baselines in a meaningful way?
5. How can I evaluate the results without confirmed anomaly labels?

Approach-

I'll work from **observation → hypothesis → investigation → evidence → decision**.

I'll begin by examining the dataset's structure, quality, and transaction conventions before making decisions about preprocessing, feature engineering, or modeling.

Before using a method, I'll explain what it does, why it fits the problem, what assumptions it makes, and how I'll evaluate it. These decisions will be documented throughout the notebook.

The analysis will cover data integrity, business processes, exploratory analysis, feature engineering, statistical baselines, machine-learning comparisons, and validation.

Since there are no confirmed anomaly labels, conventional classification metrics alone won't establish whether the detected anomalies are meaningful. I'll evaluate the results through their stability, interpretability, and consistency with the observed transaction behavior, while acknowledging what cannot be verified.

Tools-

Python · pandas · NumPy · Matplotlib · Jupyter Notebook · PyCharm

Status-

In progress — data investigation.