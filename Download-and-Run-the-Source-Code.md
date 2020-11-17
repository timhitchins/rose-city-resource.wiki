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

```DATABASE_URL``` - the fully-qualified database connection string.

To run the Python script (part of the ETL process) python 3 and the following modules must be installed.
(Please refer to platform-specific documentation to install Python 3 on your operating system)

```python -m pip install psycopg2```

```python -m pip install airtable-python-wrapper```

```python -m pip install pandas```

```python -m pip install geopy```

The following environment variables are required by the python script:

```AIRTABLE_API_KEY``` - the API key for the Airtable account

```AIRTABLE_BASE_ID``` - the ID for the relevant Airtable database



To run the stack in development after installs, change back to the root directory and run:

```
npm run dev
```
