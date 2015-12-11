# Developer environment

In order to install the project for develop purpose you need to follow this guide.

***

## Windows user installation

### Requirements

In onder to install this dependencies you need to install:
* git for windows: http://www.git-scm.com/

### Steps

1. clone this repository: https://github.com/Sezzh/tifis_platform/

2. run the nt_dev.sh script
```sh
$ ./nt_dev.sh
```

3. Time to config the database. This project use postgreSQL 9.4.4. Inside psql you have to entry this commands:
```sh
$ CREATE DATABASE myproject;
$ CREATE USER myprojectuser WITH PASSWORD 'password';
$ ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
$ ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
$ ALTER ROLE myprojectuser SET timezone TO 'UTC';
$ GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
```

 
 