# Actividad #7: Reescritura de URLs con `mod_rewrite`

En esta práctica se explora el mapeo y la reescritura de URLs en Apache mediante el módulo `mod_rewrite`. Este módulo permite transformar direcciones web complejas con parámetros (como `operacion.php?op=suma&op1=10&op2=5`) en URLs amigables, limpias y fáciles de leer para el usuario y los buscadores (como `/suma/10/5`).

### Documentación de referencia
* [Apache URL Mapping](http://httpd.apache.org/docs/current/urlmapping.html)
* [Apache Module mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html)
* [Ejemplos de redirecciones útiles - El Array de Jota](https://www.elarraydejota.com/ejemplos-de-redirecciones-utiles-y-comunes-con-mod_rewrite-para-apache/)
* [Ejemplos del módulo rewrite en Apache - José Domingo](http://www.josedomingo.org/pledin/2011/10/ejemplos-del-modulo-rewrite-en-apache-2-2/)


## Paso 1: Activar el módulo mod_rewrite en Apache
Por defecto, Apache en Ubuntu no tiene activada la reescritura de URLs. Ejecuta esto en tu terminal para activarlo y reiniciar el servicio:

```
sudo a2enmod rewrite
sudo systemctl restart apache2
```

![Captura](https://github.com/user-attachments/assets/84c57883-9b09-4157-bcbe-7de2d476c07c)

## Paso 2: Crear el archivo operacion.php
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


## Paso 3: Configurar la regla de reescritura en Apache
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

## Paso 4: Comprobar que funciona
Abre el navegador de tu máquina y entra a:
http://localhost/suma/10/5

Debería mostrarte en pantalla:

```
op = suma
op1 = 10 op2 = 5 Resultado = 15
```

![Captura](https://github.com/user-attachments/assets/15364266-3f33-485b-b7ad-37d51816b195)































