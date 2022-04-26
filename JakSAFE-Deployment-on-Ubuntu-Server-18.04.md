# JakSAFE Deployment on Ubuntu Server 18.04

## Description

Last updated: 26 April 2022

## Requirements

* Ubuntu Server (tested on version 18.04.6)

## Installation

### Initial configuration

```
# set server timezone
date
sudo dpkg-reconfigure tzdata
  Asia
  Jakarta

# configure static ip address for server
sudo nano /etc/netplan/00-installer-config.yaml
  network:
      ethernets:
          enp0s3:
              dhcp4: no
              addresses: [192.168.1.234/24]
              gateway4: 192.168.1.1
              nameservers:
                addresses: [8.8.8.8,8.8.4.4]
      version: 2
sudo netplan apply
ifconfig
ping google.com

# update and upgrade to latest packages
sudo apt update
sudo apt upgrade -y

# reboot to finalize update
sudo reboot
```

### Install base libraries and virtualenv (Python Virtual Environment)

```
cd ~
sudo apt update
sudo apt install -y build-essential python-pip python-dev software-properties-common git
sudo pip2 install virtualenv virtualenvwrapper
echo 'export WORKON_HOME=$HOME/.virtualenvs' | tee --append ~/.bashrc > /dev/null
echo 'source /usr/local/bin/virtualenvwrapper.sh' | tee --append ~/.bashrc > /dev/null
source ~/.bashrc
```

### Install PostgreSQL, PostGIS, and devel library

```
# do not use default postgresql 10
#sudo apt install -y postgresql postgresql-contrib libpq-dev postgis

# use postgresql 9.6 from postgresql repo
sudo touch /etc/apt/sources.list.d/pgdg.list
echo 'deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main' | sudo tee --append /etc/apt/sources.list.d/pgdg.list > /dev/null
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

sudo apt update
sudo apt install -y postgresql-9.6 postgresql-contrib-9.6 postgresql-9.6-postgis-2.4 libpq-dev
  Ok

# check postgresql version
pg_config --version
  PostgreSQL 9.6.24

# configure postgresql for password authentication
sudo cp /etc/postgresql/9.6/main/pg_hba.conf /etc/postgresql/9.6/main/pg_hba.conf.orig
echo 'local all all md5' | sudo tee --append /etc/postgresql/9.6/main/pg_hba.conf > /dev/null
echo 'host all all 127.0.0.1/32 md5' | sudo tee --append /etc/postgresql/9.6/main/pg_hba.conf > /dev/null
sudo cp /etc/postgresql/9.6/main/postgresql.conf /etc/postgresql/9.6/main/postgresql.conf.orig
echo "listen_addresses = '*'" | sudo tee --append /etc/postgresql/9.6/main/postgresql.conf > /dev/null
sudo systemctl restart postgresql

# !!!only for development: allow connecting to db from any host
echo 'host all all 0.0.0.0/0 md5' | sudo tee --append /etc/postgresql/9.6/main/pg_hba.conf > /dev/null
sudo systemctl restart postgresql
```

### Install MySQL

```
sudo apt install -y mysql-server libmysqlclient-dev

# configure mysql security
sudo mysql_secure_installation
  n
  mysqlrootuserpassword
  y
  y
  y
  y

# enable password authentication for mysql root user
sudo mysql
  SELECT user,authentication_string,plugin,host FROM mysql.user;
  ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'mysqlrootuserpassword';
  FLUSH PRIVILEGES;
  exit

# check mysql version
mysqld --version
  mysqld  Ver 5.7.37-0ubuntu0.18.04.1 for Linux on x86_64 ((Ubuntu))
```

### Prepare JakSAFE MySQL user and database

```
# create jaksafe database and user
mysql -u root -p
  mysqlrootuserpassword
  create database jaksafe;
  GRANT ALL PRIVILEGES ON jaksafe.* TO 'jaksafe'@'localhost' IDENTIFIED BY 'jaksafepassword';
  SET PASSWORD FOR 'jaksafe'@'localhost' = PASSWORD('jaksafepassword');
  FLUSH PRIVILEGES;
  exit

# test connecting to database
mysql -u jaksafe -p jaksafe
  jaksafepassword
  exit

# !!!only for development: allow connecting to db from any host
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
  #bind-address           = 127.0.0.1
  bind-address           = 0.0.0.0
mysql -u root -p
  mysqlrootuserpassword
  GRANT ALL PRIVILEGES ON jaksafe.* TO 'jaksafe'@'%' IDENTIFIED BY 'jaksafepassword' WITH GRANT OPTION;
  FLUSH PRIVILEGES;
  exit
sudo systemctl restart mysql
```

