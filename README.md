## Estructura del archivo `docker-compose.yml` ( NIVEL 1 + NIVEL 2 )

**En esta práctica definiremos un entorno de contenedores multi-servicio para desplegar PrestaShop de forma local. Está compuesto por tres servicios principales:**

### Servicios definidos

**- **`db`**: Servicio de base de datos MariaDB que almacena toda la información de PrestaShop. Usa un volumen para persistir los datos en `/var/lib/mysql` y carga sus credenciales desde el archivo `.env`.**


**- **`prestashop`**: Aplicación principal de la tienda, configurada para instalarse automáticamente en español (España). Se conecta a la base de datos mediante variables de entorno y persiste sus archivos en un volumen montado en `/var/www/html`.**


**- **`phpmyadmin`**: Interfaz web para gestionar la base de datos, accesible en el puerto 8081. Se conecta al servicio `db` usando las mismas credenciales definidas en `.env`.**


### Archivo `.env` ( NIVEL 2: SEGURIDAD, BUENA PRÁCTICA )

**Para cumplir con buenas prácticas de seguridad, todas las credenciales (contraseñas, correos, nombres, etc.) se han extraen del archivo `docker-compose.yml` y se almacenan en un archivo llamado `.env` desde el cual se interpolarán las variables de entorno. Este archivo contiene:**


```env
MYSQL_ROOT_PASSWORD=renaido
MYSQL_DATABASE=prestashop
MYSQL_USER=admin
MYSQL_PASSWORD=renaido
ADMIN_MAIL=salvarezmonzon@danielcastelao.org
ADMIN_PASSWD=renaido