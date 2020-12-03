Data Source

The data for the online Rose City Resource Guide (RCR) is sourced from Airtable tables. The data in Airtable is updated by Street Roots staff.

RCR imports the data via an Extract, Transform, Load (ETL) process.

An admin (secure login) page on RCR provides user interface for the ETL process. The ETL process is a two-step process. The first step imports the data to a preview table within the database. It provides a special link that can be used to preview the site with the imported data. The data in the preview table can be viewed on the main RCR site by adding a "?datatable=staging" or "&datatable=staging" query parameter to the URL of the page and reloading it. When the site is loaded with preview data, a banner appears on the top of the page to inform the user.

The "Import to Preview Site" process (a friendly name for the ETL process) invokes a Python script to run on the server. This script connects to Airtable, imports the data using the Airtable API, then merges and finalizes the data into a staging table.

The "Import to Live Site" process invoked a SQL function that drops the production data table and re-creates it from the preview/staging table.