# Developer environment

In order to install the project for develop purpose you need to follow this guide.

***

## Windows user installation

### Requirements

In order to install these dependencies, you have to accomplish this requirements:
* git for windows: http://www.git-scm.com/

### Steps

1. clone this repository: https://github.com/Sezzh/tifis_platform/

2. Change to develop branch with git.
  ```sh
git checkout develop
```

3. run the nt_dev.sh script.

  ```sh
./nt_dev.sh
```

4. Time to configure the database. This project use postgreSQL 9.4.4. Inside psql you have to enter this commands:
  ```sql
CREATE DATABASE myproject;
CREATE USER myprojectuser WITH PASSWORD 'password';
ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
ALTER ROLE myprojectuser SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
```

5. The translation configuration. In order to make .po files in Windows you have to run the: translation_nt.sh script with admin privileges on windows git bash.

  ```sh
./translation_nt.sh
```
6. after run the script we are going to have a "__gettext-utils__" folder into our "__program files (x86)__" folder, and now just add that path to your environment variables.

  ```sh
C:\Program Files (x86)\gettext-utils\bin
```

With this you are ready to develop more stuff for this project.
Enjoy! :+1: 

***

## GNU/Linux user installation

### Requirements

In order to install these dependencies, you have to accomplish this requirements:
* git for Linux: http://www.git-scm.com/

### Steps

1. clone this repository: https://github.com/Sezzh/tifis_platform/

2. Change to develop branch with git.
  ```sh
git checkout develop
```

3. grant permissions to the file unix_dev.sh

  ```sh
 sudo chmod 775 unix_dev.sh
```

4. run the unix_dev.sh script.

  ```sh
./unix_dev.sh
```

5. Time to configure the database. This project use postgreSQL 9.4.4. Inside psql you have to enter this commands:
  ```sql
CREATE DATABASE myproject;
CREATE USER myprojectuser WITH PASSWORD 'password';
ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
ALTER ROLE myprojectuser SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
```

With this you are ready to develop more stuff for this project.
