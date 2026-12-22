# DocuTrack

**Smart Personal Document Management & Expiry Alert System**

Semester project for *Application of ICT Lab (CS-181L)*, Air University, Islamabad.

## Introduction
DocuTrack organizes personal document records (identity cards, passports, driving licences, certificates, insurance and membership documents) and monitors their expiry dates using Microsoft Access and Microsoft Excel.

## Problem Statement
Manual document management makes it difficult to locate records, remember expiry dates and keep renewal history. DocuTrack provides an organized digital alternative.

## Objectives
- Store document information, categories and identification numbers
- Search documents by name, category and identification number
- Track issue and expiry dates; identify expired and soon-to-expire documents
- Maintain renewal history
- Display statistics and charts; generate reports

## Technologies Used
- Microsoft Access (database, queries, forms, reports)
- Microsoft Excel (analysis and dashboard)
- Microsoft Word (documentation)
- GitHub (repository and version control)

## Main Features
- Document registration and editing
- Search by name, category and ID number
- Expiry tracking with status: **Valid**, **Expiring Soon** (0-30 days), **Expired**, **No Expiry**
- Renewal history (renewal also updates the document's expiry date)
- Access reports (all documents, expired documents, renewal history)
- Excel dashboard with status, category and expiry-timeline charts

## Database Structure
| Table | Purpose |
|---|---|
| `tblUsers` | Document owners |
| `tblCategories` | Document categories |
| `tblDocuments` | Document records (FK: UserID, CategoryID) |
| `tblRenewals` | Renewal history (FK: DocumentID) |

Relationships: one user -> many documents; one category -> many documents; one document -> many renewals (referential integrity enforced).

## Repository Structure
```
DocuTrack/
├── Database/        Access database (fictional data only) and build script
├── Excel/           DocuTrack_Dashboard.xlsx
├── Documentation/   Final report (Word and PDF)
├── Screenshots/     Application screenshots
└── README.md
```

## Project Screenshots
See the `Screenshots` folder.

## How to Open the Project
1. Open `Database/DocuTrack.accdb` in Microsoft Access (enable content/macros if prompted); start from `frmDashboard`.
2. Open `Excel/DocuTrack_Dashboard.xlsx`; use *Data -> Refresh All* if it is linked to the Access database. Statuses are calculated from today's date.
3. Read `Documentation/DocuTrack_Final_Report.pdf` for the full report.

## Privacy
All records are **fictional** demonstration data (identification numbers `DEMO-001` ... `DEMO-015`). No real personal information is included.

## Team Members
- Abeera Zaheer 2605258- MS Access database, tables and relationships
- Amna Hussain Khalid 2601784 - Excel dashboard, Access forms, queries, Reports
- Zainab Amir 2601774 - Reports , analysis and documentation
