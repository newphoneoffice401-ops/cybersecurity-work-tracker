# Cybersecurity Work Tracker — Neelaka and Vishwa

This is an update of the original single-file GitHub Pages application. It adds two separate named work-tracker views: **Neelaka Nilakshana** and **Vishwa Basnagoda**. The dashboard displays separate summary cards for each person. Select a person to filter tasks, daily activities, calendar, timeline, reports, and CSV exports to that person's workspace. The original Neelaka demo task remains in Neelaka's view only.

## Deploy an update

1. Back up existing data from the original site under **Reports & Export → Download JSON backup** before changing the site or browser.
2. Extract the ZIP and commit `index.html`, `README.md` and `.nojekyll` to the root of the `main` branch of your `cybersecurity-work-tracker` GitHub repository, replacing the original files.
3. Keep GitHub Pages set to **Deploy from a branch → main → /(root)**.
4. Reload the website. Any original tasks saved in the *same browser and site origin* will automatically migrate to Neelaka's workspace. Original localStorage is left untouched as a fallback.
5. Select **Neelaka Nilakshana** or **Vishwa Basnagoda** using the person buttons or the dashboard cards. Add tasks and daily logs from the selected view.

## Data and privacy limitations

- Both names are **workspace labels, not logins**. Anyone who can visit the site can open it, and anyone sharing a browser profile can switch between the two workspaces and access that browser's records. This does **not** restrict the website to two people.
- All records remain in **localStorage in each browser**, with no database or device synchronization. Data Vishwa enters on Vishwa's computer is not visible on Neelaka's computer, and vice versa. Do not expect shared dashboards to show remote updates.
- To restrict access to *exactly* two authenticated users and share live work records across devices, you must add authenticated backend storage (e.g. Supabase Auth and Postgres with row-level security) and authorize only the two real accounts. GitHub Pages alone is not sufficient; do not use a front-end-only PIN or password as access protection.
- Avoid storing sensitive vulnerabilities, incident evidence, credentials, and other confidential corporate content in a publicly hosted site.
- CSV and print/PDF reports are scoped to the selected person. JSON backups and imports include/replace **both** local workspaces, so treat those files carefully. All task IDs must be unique across the two workspaces.
- Back up with JSON before clearing browser data or moving devices. An import of an original single-person backup restores those entries under Neelaka's workspace, replacing both current workspaces only with explicit confirmation.

## Features preserved

Task creation/edit/delete, daily activity log, progress/status/priority/deadlines, calendar, timeline, weekly/monthly reports, CSV export, print/PDF, and JSON backup/restore.
