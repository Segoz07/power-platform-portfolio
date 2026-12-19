# Event Registration & Attendance App (Power Apps)

A canvas app I built in **August 2024** for a Lagos-based training organisation to run a three-day data bootcamp. It replaced paper lists and WhatsApp messages with one place to register participants, track payments and mark attendance on the day.

> **Confidentiality note:** this is a sanitised copy of a real client project. Client logos, names, contact details and data-source links have been removed or replaced, and all screenshots are blurred. The sample data in this repo is fictional.

## The problem
- Registrations, payment confirmations and attendance were tracked in separate places (online form responses, spreadsheets, chat messages).
- Staff at the venue had no quick way to look up a participant, confirm payment and record arrival.

## What the app does
| Screen | Purpose |
|---|---|
| Welcome page | Entry point with two actions: **New Registration** and **Attendance** |
| New Registration | Form that adds a participant to the registration table (name, email, ID, organisation/sector, job title, WhatsApp number, optional LinkedIn) |
| Participants' Information | Searchable, A-Z sorted participant list (search by name or phone). Staff can edit a record and **register attendance** (present toggle, date/time, fee paid) |
| Payment List | Read-only view of participants with their **payment status** and a live row count |

The app also contains two further screens (Participants, Attendance) that are not shown in the screenshots.

## How it works
- **Data sources:** two Excel tables on OneDrive/SharePoint (participants/payments, and registrations) plus a **SharePoint list** that stores attendance records. A Microsoft 365 Users connector is also attached.
- **Search + sort:** `Sort(Search(Table1_1, SearchBox.Value, 'Full Name', 'WhatsApp Phone number '), 'Full Name', SortOrder.Ascending)`
- **Edit and refresh:** edit form uses `SubmitForm`, then `Refresh(Table1)` and a confirmation `Notify`.
- **Attendance:** a second form writes to the `Attendance List` SharePoint list, shows a success notification and returns to the participant screen. The fee field is bound to the list's choice column via `Choices(...)`.
- Layout built with containers and modern controls, so it works across screen sizes.

See [`docs/data-model.md`](docs/data-model.md) for the tables and columns.

## Screenshots
| | |
|---|---|
| ![Welcome page](screenshots/01-welcome-page.png) | ![Register participant](screenshots/02-register-participant.png) |
| ![Participant info and attendance](screenshots/03-participant-info-and-attendance.png) | ![Payment list](screenshots/04-payment-list.png) |

## Result
- Around 80 participants registered through the app over the three days
- Replaced paper sign-in sheets, so check-in was quicker
- Used by the registration desk team on the day of the event
- Used to check-in participants on the other two days as a form of attendance recording

## Tools
Power Apps (canvas) · Excel tables · SharePoint lists · Microsoft 365 Users connector

## Repo contents
```
screenshots/    blurred screenshots of each screen
app/            sanitised .msapp (logos replaced, links and IDs removed)
source/Src/     readable app source (Power Fx / YAML, sanitised)
sample-data/    fictional participants_sample.xlsx (Excel table named Table1)
docs/           data model
```

## Try it yourself
1. Upload `sample-data/participants_sample.xlsx` to your own OneDrive.
2. In [make.powerapps.com](https://make.powerapps.com) choose **Apps → Import canvas app** and select the `.msapp` in `app/`.
3. The data connections will show as broken. Re-point the Excel tables to your own workbook and recreate the `Attendance List` SharePoint list using `docs/data-model.md`.

## Author
Oluwasegun Odunigba, Microsoft Certified Trainer and Power Platform Functional Consultant.
