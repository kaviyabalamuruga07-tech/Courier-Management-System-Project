📦 Courier Management System (Salesforce Project)
📌 Project Overview

The Courier Management System is developed using Salesforce to manage courier operations efficiently.
This system helps to store and manage information related to customers, shipments, delivery agents, branches, and invoices.

The main goal of this project is to improve courier tracking, data management, and reporting using Salesforce features.

🎯 Objectives

Manage customer information

Track shipment details

Manage delivery agents

Maintain branch records

Generate reports and dashboards

Improve courier management efficiency

🛠️ Technologies Used

Salesforce CRM

Custom Objects

Fields & Relationships

Reports

Dashboards

📂 Custom Objects Created
1️⃣ Customer

Stores customer information.

Fields:

Customer Name

Phone Number

Address

Email

2️⃣ Shipment

Stores shipment details.

Fields:

Shipment ID

Shipment Status

Delivery Date

Customer (Lookup Relationship)

3️⃣ Delivery Agent

Stores delivery staff details.

Fields:

Agent Name

Phone Number

Assigned Branch

4️⃣ Branch

Stores branch details.

Fields:

Branch Name

Branch Location

Contact Number

5️⃣ Invoice

Stores payment details.

Fields:

Invoice Number

Payment Amount

Shipment Reference

🔗 Relationships

Shipment → Customer (Lookup Relationship)

Delivery Agent → Branch

Invoice → Shipment

These relationships connect the data between objects.

📊 Reports

Reports are created to analyze courier data.

Example:

Revenue by Branch

Shipment Status Report

Delivery Agent Performance

📈 Dashboard

A Dashboard is created using reports to display:

Revenue by Branch

Shipment Status

Courier Performance

This provides a visual representation of courier data.

▶️ Project Demo

This repository includes a demo video explaining the project step-by-step.

✅ Conclusion

The Courier Management System using Salesforce helps to organize courier operations efficiently by managing customers, shipments, delivery agents, and reports in a centralized platform.
