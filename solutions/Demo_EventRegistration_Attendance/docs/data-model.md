# Data model

Names below are the logical tables the app expects. All data in this repo is fictional.

## 1. Participants and payments (Excel table `Table1`)
Sample: `sample-data/participants_sample.xlsx`

| Column | Type | Used for |
|---|---|---|
| ID | text | Participant identifier |
| Full Name | text | Display and search |
| Email address | text | Contact |
| Job Title/Position | text | Display |
| Organization/Sector | text | Display |
| WhatsApp Phone number | text | Contact and search |
| Payment Status | text (`PAID` or blank) | Payment List screen |
| Track | text | Programme track |

## 2. Registrations (Excel table `Table1`, second workbook, referenced in the app as `Table1_1`)
Holds registration form responses. The app reads and writes these fields: Full Name, Email address, ID, Organization/Sector, Job Title/Position, WhatsApp Phone number, LinkedIn Profile (optional).

## 3. Attendance (SharePoint list `Attendance List`)
| Column | Type | Notes |
|---|---|---|
| Full Name | text | Participant being marked |
| Present | yes/no | Arrival toggle |
| DateTime | date and time | Time of arrival |
| Paid Fee | choice | Bound with `Choices([@'Attendance List'].'Paid Fee')` |

## Notes
- Both Excel files use a table named `Table1`; Power Apps renames the second one `Table1_1`.
- Participant data is personal data. In production the files and list should be access-restricted and kept only as long as the event requires.
