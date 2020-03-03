1. Instalamos [MySQL Community Server 8.0.19](https://dev.mysql.com/downloads/mysql/). Seguimos los pasos y creamos una contraseña temporal para el usuario root.

2. Abrimos una consola de mysql:

`mysql -u root -p`

 y la contraseña que hemos configurado en la instalación.

3. Cambiamos la contraseña de root:

`UPDATE mysql.user SET authentication_string='password' WHERE user='root' and host='localhost';`


4. Creamos la base de datos de nuestro proyecto:

`CREATE DATABASE IF NOT EXISTS oculusdb;
ALTER DATABASE oculusdb   DEFAULT CHARACTER SET utf8   DEFAULT COLLATE utf8_general_ci;
CREATE USER 'oculusdb'@'%' IDENTIFIED BY 'oculusdb';
GRANT ALL PRIVILEGES ON *.* TO 'oculusdb'@'%' WITH GRANT OPTION;`

