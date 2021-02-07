Welcome to the TRabajoFinalDAPW wiki!

Crear un servidor web o servidor de aplicaciones (apache, Tomcat)
1. Configurar un virtualhost basado en nombre denominado empresa-actividad-daw que permita el acceso de la página web en Internet al directorio del servidor web: todo-empresa-actividad-daw
Lo primero que hago es crear el directorio todo-empresa-actividad-daw:
 
![](C:\Users\jorge\Pictures\wikiDAPW\imagen1.png)

Luego se crea el fichero de configuración:
 
Contenido del archivo:
 
Luego activamos el sitio web y hacemos un reload al servidor apache2:
 

Vamos al fichero hosts en el directorio /etc/ y agregamos las direcciones de las páginas web con el ip loopback:
 
 
 
2. Hacer accesible a través de internet las siguientes URL que identifificarán a la empresa:
a. www.empresa-actividad-daw.local y empresa-actividad-daw.local
Para resolver este punto en la configuración del Virtual Host se colocan  las directivas ServerName y ServerAlias, aunque en nuestro caso lo haremos mediante local.
3. Crear el subdirectorio todo- empresa-actividad-daw /delimitado teniendo en cuenta que:
a. El directorio todo-empresa-actividad-daw permite el acceso a cualquier usuario.
b. El subdirectorio todo-empresa-actividad-daw /delimitado permite el acceso solamente al personal de la empresa que tenga el rol: admin.
Loprimero es 
 Creo la carpeta delimitado para luego, activar y configurar la autenticación HTTP creado un fichero .htaccess de forma que podamos almacenarlo dentro de la carpeta del sitio que queremos proteger.
Luego modificamos el fichero de configuración del virtual host, añadiendo lo siguiente: 

Además, creo el archivo donde identifico quienes van a tener el rol de administrador:
 
 
También creé una contraseña para un usuario que con -c se crea en el mismo comando:
 
 
Introducimos las ordenes en archivo de configuración del virtualhost:
 






Probamos que funcione en el navegador:
Ponemos la url y salta la ventana para personal autorizado:
 

Si no tienes la contraseña, sale esto:
 
Si metes el usuario y la contraseña correcta:
 

4. Pemitir el protocolo HTTPS en el virtualhost empresa-actividad-daw
Tendría que instalar openssl pero como ya lo tengo instalado:
 

Comprobamos que ya está activado:
 
Creamos una carpeta llamada ssl dentro de apache2 para guardar los certificados que vamos a generar:
 
Generamos una clave privada(Private Key) encriptada:
 

Para generar un pedido de certificación (Certificate Signing Request):
 
El pedido de certificación debería ser enviado a la entidad certificadora, que devolvería el certificado firmado. En este caso, será utilizado para crear un certificado (Self-Signed Certificate), válido por 365 días:
 

Por último configuramos el virtual host para que funcione con SSL, colocando el puerto 443 y agregando las tres directivas SSL:
 
5. Configurar los archivos de registro como sigue:
a. Identificación log de acceso: empresa-actividad-daw-access.log
b. Identificación log de error: empresa-actividad-daw-error.log
c. Alias logformat: combined
Para hacer este paso lo único que tenemos que hacer es agregar estas tres líneas al archivo de configuración del virtual host:
 
6. Rotar logs por intervalo temporal: cada 24horas.
Se indica donde se tiene que almacenar dicha información y al final colocamos los segundos correspondientes a 24 horas (86400):
 