### Prepare JakSAFE PostgreSQL role and database

```
# set password for postgres user
sudo -u postgres psql --command="ALTER USER postgres WITH PASSWORD 'postgresuserpassword';"

# create jaksafe role
sudo -u postgres psql --command="CREATE ROLE jaksafe LOGIN PASSWORD 'jaksafepassword' NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;"

# create jaksafe database
sudo -u postgres psql --command="CREATE DATABASE jaksafe_hazard WITH OWNER jaksafe;"
sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE jaksafe_hazard TO jaksafe;"
sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" jaksafe_hazard

# test connection to db
psql -h localhost -U jaksafe jaksafe_hazard
  jaksafepassword
  \d
  \q

# check postgis version
sudo -u postgres psql -d jaksafe_hazard -c "SELECT postgis_full_version()"
  POSTGIS="2.4.4 r16526" PGSQL="96" GEOS="3.7.1-CAPI-1.11.1 27a5e771" PROJ="Rel. 4.9.3, 15 August 2016" GDAL="GDAL 2.2.3, released 2017/11/20" LIBXML="2.9.4" LIBJSON="0.12.1" LIBPROTOBUF="1.2.1" TOPOLOGY RASTER
```

### Install QGIS and other library requirements

```
sudo apt update

# install qgis 2.18.17
sudo apt install -y qgis python-qgis qgis-plugin-grass

# install locale library requirements for pdf report generation
sudo apt install -y language-pack-id
```

### Create a new virtualenv and pull the source code from the JakSAFE repo

```
# create a new virtualenv called 'jaksafe' with
# --system-site-packages flag to access pyqgis package
# cd to the virtualenv home directory ~/.virtualenvs/jaksafe
mkvirtualenv --system-site-packages jaksafe
lsvirtualenv
cdvirtualenv
pwd

# clone from https://github.com/geoenvo/jaksafe-engine.git
git clone https://github.com/geoenvo/jaksafe-engine.git
cd jaksafe-engine

# install requirement for matplotlib library
sudo apt install -y libpng-dev
sudo apt install -y libfreetype6-dev libxft-dev

# install all requirements
cat requirements.txt
  Django==1.9.10
  gunicorn==19.3.0
  MySQL-python==1.2.5
  supervisor==3.1.3
  django-ckeditor==4.5.3
  django_extended_flatpages==0.1
  matplotlib==1.4.3
  #pandas==0.16.0
  simplejson==3.6.5
  SQLAlchemy==1.0.9
  psycopg2==2.4.5
  django-leaflet==0.18.0
  djangorestframework==3.3.2
  djangorestframework-gis==0.10.1
  python-magic==0.4.11
  -e git+https://github.com/geoenvo/django-chartit#egg=django_chartit
  pandas==0.24.2
  requests==2.12.0
pip install -r requirements.txt

# verify that the packages are installed
pip list
  Package                   Version Location
  ------------------------- ------- --------------------------------------------------
  Django                    1.9.10
  django-chartit            0.1     /home/user/.virtualenvs/jaksafe/src/django-chartit
  django-ckeditor           4.5.3
  django-extended-flatpages 0.1
  django-leaflet            0.18.0
  djangorestframework       3.3.2
  djangorestframework-gis   0.10.1
  funcsigs                  1.0.2
  gunicorn                  19.3.0
  matplotlib                1.4.3
  meld3                     2.0.1
  mock                      3.0.5
  MySQL-python              1.2.5
  nose                      1.3.7
  numpy                     1.16.6
  pandas                    0.24.2
  pip                       20.3.4
  psycopg2                  2.4.5
  pyparsing                 2.4.7
  python-dateutil           2.8.2
  python-magic              0.4.11
  pytz                      2022.1
  requests                  2.12.0
  setuptools                44.1.1
  simplejson                3.6.5
  six                       1.16.0
  SQLAlchemy                1.0.9
  supervisor                3.1.3
  wheel                     0.37.1

# deactivate virtualenv
deactivate
```

### Edit JakSERVICE configuration file

