## Quick Start RCR:

To start this application in development, clone the repository.

There are two `package.json` files for installing modules in the client and server.

For the server:

```
cd ./rose-city-resource
npm install
```

For the client:

```
cd ./rose-city-resource/client
npm install
```

Additionally, environment variables are required to run the server.

```DATABASE_URL``` - the fully-qualified database connection string. Heroku automatically manages and creates an environment variable called DATABASE_URL for postgres which is subject to change at any time by Heroku. By reading this environment variable, the application will always have a valid connection string to the database. This means we need to use the DATABASE_URL environment variable rather than hard-coding the connection string. For local development using the Heroku database, the connection string will need to be copied to a local environment variable. This connection string may be found on Heroku either in the list of environment variables or in the details of the Postgres add-on. Run the ```env``` command to verify that the terminal session running the command ```npm run dev``` contains the proper environment variables. The same caveat applies to the Airtable API key and base ID, which need to be present on the local terminal session in order to run the Python script successfully.

To run the Python script (part of the ETL process) python 3 and the following modules must be installed.
(Please refer to platform-specific documentation to install Python 3 on your operating system)

NOTE: you may need to have postgres installed locally and to have restarted the machine to install all of the python dependencies, however postgres does not need to be running or configured as a background service

Recommended: install all packages at once: ```python3 -m pip install -r requirements.txt```
(requirements.txt is located in the root of the rose-city-resource repository)

OR

```python3 -m pip install psycopg2-binary```

```python3 -m pip install airtable-python-wrapper```

```python3 -m pip install pandas```

```python3 -m pip install geopy```

The following environment variables are required by the python script:

```AIRTABLE_API_KEY``` - the API key for the Airtable account

```AIRTABLE_BASE_ID``` - the ID for the relevant Airtable database



To run the stack in development after installs, change back to the root directory and run:

```
npm run dev
```
