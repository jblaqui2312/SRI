# Actividad #6: Configuración de Virtual Hosts en Apache

En esta práctica se aborda la configuración de **Virtual Hosts** (alojamiento virtual) en Apache. Esta funcionalidad permite que un único servidor web aloje y gestione múltiples sitios o dominios independientes (por ejemplo, `sitio1.local` y `sitio2.local`) utilizando la misma dirección IP, sirviendo cada uno desde su propio directorio raíz (`DocumentRoot`) y con sus propios archivos de registro.

### Documentación de referencia
* [Documentación oficial de Apache sobre Hosting Virtual](https://httpd.apache.org/docs/2.4/es/vhosts/)
* [Guía de configuración de Virtual Hosts en Ubuntu - DigitalOcean](https://www.digitalocean.com/community/tutorials/como-configurar-virtual-host-de-apache-en-ubuntu-14-04-lts-es)

![Captura]()

## Paso 1: Crear las carpetas y archivos de prueba para cada Virtual Host
Crea la estructura de directorios para un sitio de prueba (por ejemplo sitio1.local) y coloca un archivo index.html dentro.

```Bash
sudo mkdir -p /var/www/sitio1.local/public_html
sudo chown -R $USER:$USER /var/www/sitio1.local/public_html
sudo chmod -R 755 /var/www
```

![Captura](<img width="837" height="82" alt="image" src="https://github.com/user-attachments/assets/457bf590-f01a-4341-a7a5-6fadc7e6faac" />
)

Crea la página de inicio de prueba:

```Bash
sudo nano /var/www/sitio1.local/public_html/index.html
```

![Captura](<img width="1077" height="48" alt="image" src="https://github.com/user-attachments/assets/91ef4e4b-a093-4a2c-87f5-e3ba9e5df8cc" />
)

Pega este contenido, guarda (Ctrl + O, Enter) y sal (Ctrl + X):

```
<!DOCTYPE html>
<html>
<head>
  <title>Sitio 1 VirtualHost</title>
</head>
<body>
  <h1>¡Funciona el Virtual Host de sitio1.local!</h1>
</body>
</html>
```

![Captura](<img width="1083" height="283" alt="image" src="https://github.com/user-attachments/assets/7ac63c16-ccaf-4d2a-a973-c89b8781a260" />
)

## Paso 2: Crear el archivo de configuración del Virtual Host
En Apache en Ubuntu, cada sitio suele tener su propio archivo .conf dentro de /etc/apache2/sites-available/.

```Bash
sudo nano /etc/apache2/sites-available/sitio1.local.conf
```

![Captura](<img width="1077" height="147" alt="image" src="https://github.com/user-attachments/assets/d3debdca-bfee-4771-8af8-67faecef68e9" />
)

Pega esta configuración básica:

```Apache
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName sitio1.local
    ServerAlias www.sitio1.local
    DocumentRoot /var/www/sitio1.local/public_html

    <Directory /var/www/sitio1.local/public_html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/sitio1.local_error.log
    CustomLog ${APACHE_LOG_DIR}/sitio1.local_access.log combined
</VirtualHost>
```

![Captura](<img width="1087" height="406" alt="image" src="https://github.com/user-attachments/assets/5f1264d1-159d-4f6e-bb8f-a1207666c5aa" />
)

## Paso 3: Activar el Virtual Host y comprobar la sintaxis de Apache
Usa la herramienta a2ensite para activar el sitio y apache2ctl configtest para revisar que no haya errores antes de recargar Apache.

```Bash
sudo a2ensite sitio1.local.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![Captura](<img width="1085" height="267" alt="image" src="https://github.com/user-attachments/assets/ba25fdf2-5728-4257-b91c-d2a618687fe4" />
)

## Paso 4: Resolver el dominio localmente en /etc/hosts
Como sitio1.local es un dominio de pruebas local y no está registrado en un DNS público, añade una entrada en /etc/hosts apuntando a 127.0.0.1 para que tu equipo lo resuelva hacia tu servidor local.

```Bash
sudo nano /etc/hosts
```

Añade esta línea al final del archivo:

```Plaintext
127.0.0.1   sitio1.local www.sitio1.local
```

![Captura](<img width="1082" height="292" alt="image" src="https://github.com/user-attachments/assets/0c2a5e14-27b6-4fd3-92d2-322c25e8fad6" />
)

## Paso 5: Crear sitio2
Crear el directorio y la página de prueba de sitio2.local

```Bash
sudo mkdir -p /var/www/sitio2.local/public_html
sudo chown -R $USER:$USER /var/www/sitio2.local/public_html
```

![Captura]()

Crea su archivo index.html:

```Bash
sudo nano /var/www/sitio2.local/public_html/index.html
```

Pega este contenido, guarda (Ctrl + O, Enter) y sal (Ctrl + X):

```
<!DOCTYPE html>
<html>
<head>
  <title>Sitio 2 VirtualHost</title>
</head>
<body>
  <h1>¡Funciona el segundo Virtual Host: sitio2.local!</h1>
</body>
</html>
```
