```
workon jaksafe
cdvirtualenv
cd jaksafe-engine/jaksafe/jaksafe/jakservice
cp global_conf.cfg.sample global_conf.cfg
nano global_conf.cfg
  # set [database configuration] and [psql_database_configuration]
  [database_configuration]
  url_address = 127.0.0.1
  user = jaksafe
  paswd = jaksafepassword
  database_name = jaksafe
  port = 3306
  
  [psql_database_configuration]
  ip_address = localhost
  user = jaksafe
  passwd = jaksafepassword
  database_name = jaksafe_hazard
  port = 5432
  
  [file_output]
  output_hazard_summary_report =
  
  [qgis_conf]
  qgis_install_path = /usr

  # set [dims_conf]: url_dims
  url_dims = http://bpbd.jakarta.go.id/cgi-bin/flr
  
  # set [folder_conf]:
  # example: /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice
  project_folder = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice
  auto_folder = relative path from jakservice dir (use default: ../uploaded/jakservice/auto)
  adhoc_folder = relative path from jakservice dir (use default: ../uploaded/jakservice/adhoc)
  
  # set [directory]:
  # set absolute path for all, default settings below is provided for example:
  resource = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/auto/resource/
  assumptions = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/auto/input/assumptions/
  aggregate = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/auto/input/aggregat/
  log = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jaksafe/uploaded/jakservice/auto/output/log/
  impact = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/auto/output/impact/
  report = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/auto/output/report/
  hazard = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/auto/output/hazard/
  log_adhoc = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/adhoc/output/log/
  impact_adhoc = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/adhoc/output/impact/
  report_adhoc = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/adhoc/output/report/
  hazard_adhoc = /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/uploaded/jakservice/adhoc/output/hazard/

# make new input dir path
#mkdir -p adhoc/input/predef

#Copy JakSERVICE input files to JakSAFE webapp uploaded directory
cp -R auto adhoc ../uploaded/jakservice/
```

### Restore JakSAFE db tables from dump

```
mkdir ~/jaksafe_dbdumps

# upload db dumps to ~/jaksafe_dbdumps
  20220331_jaksafe_hazard.backup
  20220331_jaksafe.sql
  20160513_jaksafe_hazard.backup
  boundary_rw_jaksafe.backup
  jaksafe3_synced.sql

cd ~/jaksafe_dbdumps

pg_restore --host localhost --port 5432 --username "postgres" --dbname "jaksafe_hazard" --password --schema-only --no-owner --role=jaksafe --verbose 20220331_jaksafe_hazard.backup
  postgresuserpassword
pg_restore --host localhost --port 5432 --username "postgres" --dbname "jaksafe_hazard" --password --data-only --no-owner --role=jaksafe --disable-triggers --verbose 20220331_jaksafe_hazard.backup
  postgresuserpassword

# import rw boundary (!!! skip if dbdump is >= 20220331)
pg_restore --host localhost --port 5432 --username "postgres" --dbname "jaksafe_hazard" --password --schema-only --no-owner --role=jaksafe --verbose boundary_rw_jaksafe.backup
  postgresuserpassword
pg_restore --host localhost --port 5432 --username "postgres" --dbname "jaksafe_hazard" --password --data-only --no-owner --role=jaksafe --disable-triggers --verbose boundary_rw_jaksafe.backup
  postgresuserpassword

sudo -u postgres psql jaksafe_hazard --command="GRANT ALL ON ALL TABLES IN SCHEMA public to jaksafe;"
sudo -u postgres psql jaksafe_hazard --command="GRANT ALL ON ALL SEQUENCES IN SCHEMA public to jaksafe;"
sudo -u postgres psql jaksafe_hazard --command="GRANT ALL ON ALL FUNCTIONS IN SCHEMA public to jaksafe;"

# skip below since db functions already restored from backup
#psql -h localhost -U postgres -a -d jaksafe_hazard -f /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jakservice/auto/input/sql/sql_query_generate_function.sql

# create predef tables (!!! skip if dbdump is >= 20220331)
psql -h localhost -U postgres -a -d jaksafe_hazard -f /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe_etc/predef_pgsql.sql
  postgresuserpassword

mysql -u jaksafe -p jaksafe < 20220331_jaksafe.sql
  jaksafepassword

# create predef tables (!!! skip if dbdump is >= 20220331)
mysql -u jaksafe -p jaksafe < /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe_etc/predef_mysql.sql
  jaksafepassword
```

### Configure JakSAFE webapp

