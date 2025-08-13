Opción A — Con el script sql/mysql_schema.sql (RECOMENDADA)

    Crea la BD pd_daniel_tapias_ritchie, tablas, claves e índices de una.

En Windows (PowerShell/CMD)

    Abre la terminal dentro de la carpeta project\.

    Ejecuta:

mysql -u root -p < sql\mysql_schema.sql

    Si no reconoce mysql, usa la ruta completa:

"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root -p < sql\mysql_schema.sql

En Ubuntu / WSL

    Abre la terminal en project/ y (si hace falta) inicia MySQL:

sudo service mysql start

    Ejecuta:

mysql -u root -p < sql/mysql_schema.sql

Verifica

Entra al cliente:

mysql -u root -p

y dentro:

SHOW DATABASES LIKE 'pd_daniel_tapias_ritchie';
USE pd_daniel_tapias_ritchie;
SHOW TABLES;

Deberías ver: platform, customer, invoice, transaction.

IMPORTANTE: el script hace DROP DATABASE IF EXISTS y luego CREATE DATABASE.
Si ya cargaste datos y no quieres borrarlos, no lo vuelvas a correr completo.
