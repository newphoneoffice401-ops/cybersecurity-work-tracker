# Cybersecurity Work Tracker

A single-file, static cybersecurity activity tracker ready for GitHub Pages. No server or database is required.

## Publish to GitHub Pages

1. Sign in to https://github.com/ and select **New repository**.
2. Name the repository `cybersecurity-work-tracker`. Set its visibility to **Public** for a standard free GitHub Pages deployment. Create the repository.
3. Extract this ZIP file on your device. In your new repository, choose **Add file → Upload files** and upload `index.html`, `.nojekyll`, and `README.md` from the extracted folder. Commit the files to the `main` branch.
4. Open **Settings → Pages** in the repository. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, and click **Save**.
5. After deployment is complete, open `https://YOUR-GITHUB-USERNAME.github.io/cybersecurity-work-tracker/` (replace `YOUR-GITHUB-USERNAME` with your GitHub username).

You can edit the site later by updating `index.html` in the repository.

## Storage and security

- Tasks and daily activity logs are saved to **this browser's localStorage**, not to GitHub or a server. Your manager will NOT see your entries on their device, even with the same site URL.
- Records do **not** automatically sync across devices or browsers. Use **Reports & Export → Download JSON backup** before switching browsers/devices; import the backup to restore your own records.
- The web app is not password-protected and GitHub Pages hosting alone provides no user authentication, access controls, or shared database.
- A public GitHub repository and its deployed HTML are visible to anyone. This HTML includes the name **Neelaka Nilakshana** and the example task **VAPT – SmartRep**, but no personal activity records are included in the source file. Review these before publishing.
- Do not enter private credentials, sensitive vulnerability findings, confidential evidence, or other internal company information. Follow your organization's approval and data-handling policies when publishing a work-related tool.

## Included features

Tasks, daily logs, dashboard, calendar, timeline, weekly/monthly reports, CSV export, print/PDF, and JSON backup/restore.
