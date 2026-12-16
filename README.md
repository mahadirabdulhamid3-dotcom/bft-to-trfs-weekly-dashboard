# bft-to-trfs-weekly-dashboard
Static website for the BFT to TRFS weekly monitoring dashboard

## Publish a shared report

The dashboard loads `shared-history.json` when it opens. The file is public, so
anyone who can access the website can view every week and row in it. Do not
publish confidential or personal information.

To publish or update the report:

1. Open the dashboard, upload the Excel workbook, and select **Export history**.
2. Rename the downloaded JSON file to `shared-history.json`.
3. In this repository, replace the existing `shared-history.json` with that
   file and commit the change to `main`.
4. Wait for the GitHub Pages deployment to finish, then reload the dashboard.

Viewers will load the published history automatically. New Excel uploads are
still saved only in the uploader's browser until the updated history file is
published.
