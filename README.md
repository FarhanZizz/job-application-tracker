# Job Application Tracker

A lightweight, client-side web application designed to organize and monitor your job search progress. The tracker operates completely in your web browser and preserves your records across sessions using local storage.

## Features

- **Application Logs**: Track company names, job roles, country targets, application platform, and specific job links.
- **Recruiter Directory**: Save recruiter emails with automated `mailto:` quick-action links directly from the data table.
- **Status Badges**: Monitor both company response statuses (Pending, Yes, No) and developer task states (Not given, Given, Pending) with color-coded tags.
- **Live Metrics**: Instantly calculate total applications, pending counter, positive response totals, and overall response rate percentage.
- **Data Controls**: Filter entries by response status or application platform, search via real-time text input, edit existing rows, or delete records.
- **Export Capabilities**: Generate clean CSV files containing your complete record fields including date, tags, links, and contact information.

## Data Preservation Notice

This utility depends on browser `localStorage` to retain records. All data stays contained on your local machine. Clearing your browser cache or application data will permanently erase your data table history. Utilize the **Export CSV** function regularly to maintain secure backups of your logs.
