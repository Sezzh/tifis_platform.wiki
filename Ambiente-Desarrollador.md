# Ambiente Desarrollador

Con el fin de instalar el proyecto con propositos de desarrollo, usted necesita seguir esta guía.

***

## Instalación para Windows

###Requerimientos

Con el fin de instalar estas dependencias, usted debe cumplir estos requisitos:
* git para windows: http://www.git-scm.com/

### Pasos

1. Clone este repositorio: https://github.com/Sezzh/tifis_platform/

2. Cambie a modo desarrollo con git.
  ```sh
git checkout develop
```

3. Ejecute el nt_dev.sh script.

  ```sh
./nt_dev.sh
```
4. Ahora se configura la base de datos. Este proyecto utiliza postgreSQL 9.4.4. Dentro de psql usted debe introducir los siguientes comandos:
  ```sql
CREATE DATABASE myproject;
CREATE USER myprojectuser WITH PASSWORD 'password';
ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
ALTER ROLE myprojectuser SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
```

5. La configuración para la traducción. Para hacer archivos .po en Windows usted tiene que ejecutar: translation_nt.sh script con privilegios de administrador en la ventana de windows git.

  ```sh
./translation_nt.sh
```
6. Despues de ejecutar el script tendremos una carpeta "__gettext-utils__" dentro de la carpeta "__program files (x86)__"  que añade la ruta a sus variables de entorno.

  ```sh
C:\Program Files (x86)\gettext-utils\bin
```

Con esto, usted esta listo para desarrollar mas cosas en este proyecto.
Disfrutelo. :+1: 


***

## Instalación en GNU/Linux 

### Requirimientos

Con el fin de instalar estas dependencias, usted debe cumplir estos requisitos:
* git para windows: http://www.git-scm.com/

### Pasos

1. Clone este repositorio: https://github.com/Sezzh/tifis_platform/

2.Cambie a modo desarrollo con git.
  ```sh
git checkout develop
```

3. Conceder permisos al archivo unix_dev.sh

  ```sh
 sudo chmod 775 unix_dev.sh
```

4. Ejecutar el script unix_dev.sh 

  ```sh
./unix_dev.sh
```

5. Ahora se configura la base de datos. Este proyecto utiliza postgreSQL 9.4.4. Dentro de psql usted debe introducir los siguientes comandos:
  ```sql
CREATE DATABASE myproject;
CREATE USER myprojectuser WITH PASSWORD 'password';
ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
ALTER ROLE myprojectuser SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
```

Con esto, usted esta listo para desarrollar mas cosas en este proyecto.
Disfrutelo. :+1: 