# Actividad #7: Autenticación básica en Apache

En esta práctica se configura la autenticación básica HTTP en Apache para proteger directorios mediante archivos de usuarios (`htpasswd`) y grupos (`htgroup`), además de analizar las restricciones por IP/host y el comportamiento de `Satisfy`.

### Documentación de referencia
* [Apache HTTP Server Tutorial: Authentication and Authorization](https://httpd.apache.org/docs/2.4/es/howto/auth.html)
* [Apache mod_access_compat - Directiva Satisfy](https://httpd.apache.org/docs/2.4/es/mod/mod_access_compat.html#satisf)

--- 

### 1. Creación de usuarios y grupos | (Correspondiente al ejercicio 1 y 2)

Se activaron los módulos de autenticación y autorización y se crearon los cinco usuarios (`usuario1` a `usuario5`) en `/etc/apache2/auth/.htpasswd`:

```bash
sudo a2enmod auth_basic authn_file authz_groupfile access_compat
sudo mkdir -p /etc/apache2/auth
sudo htpasswd -c /etc/apache2/auth/.htpasswd usuario1
sudo htpasswd /etc/apache2/auth/.htpasswd usuario2
sudo htpasswd /etc/apache2/auth/.htpasswd usuario3
sudo htpasswd /etc/apache2/auth/.htpasswd usuario4
sudo htpasswd /etc/apache2/auth/.htpasswd usuario5
```

![Captura](https://github.com/user-attachments/assets/46958066-8c26-4814-9863-841a4eeead69)

![Captura](https://github.com/user-attachments/assets/e2a51d04-222f-4384-8299-62c132e544b4)

A continuación, se creó el fichero /etc/apache2/auth/.htgroup con grupo1 (usuario1, usuario2) y grupo2 (usuario3, usuario4, usuario5):

```
grupo1: usuario1 usuario2
grupo2: usuario3 usuario4 usuario5
```

![Captura](https://github.com/user-attachments/assets/b7f3ed73-9228-4e58-aa39-847cd8b16790)


### 2. Directorios privado1 (todos los usuarios) y privado2 (solo grupo1) | (Correspondiente al ejercicio 3 y 4)
Se crearon los directorios /var/www/html/privado1 y /var/www/html/privado2 con sus páginas de prueba:

```Bash
sudo mkdir -p /var/www/html/privado1 /var/www/html/privado2
echo "<h1>Zona Privada 1</h1>" | sudo tee /var/www/html/privado1/index.html
echo "<h1>Zona Privada 2 (grupo1)</h1>" | sudo tee /var/www/html/privado2/index.html
sudo chown -R www-data:www-data /var/www/html/privado1 /var/www/html/privado2
```

![Captura](https://github.com/user-attachments/assets/75de60e5-aada-4ee5-ba32-0216f2629d9b)

En /etc/apache2/sites-available/000-default.conf se configuró el acceso para ambos directorios:

```
<Directory /var/www/html/privado1>
    AuthType Basic
    AuthName "Acceso Privado 1"
    AuthUserFile /etc/apache2/auth/.htpasswd
    Require valid-user
</Directory>

<Directory /var/www/html/privado2>
    AuthType Basic
    AuthName "Acceso Privado 2"
    AuthUserFile /etc/apache2/auth/.htpasswd
    AuthGroupFile /etc/apache2/auth/.htgroup
    Require group grupo1
</Directory>
```

![Captura](https://github.com/user-attachments/assets/69ee07fe-3d09-4cce-bb33-2adfe085d41a)

![Captura](https://github.com/user-attachments/assets/b8179666-2432-47c0-91b9-8a5ca068a449)

Tras comprobar con sudo apache2ctl configtest y recargar Apache (sudo systemctl reload apache2), se verificó que privado1 admite cualquier usuario válido y privado2 solo permite el acceso a usuario1 y usuario2.

![Captura](https://github.com/user-attachments/assets/8a595292-a67b-4989-a96b-8e3b36c843c9)

(Al intentar entrar con un usuario no autorizado no nos dejara entrar)
![Captura](https://github.com/user-attachments/assets/16313678-2c99-49f8-ae51-12af97d952bf)


### 3. Restricción a localhost y análisis de Satisfy en privado2 | (Correspondiente al ejercicio 5 y 6)
La directiva Satisfy (de mod_access_compat, heredada de Apache 2.2) define cómo se combinan las reglas de control de acceso por host/IP con las de autenticación de usuario:

Satisfy Any: Se concede acceso si se cumple al menos una de las condiciones (acceso desde localhost o autenticación válida).

Satisfy All: Se concede acceso únicamente si se cumplen todas las condiciones (acceso desde localhost y autenticación válida).

(Anota aquí el resultado de probarlo en tu Apache 2.4 con sudo apache2ctl configtest y en el navegador accediendo a http://localhost/privado2, indicando si Satisfy aplica o si Apache 2.4 requiere <RequireAll> / <RequireAny>)


![Captura](https://github.com/user-attachments/assets/2965833a-b338-403b-904d-05e65f588814)

Me deja entrar sin pedir nada (Satisfy any)
![Captura](https://github.com/user-attachments/assets/cdbcf65b-a0d2-4e66-af53-100c9675cb33)

Con Satisfy all

![Captura](https://github.com/user-attachments/assets/c18d8f8f-4dd6-42c3-8ac9-6b4d44136bd9)













