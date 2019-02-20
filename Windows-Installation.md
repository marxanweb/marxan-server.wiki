### Windows installation on Windows Server® 2008 R2
1. Install Chrome and disable enhanced security
2. Download source files and extract (e.g. to C:\Users\a_cottam\marxan-server-0.32)
3. Install miniconda Python 2.7 from [here](https://docs.conda.io/en/latest/miniconda.html)
4. Run Anaconda command prompt and install Python dependencies  
`conda install tornado psycopg2 pandas gdal colorama `
5. Install MapBox client  
`pip install mapbox`
6. Download and run Postgresql 9.3.25 installer for windows from [here](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
7. Install PostGIS Spatial Extensions at the end of the Postgresql installer (make sure you select 'Yes' when it asks 'Would you like us to register the GDAL_DATA environment variable?') 
8. Run Anaconda command prompt, navigate to the PostgreSQL bin folder and create the PostGIS user (with password thargal88)    
`(base) C:\Program Files\PostgreSQL\9.3\bin>createuser -P -s -U postgres jrc`
9. Create the PostGIS database  
`(base) C:\Program Files\PostgreSQL\9.3\bin>createdb -T template0 -U postgres marxanserver`
10. Add the PostGIS extensions  
`psql -U postgres -c "CREATE EXTENSION IF NOT EXISTS postgis;"`  
`psql -U postgres -c "CREATE EXTENSION IF NOT EXISTS postgis_topology;"`
11. Import the data  
`psql -h 127.0.0.1 -d marxanserver -U jrc -f C:\Users\a_cottam\marxan-server-0.32\dump.sql`
12. Start PostGIS  
`net start postgresql-9.3.25`  
Or from Windows Control Panel (under Services) 
13. Start the marxan-server  
`(base) C:\Users\a_cottam\marxan-server-0.32\> python webAPI_tornado.py`

### Troubleshooting  
UnsatisfiableError: The following specifications were found to be in conflict: 
  - gdal -> numpy 1.8* -> python 2.6* -> vc 9
  - python 3.6*
Use "conda info <package>" to see the dependencies for each package.

This is because you are using Anaconda3 instead of Anaconda2.

Stopping the Server without a Break key:  
Try CTRL + Fn + Pause