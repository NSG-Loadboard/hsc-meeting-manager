# HSC Weekly Manager Meeting

**Hutchinson Salt Co. — Underground Mine Operations**

A standalone web application for managing the weekly Tuesday 2:00 PM manager meeting at Hutchinson Salt Company.

## Live App

**[Open Meeting Manager](https://nsg-loadboard.github.io/hsc-meeting-manager/)**

## Features

- **9 Agenda Topics** — Opening & Action Items, Production KPIs, Underground Ops, Topside Ops, Safety & Compliance, Maintenance & Equipment, Processing & Shipping, Workforce & HR, Wrap-Up
- **Attendance Tracking** — Checkbox grid for all 8 attendees with auto-count
- **Follow-Up Tasks** — Action items with status tracking (Not Started / In Progress / Complete), owner assignment, and automatic carry-forward to the next meeting
- **Prior Meeting Notes Upload** — Upload .docx meeting notes to parse follow-up tasks and discussion summaries
- **Payroll Report Upload** — Upload .xlsx OT Efficiency Tracker to populate department analysis and employee OT data
- **OT Classification** — Classify each employee's overtime as Planned, Unplanned, or Structural with notes
- **Department Analysis Table** — Full HSC department summary with headcount, hours, OT%, status, earnings, and annualized premium
- **Assembled Agenda View** — Auto-generated meeting agenda from all input data
- **Meeting Archive** — Save and browse past meetings by date

## Usage

1. Open the app in any web browser
2. Select the meeting date using the date picker
3. Fill in each agenda topic using the sidebar navigation
4. Click **Save** to store the meeting
5. Switch to **Agenda** tab to view the assembled meeting document
6. Browse past meetings in the **Archive** tab

## Data Storage

All data is stored in your browser's localStorage. Each user maintains their own local copy. For shared access, host on a shared drive or use the GitHub Pages deployment.

## Tech Stack

- Single HTML file — no build tools, no frameworks, no server required
- Vanilla JavaScript
- SheetJS (CDN) for .xlsx parsing
- JSZip (CDN) for .docx parsing
- localStorage for data persistence

## Deployment

Hosted on GitHub Pages. Any push to `main` auto-deploys.

---

*Hutchinson Salt Co. — Instar Holdings*
