# DocuTrack — Smart Personal Document Management & Expiry Alert System

**Course:** CS-181L — Application of ICT Lab (Semester Final Project)  
**Institution:** Air University, Islamabad  

## Project Overview
**DocuTrack** is a desktop and spreadsheet-based personal document management system built using **MS Access** and **MS Excel**. It enables individuals to organize identity cards, passports, driving licences, educational certificates, insurance policies, and membership cards, automatically track remaining validity days, highlight expiring/expired records, and analyze document trends via an interactive dashboard.

## Repository Structure
```text
DocuTrack-ICT-Final-Project/
├── README.md                              # Project overview & setup instructions
├── DocuTrack_Final_Project_Report.docx    # Complete semester project report & schema documentation
├── DocuTrack_Analytics_Dashboard.xlsx     # Interactive Excel dashboard, KPIs & 25 sample records
├── MS_Access_Import_Data/
│   ├── tblUsers_Import.csv                # Normalized Users table data (4 demo users)
│   ├── tblCategories_Import.csv           # Normalized Categories lookup data (6 categories)
│   ├── tblDocuments_Import.csv            # Normalized Documents table data (25 sample records)
│   └── tblRenewals_Import.csv             # Normalized Renewal History data (8 renewal logs)
└── MS_Access_Setup_Guide.md               # Step-by-step instructions to assemble .accdb in 15 mins
```

## Key Features
- **Normalized Relational Database (3NF):** Four linked tables (`tblUsers`, `tblCategories`, `tblDocuments`, `tblRenewals`) with enforced referential integrity.
- **Automated Expiry Engine:** Uses `DateDiff()` and nested `IIf()` expressions to classify documents into **Valid**, **Expiring Soon (≤60 days)**, and **Expired**.
- **Conditional Formatting Alerts:** Color-coded status badges in both MS Access Forms/Reports and MS Excel.
- **Interactive Excel Dashboard:** Live KPI cards, category-wise breakdown matrix, stacked column chart, and portfolio doughnut chart.

## Ethical Statement
All records, identification numbers (`ID-DEMO-XXXXX`), and user accounts in this repository are **100% fictional** and created strictly for educational demonstration.
