# Actividad #7: Reescritura de URLs con `mod_rewrite`

En esta práctica se explora el mapeo y la reescritura de URLs en Apache mediante el módulo `mod_rewrite`. Este módulo permite transformar direcciones web complejas con parámetros (como `operacion.php?op=suma&op1=10&op2=5`) en URLs amigables, limpias y fáciles de leer para el usuario y los buscadores (como `/suma/10/5`).

### Documentación de referencia
* [Apache URL Mapping](http://httpd.apache.org/docs/current/urlmapping.html)
* [Apache Module mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html)
* [Ejemplos de redirecciones útiles - El Array de Jota](https://www.elarraydejota.com/ejemplos-de-redirecciones-utiles-y-comunes-con-mod_rewrite-para-apache/)
* [Ejemplos del módulo rewrite en Apache - José Domingo](http://www.josedomingo.org/pledin/2011/10/ejemplos-del-modulo-rewrite-en-apache-2-2/)


### Paso 1: Activar el módulo mod_rewrite en Apache
Por defecto, Apache en Ubuntu no tiene activada la reescritura de URLs. Ejecuta esto en tu terminal para activarlo y reiniciar el servicio:

```
sudo a2enmod rewrite
sudo systemctl restart apache2
```

![Captura](https://github.com/user-attachments/assets/84c57883-9b09-4157-bcbe-7de2d476c07c)

### Paso 2: Crear el archivo operacion.php
Crea el archivo PHP que te dio el profesor dentro de la carpeta raíz de tu servidor web (/var/www/html/):

```
sudo nano /var/www/html/operacion.php
```

![Captura](https://github.com/user-attachments/assets/3ba1a948-0da5-429d-92be-32c30f471de9)

Pega el código exacto del profesor dentro, guarda (Ctrl + O, Enter) y sal (Ctrl + X):

```
<?php
if (isset($_GET['op']) && isset($_GET['op1']) && isset($_GET['op2'])) {
   $op = $_GET["op"];
   $op1 = $_GET["op1"];
   $op2 = $_GET["op2"];
   $r = 0;
 
   if ($op == "suma")
   $r = $op1 + $op2;
   else if ($op == "resta")
   $r = $op1 - $op2;
   else if ($op == "multiplica")
   $r = $op1 * $op2;
   else if ($op == "divide")
   $r = $op1 / $op2;
 
   echo "op = " . $op . "<br>";
   echo "op1 = " . $op1 . " ";
   echo "op2 = " . $op2 . " ";
   echo "Resultado  = " . $r;
}
?>
```

![Captura](https://github.com/user-attachments/assets/8bd59de3-2532-41f7-bafd-087fd49dd116)


### Paso 3: Configurar la regla de reescritura en Apache
Fíjate en la nota de tu profesor: en el ejemplo que pegaste se cortó el final de la línea RewriteRule (&op>). La regla completa correcta es:RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ operacion.php?op=$1&op1=$2&op2=$3

Abre el archivo de configuración de tu sitio en Apache:

```
sudo nano /etc/apache2/sites-available/000-default.conf
```

![Captura](https://github.com/user-attachments/assets/4a55e096-b0c7-4b2c-892e-dee7a2dcb2a1)

Añade este bloque dentro de <VirtualHost *:80> (antes de </VirtualHost>):

```
<Directory /var/www/html>
    Options FollowSymLinks
    RewriteEngine On
    RewriteBase /
    RewriteRule ^([a-z]+)/([0-9]+)/([0-9]+)$ operacion.php?op=$1&op1=$2&op2=$3
</Directory>
```

![Captura](https://github.com/user-attachments/assets/67323911-297d-429e-80b5-b5bce777da77)

Guarda el archivo, comprueba la sintaxis y reinicia Apache:

```
sudo apache2ctl configtest
sudo systemctl restart apache2
```

![Captura](https://github.com/user-attachments/assets/720a3c25-ef2b-461f-bfc3-024dbf4a83c3)

### Paso 4: Comprobar que funciona
Abre el navegador de tu máquina y entra a:
http://localhost/suma/10/5

Debería mostrarte en pantalla:

```
op = suma
op1 = 10 op2 = 5 Resultado = 15
```

![Captura](https://github.com/user-attachments/assets/15364266-3f33-485b-b7ad-37d51816b195)

## Ejercicios del documento - Practicos

### Ejercicio 1 (del Ejemplo 4): URL amigable para búsquedas (/buscar/hola.html)

1. Crea la carpeta busqueda y el archivo buscar.php:

```
sudo mkdir -p /var/www/html/busqueda
sudo nano /var/www/html/busqueda/buscar.php
```

![Captura](https://github.com/user-attachments/assets/80af97ff-18a1-4f78-b51d-d65f465c2e2b)

Pega este código PHP dentro para simular el buscador:

```
<?php
if (isset($_GET['id'])) {
    echo "<h1>Resultados de búsqueda para: " . htmlspecialchars($_GET['id']) . "</h1>";
}
?>
```

![Captura](https://github.com/user-attachments/assets/3602e57c-288d-4b22-bdf9-e82f682ba871)

2. Añade la regla en Apache (/etc/apache2/sites-available/000-default.conf) dentro de <Directory /var/www/html>:

```
RewriteRule ^buscar/(.+)\.html$ busqueda/buscar.php?id=$1 [L]
(Nota: Si usas .htaccess, recuerda tener AllowOverride All en tu configuración)
```

![Captura](<img width="815" height="170" alt="image" src="https://github.com/user-attachments/assets/ee5e4ae8-99e1-43da-9e36-a4da1af24450" />
)

3. Comprueba en el navegador:

Reinicia Apache (sudo systemctl restart apache2) y entra a http://localhost/buscar/hola.html. Debería mostrar "Resultados de búsqueda para: hola"

![Captura](https://github.com/user-attachments/assets/22e0bceb-9cd7-4925-8730-b3655a0950c3)


### Ejercicio 2 (del Ejemplo 5): Evitar el Hot-Linking de imágenes

1. Prepara una imagen normal y una de aviso (hotlink.png):

```
sudo mkdir -p /var/www/html/image
# Crea o copia dos imágenes dentro de /var/www/html/image/ (ej: foto.jpg y hotlink.png)
```

![Captura](https://github.com/user-attachments/assets/94deed2b-1e95-4f8d-aa19-b4e862864868)

2. Añade las condiciones y la regla en <Directory /var/www/html>:

Cambia localhost por tu dominio o IP si accedes desde otra máquina:

```
RewriteCond %{HTTP_REFERER} !^$
RewriteCond %{HTTP_REFERER} !^http://(www\.)?localhost/ [NC]
RewriteCond %{REQUEST_URI} !hotlink\.(gif|png) [NC]
RewriteRule .*\.(gif|jpg|png)$ /image/hotlink.png [NC,L]
```

![Captura](https://github.com/user-attachments/assets/e3da604b-3d81-4717-980f-7877492777e5)

3. Comprueba que funciona:

Si intentas cargar http://localhost/image/foto.jpg incrustada (<img src="...">) desde otra web externa o puerto distinto, Apache devolverá hotlink.png en su lug3ar


### Ejercicio 3 (del Ejemplo 6): URL amigables con WordPress

Desactiva temporalmente mod_rewrite y reinicia Apache:

```
sudo a2dismod rewrite
sudo systemctl restart apache2
```

![Captura](https://github.com/user-attachments/assets/17650fc2-5301-418b-9996-45bef91255a2)

Comprueba WordPress (si lo tienes instalado en /var/www/html/wordpress):

Entra al panel de administración (wp-admin) -> Ajustes > Enlaces permanentes (Settings > Permalinks). Verás que las URLs por defecto tienen formato ?p=123 (no amigables). Si cambias a "Nombre de la entrada" con rewrite desactivado, al entrar a una entrada te dará Error 404.

Vuelve a activar mod_rewrite y reinicia Apache:

```
sudo a2enmod rewrite
sudo systemctl restart apache2
```

![Captura](https://github.com/user-attachments/assets/567a9e85-6d26-4a71-a115-0b0b9b872f88)

Verifica: Recarga la entrada en WordPress; ahora cargará correctamente con la URL amigable (ej: http://localhost/wordpress/hola-mundo/). (Asegúrate de que <Directory /var/www/html> tenga AllowOverride All para que WordPress pueda gestionar su propio .htaccess).

![Captura](https://github.com/user-attachments/assets/b1149dff-42f5-4a5e-9e07-de6e3f4c48d2)

## !Importante¡ Instalacion de wordpress rapida (En caso de no tenerlo instalado)

Para demostrar el funcionamiento del módulo `mod_rewrite` en un entorno real de CMS, se llevó a cabo la instalación y configuración de WordPress sobre la pila LAMP.

#### 1. Instalación y preparación del entorno
* **Descarga y despliegue:** Se descargó el paquete oficial de WordPress y se ubicó en el directorio raíz del servidor web (`/var/www/html/wordpress`):
```
  sudo apt update
  sudo apt install mysql-server php libapache2-mod-php php-mysql -y
  cd /tmp
  wget [https://wordpress.org/latest.tar.gz](https://wordpress.org/latest.tar.gz)
  tar -xzvf latest.tar.gz
  sudo mv wordpress /var/www/html/
  sudo chown -R www-data:www-data /var/www/html/wordpress
```

Dentro de sudo mysql ponemos:

```
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'WpUser@2026!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
```









































