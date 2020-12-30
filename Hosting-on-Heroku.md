This application can be hosted on any suitable hosting service, though the original application is hosted on Heroku and the code is adjusted to accommodate the Heroku hosting environment. Slight adjustments may be required to host on a different platform.

To begin, fork this application in GitHub and create a Heroku account and application.
Run the following commands from Heroku CLI or use the web console to add build packs:
```heroku buildpacks:set heroku/nodejs -a <name-of-app>```
```heroku buildpacks:add --index 2 heroku/python -a <name-of-app>```

Then, configure Heroku to deploy the main branch automatically from GitHub to the Heroku app.

Next, create and assign a postgres instance to the Heroku app hosting the application. This step must also be done if creating additional apps which need to connect to the same database, and also each time a Preview App is generated from a pull request if that feature is enabled. It can be performed from the command line with ```heroku addons:attach <postgres-instance-name> -a <app-name>```

Note that the database needs a one-time initialization prior to first use of the application. This is done by running the SQL script located in /config/create.sql. This script does NOT create the tables containing data, since those are created during the ETL process.

There is currently no test data available to import into the database.

This application contains an ETL feature that pulls in data from Airtable tables, and it does so in a way that is unique to Street Roots. Thus, the code for the ETL process will need to be adjusted to pull from a different set of Airtable tables or other source of data.

If the need arises to rotate postgres credentials, run the following command:
```heroku pg:credentials:rotate <DATABASE_NAME> -a <APP_NAME>```