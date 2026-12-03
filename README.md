# Student_Performance_Dashboard
An interactive Power BI dashboard that analyses student performance, attendance and fee status for a school management system, covering Classes 10, 11 and 12.

Project overview

School administrators often track marks, attendance and fees in separate sheets. This project brings them together in one dashboard so staff can quickly see how each class and section is performing, spot students at risk, and follow up on pending fees.

Dataset
File: Student_Details_Class10-12.xlsx
Rows: 600 students
Columns: 28
Note: The data is synthetic (randomly generated). All names, contact numbers and IDs are fictional.
Category	Columns
Identity	Student ID, Admission No, First Name, Last Name, Gender, Date of Birth, Age
Class details	Class, Section, Roll No, Admission Date
Personal	Blood Group, Religion, Category
Family and contact	Father's Name, Mother's Name, Parent Contact, Student Email, Address, City, Pincode
Other	Transport Mode, Fee Status, Status
Academic	Attendance %, Total Marks (out of 500), Percentage, Grade

Percentage and Grade are Excel formulas based on Total Marks. Grade scale: A+ (90 and above), A (80), B+ (70), B (60), C (50), D (below 50).

Dashboard features

KPI cards

Total Students
Average Percentage
Pass Rate %
Average Attendance
A+ Toppers
Fee Not Paid

Visuals

Average percentage by class and by section
Grade distribution
Students by attendance band (Below 75%, 75-90%, Above 90%)
Top 5 students
Fee status split (Paid, Partial, Pending)

Interactivity

Slicers for Class, Section and Status
Cross-filtering between visuals
Drill-through to an individual student profile
DAX measures used
DAX
Total Students = DISTINCTCOUNT('Student Details'[Student ID])

Avg Percentage = AVERAGE('Student Details'[Percentage])

Pass Rate % =
DIVIDE(
    CALCULATE(COUNTROWS('Student Details'), 'Student Details'[Result] = "Pass"),
    COUNTROWS('Student Details')
)

A+ Toppers =
CALCULATE(DISTINCTCOUNT('Student Details'[Student ID]), 'Student Details'[Grade] = "A+")

Fee Not Paid =
CALCULATE(DISTINCTCOUNT('Student Details'[Student ID]), 'Student Details'[Fee Status] <> "Paid")

Calculated columns: Result (Pass if Percentage is 35 or above), Attendance Band, Full Name.

Key insights (from the sample data)
600 students: 200 in Class 10, 211 in Class 11 and 189 in Class 12
Average percentage is about 67.6%, with Class 11 slightly ahead
Average attendance is about 89.4%; 20 students are below 75% and need follow-up
30 students achieved an A+ grade
186 students have fees that are not fully paid (109 partial, 77 pending)
How to use
Download or clone this repository.
Open Student_Performance_Dashboard.pbix in Power BI Desktop.
If the data source path has changed, go to Home → Transform data → Data source settings and point it to Student_Details_Class10-12.xlsx.
Click Refresh and use the slicers to explore.
Repository structure
├── Student_Details_Class10-12.xlsx
├── Student_Performance_Dashboard.pbix
├── screenshots/
│   └── dashboard.png
└── README.md
Tools used
Microsoft Power BI Desktop
DAX and Power Query
Microsoft Excel
