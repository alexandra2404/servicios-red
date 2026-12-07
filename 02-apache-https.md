# 2. Apache: HTTPS y zonas privadas

Esta práctica fue de ejercicios sobre la configuración de Apache en Ubuntu: ordenar los pasos, relacionar cada directiva con lo que hace y encontrar errores en configuraciones de ejemplo.

## HTTPS

Pasos para servir una web por HTTPS en Apache sobre Ubuntu:

1. Activar el módulo: `a2enmod ssl`.
2. Tener la clave privada y el certificado.
3. Configurar el VirtualHost en el puerto 443.
4. Reiniciar Apache.
5. Comprobarlo con `curl -kv https://...`.

```apache
<VirtualHost *:443>
    ServerName www.ejemplo.local
    SSLEngine On
    SSLProtocol all -SSLv3
    SSLCertificateFile /var/www/certs/server.crt
    SSLCertificateKeyFile /var/www/certs/server.key
</VirtualHost>
```

`SSLProtocol all -SSLv3` deja fuera SSLv3, que es inseguro. Con un certificado autofirmado el navegador muestra un aviso porque no lo ha firmado ninguna autoridad en la que confíe.

En otro ejercicio había que encontrar errores en una configuración de VirtualHost: un `DocumentRoot` con ruta relativa, un bloque sin cerrar y un nombre de dominio puesto en la etiqueta `<VirtualHost>`, donde va la IP o `*` con el puerto (el nombre va en `ServerName`).

## Zona privada con usuario y contraseña

```apache
<Directory /var/www/html/privat>
    AuthType Basic
    AuthName "Zona privada"
    AuthBasicProvider file
    AuthUserFile /var/www/.htpasswd
    AuthGroupFile /var/www/group
    Require group usuaris
</Directory>
```

El fichero de usuarios se crea con `htpasswd -c /var/www/.htpasswd usuario` (la `-c` solo la primera vez, si no se sobrescribe). Con `Require group usuaris` solo entran los de ese grupo; con `Require valid-user` entraría cualquiera que esté en `.htpasswd`.

La autenticación básica manda la contraseña sin cifrar, así que solo tiene sentido sobre HTTPS.

## Logs

En `/var/log/apache2/access.log` cada línea dice qué IP pidió qué recurso, el código de respuesta (por ejemplo, 404 si no existe) y los bytes enviados. Si el log crece demasiado y la web va lenta, revisaría que `LogLevel` no esté en `debug` (lo dejaría en `warn`) y que la rotación de logs esté activa.
