# TAREA 06 : INSTALACIÓN DE UN SGE 🐋⚓

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Compose](https://img.shields.io/badge/docker--compose-384d54?logo=docker&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white)
![PrestaShop](https://img.shields.io/badge/PrestaShop-DF0067?logo=prestashop&logoColor=white)
![phpMyAdmin](https://img.shields.io/badge/phpMyAdmin-6C78AF?logo=phpmyadmin&logoColor=white)

## ESTRUCTURA DEL ARCHIVO `docker-compose.yml` ( NIVEL 1 + NIVEL 2 ) 🏗️

> [!NOTA]
> **En esta práctica definiremos un entorno de contenedores multi-servicio para desplegar PrestaShop de forma local. Está compuesto por tres servicios principales:**

### SERVICIOS DEFINIDOS 🧰

**- **`db`**: Servicio de base de datos MariaDB que almacena toda la información de PrestaShop. Usa un volumen para persistir los datos en `/var/lib/mysql` y carga sus credenciales desde el archivo `.env`.**


**- **`prestashop`**: Aplicación principal de la tienda, configurada para instalarse automáticamente en español (España). Se conecta a la base de datos mediante variables de entorno y persiste sus archivos en un volumen montado en `/var/www/html`.**


**- **`phpmyadmin`**: Interfaz web para gestionar la base de datos, accesible en el puerto 8081. Se conecta al servicio `db` usando las mismas credenciales definidas en `.env`.**

---

```yaml
services:
  db:
    image: mariadb:10.6
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    command: --default-authentication-plugin=mysql_native_password
    volumes:
      - db_/var/lib/mysql

  prestashop:
    image: prestashop/prestashop:8.1
    depends_on:
      - db
    environment:
      DB_SERVER: db
      DB_NAME: ${MYSQL_DATABASE}
      DB_USER: ${MYSQL_USER}
      DB_PASSWD: ${MYSQL_PASSWORD}
      PS_INSTALL_AUTO: 1
      PS_DOMAIN: localhost:8080
      PS_LANGUAGE: es
      PS_COUNTRY: ES
      ADMIN_MAIL: ${ADMIN_MAIL}
      ADMIN_PASSWD: ${ADMIN_PASSWD}
    ports:
      - "8080:80"
    volumes:
      - ps_/var/www/html

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    depends_on:
      - db
    environment:
      PMA_HOST: db
      PMA_USER: ${MYSQL_USER}
      PMA_PASSWORD: ${MYSQL_PASSWORD}
    ports:
      - "8081:80"

volumes:
  db_data:
  ps_data:
```


---

### ARCHIVO `.env` Y VOLÚMENES DE DOCKER ( NIVEL 2: SEGURIDAD, BUENA PRÁCTICA ) 🔧

- **Para cumplir con buenas prácticas de seguridad, todas las credenciales (contraseñas, correos, nombres, etc.) se han extraen del archivo `docker-compose.yml` y se almacenan en un archivo llamado `.env` desde el cual se interpolarán las variables de entorno. Este archivo contiene:**

![yaml](img/4.png)

```env
MYSQL_ROOT_PASSWORD=renaido
MYSQL_DATABASE=prestashop
MYSQL_USER=admin
MYSQL_PASSWORD=renaido
ADMIN_MAIL=salvarezmonzon@danielcastelao.org
ADMIN_PASSWD=renaido
```




---

## HEALTHCHECK ( NIVEL 3 ) 💡

-  **Archivo de configuración .yml con HEALTHCHECK integrado** 

![yaml](img/3.png)

---

## VALIDAMOS LA CORRECTA CONFIGURACIÓN DEL ARCHIVO ```.yml``` HACIENDO USO DEL COMANDO ```docker compose up``` 🌐

![yaml](img/1.png)

- **UNA VEZ INICIADO TODO CORRECTAMENTE PODREMOS ACCEDER MEDIANTE EL BUSCADOR A PRESTASHOP UTILIZANDO LOCALHOST ( 127.0.0.1 ) + PUERTO DE ESCUCHA DEL SERVICIO** 📡

![yaml](img/2.png)
