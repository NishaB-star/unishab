# Community Waste Management System – Waterloo, Sierra Leone

**PROG101: Principles of Programming Logic and Design**
Limkokwing University of Creative Technology, Sierra Leone · Department of ICT
Individual Assignment – *Designing Logical Solutions for Sierra Leone Community Challenges*

| | |
|---|---|
| Student | Unisha B. Koroma |
| Student ID | 905006832 |
| Examiner / Lecturer | Elijah Fullah |
| Semester | 01 (September 2026 to January 2027) |

---

## Overview

Waste that is not collected properly can block drains, pollute the environment and make living conditions unpleasant. In Waterloo, residents may have no consistent way to report waste or to find out whether a report has been acted on.

This project is a **logical design** for a Community Waste Management System. It lets residents submit waste collection reports and check their progress, and lets an authorized waste management officer update the status of each request.

> This is a logic-design assignment. It describes the algorithms, pseudocode and flowcharts for a future system. It does not claim that a working application or a real collection service already exists.

## What the system does

- Records waste reports: resident name, contact number, waste location, waste type and description.
- Validates that all five required fields are filled in (up to **3 attempts**).
- Generates a unique request ID for each saved report (the first one is 1001).
- Lets a resident check the status of a request by its ID.
- Lets an authorized officer change a request to **Pending**, **Assigned** or **Completed**.

## Repository contents

| File | Description |
|---|---|
| `PROG101_Assignment1_Unisha_B_Koroma_905006832_edited.docx` | The full assignment report (problem analysis, algorithms, pseudocode, flowchart, testing plan, SDGs, open source and DPG justification) |
| `PROG101_CommunityWasteManagement.fprg` | The complete flowchart program for [Flowgorithm](https://www.flowgorithm.org/) |
| `README.md` | This file |

## How to run the flowchart in Flowgorithm

1. Download and install Flowgorithm from <https://www.flowgorithm.org/>.
2. Open Flowgorithm and choose **File → Open**, then select `PROG101_CommunityWasteManagement.fprg`.
3. Press **Run** (the green play button, or F5).
4. Use the menu in the console window.

### Main menu

```
1. Submit Waste Report
2. Check Request Status
3. Officer: Update Request Status
4. Exit
```

### Example session

```
Enter your choice (1-4): 1
Enter resident name: Unisha B. Koroma
Enter contact number: 076000000
Enter waste location: Kankalay
Enter waste type (e.g. Household): Household waste
Enter description: Accumulated household rubbish requiring collection.
Report submitted successfully.
Your request ID is 1001
Status: Pending

Enter your choice (1-4): 3
Enter request ID: 1001
Current status: Pending
Enter new status (Pending, Assigned or Completed): Completed
Status updated successfully. Request 1001 – Completed

Enter your choice (1-4): 2
Enter request ID: 1001
Request ID 1001 – Status: Completed
```

(The name, number and details above are sample data only.)

## How the logic works

- **Main menu** – a repeat loop that runs until the user chooses Exit (option 4). An invalid choice shows a message and the menu appears again.
- **SubmitWasteReport()** – collects the five fields, checks that none is empty, and repeats the input up to 3 times. If all fields are complete, it generates a request ID, saves the report with status *Pending* and shows a confirmation. Otherwise it shows "Report not saved".
- **CheckRequestStatus()** – asks for a request ID, searches the stored reports and shows the status, or "Request not found".
- **UpdateStatus()** – asks for a request ID, then a new status, which must be Pending, Assigned or Completed.

In Flowgorithm everything sits in the `Main` flowchart, with comments marking each module. Flowgorithm variables are local to each function, so this keeps the program simple to run.

## Limitations

- Reports are held in memory while the program runs and are **lost when it closes**.
- The program stores up to **100** reports.
- Status values must be typed exactly as *Pending*, *Assigned* or *Completed* (capital first letter).
- There is no login for officers. A real system would need one.
- A digital tool cannot collect waste by itself; it must be connected to a real collection service.

## Sustainable Development Goals

- **SDG 11** – Sustainable Cities and Communities
- **SDG 12** – Responsible Consumption and Production

## Contributing

The report argues that this design should be open source so that local developers, students and community organizations can review and adapt it. If you build on it, please avoid publishing residents' personal information.
