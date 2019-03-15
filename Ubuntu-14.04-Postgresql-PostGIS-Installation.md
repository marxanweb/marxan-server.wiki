PostGIS 10.7:  
==============  
sudo apt-get update  
sudo apt-get remove postgresql-9.3 postgresql-client-9.3 postgresql-client-common postgresql-common postgresql-doc  postgresql-doc-9.3  
sudo apt-get update  
echo "deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list  
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -  
sudo apt-get update  
sudo apt-get install postgresql-client-10 postgresql-10 libpq-dev postgresql-server-dev-10 postgresql-10-postgis-2.4  postgresql-10-postgis-2.4-scripts postgis  
sudo apt-get update  

sudo vi /etc/postgresql/10/main/pg_hba.conf   
REPLACE:  
local   all             postgres                                peer  
WTIH:  
local   all             postgres                                peer  
local   all             all                                     password  

sudo su postgres  
createuser -P -s jrc  
(password thargal88)  
createdb -T template0 marxanserver  
psql -c 'CREATE EXTENSION IF NOT EXISTS postgis;'     
psql -h 127.0.0.1 -d marxanserver -U jrc -f /home/ubuntu/workspace/dump.sql    