```
workon jaksafe
cdvirtualenv
cd jaksafe-engine/jaksafe
cp jaksafe/settings.py.sample jaksafe/settings.py
nano jaksafe/settings.py
  # generate new secret key from http://www.miniwebtool.com/django-secret-key-generator/
  SECRET_KEY = 'new_secret_key'
  
  # disable debug mode for production
  #DEBUG = True
  DEBUG = False
  
  # set ALLOWED_HOSTS for production
  # wildcard * is unsafe, should use jaksafe.domain
  #ALLOWED_HOSTS = []
  #ALLOWED_HOSTS = ['jaksafe.domain']
  ALLOWED_HOSTS = ['*']
  
  # adjust the MySQL database connection settings in DATABASES
  # adjust the PostgreSQL database connection settings in DATABASES
  DATABASES = {
      'mysql': {
          #'ENGINE': 'django.db.backends.sqlite3',
          #'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
          'ENGINE': 'django.db.backends.mysql',
          'NAME': 'jaksafe',
          'USER': 'jaksafe',
          'PASSWORD': 'jaksafepassword',
      },
      'pgdala': {
          #'ENGINE': 'django.db.backends.sqlite3',
          #'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
          'ENGINE': 'django.db.backends.postgresql_psycopg2',
          'NAME': 'jaksafe_hazard',
          'USER': 'jaksafe',
          'HOST' : 'localhost',
          'PORT' : '5432',
          'PASSWORD': 'jaksafepassword',
      },
      'default': {
          #'ENGINE': 'django.db.backends.sqlite3',
          #'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
          'ENGINE': 'django.contrib.gis.db.backends.postgis',
          'NAME': 'jaksafe_hazard',
          'USER': 'jaksafe',
          'HOST' : 'localhost',
          'PORT' : '5432',
          'PASSWORD': 'jaksafepassword',
      }
  }
  # adjust the jakservice dirs (use the default)
  # check PYTHON_EXEC path (default is to use the ‘JakSAFE’ virtualenv Python binary)
  
  # comment lines below
  #GEOS_LIBRARY_PATH = 'C:\\OSGeo4W\\bin\\geos_c.dll'
  #GDAL_LIBRARY_PATH = 'C:\\OSGeo4W\\bin\\gdal111.dll'

# rename existing tables blocking migration (!!! skip if dbdump is >= 20220331)
psql -h localhost -U jaksafe jaksafe_hazard
  alter table adhoc_dala_result rename to adhoc_dala_result_backup;
  alter table auto_dala_result rename to auto_dala_result_backup;

!!!! libgeos-dev breaks django 1.9.x due to version name
  GEOSException: Could not parse version info string "3.7.1-CAPI-1.11.1 27a5e771"
  WORKAROUND instead of upgrading django
  https://stackoverflow.com/questions/18643998/geodjango-geosexception-error
  workon jaksafe
  cdvirtualenv
  cd lib/python2.7/site-packages/django/contrib/gis/geos
  cp libgeos.py libgeos.py.orig
  nano libgeos.py
      def geos_version_info():
          ####ver = geos_version().decode()
          ver = geos_version().decode().split(' ')[0]
  cdvirtualenv
  cd jaksafe-engine/jaksafe

# check migrations status
python manage.py showmigrations

# run any missed migrations (!!! skip if dbdump is >= 20220331)
python manage.py migrate

# copy assets to static root
python manage.py collecstatic
  yes

# SKIP SECTION START
#python manage.py makemigrations
#python manage.py migrate
#python manage.py migrate --database=pgdala
#nano jaksafe/settings.py
  # uncomment extended_flatpages in INSTALLED_APPS
#python manage.py createsuperuser
  # create the admin account
  user: admin
  pass: admin123
# SKIP SECTION END
```

### Run JakSAFE webapp

```
# test run jaksafe web in screen session
screen -S jaksafe
workon jaksafe
cdvirtualenv
cd jaksafe-engine/jaksafe
python manage.py runserver 0.0.0.0:8080
# press ctrl-a then d to exit screen session

# access http://serverip:8080
  login with admin theadminpassword

# set jaksafe webapp and jakservice cron jobs
crontab -e
  @reboot /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/manage.py runserver 0.0.0.0:8080
  22 0 * * * /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice/run_dalla_auto_revision.py > /dev/null 2>&1
  24 0 * * * /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice/run_dalla_auto_revision.py > /dev/null 2>&1
sudo crontab -e
  59 5 * * * /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice/run_dalla_auto_revision.py
  59 11 * * * /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice/run_dalla_auto_revision.py
  59 17 * * * /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice/run_dalla_auto_revision.py
  59 23 * * * /home/user/.virtualenvs/jaksafe/bin/python /home/user/.virtualenvs/jaksafe/jaksafe-engine/jaksafe/jaksafe/jakservice/run_dalla_auto_revision.py
```

### JakSAFE deployment done!

### ETC: notes

```
cd ~/jaksafe_dbdumps

# backup postgresql db
pg_dump --host 127.0.0.1 --port 5432 --username "postgres" --format custom --blobs --verbose --file "YYYYMMDD_jaksafe_hazard.backup" "jaksafe_hazard"
  postgresuserpassword

# backup mysql db
mysqldump -u root -p jaksafe > YYYYMMDD_jaksafe.sql
  mysqlrootuserpassword
```
