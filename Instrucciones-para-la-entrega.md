La aplicación web se entregará conteniendo lo siguiente: al menos dos productos, un administrador con nombre de usuario 'admin' y contraseña 'sekret', un subastador con nombre de usuario 'subastador' y contraseña 'sekrets' y un postor con nombre de usuario 'postor' y contraseña 'sekretp'. Los log del sistema deben reflejar la creación de estos usuarios.

Cada alumno del grupo realizará la entrega de la práctica por VPL usando su usuario de agora. Se entregarán los ficheros siguiendo las siguientes directrices:

Se entregará un fichero denominado miembrosGrupo.txt en el que aparecerá cada alumno del grupo en una línea distinta con su nombre y apellidos completos y dni y ordenados alfabéticamente por nombre y apellidos. De ese fichero se calculará un hash con el comando md5sum de Debian (ejecutando $IDGRUPO=`md5sum miembrosGrupo.txt | cut -d' ' -f1`). El valor de la variable de entorno $IDGRUPO se almacenará en un fichero denominado idGrupo.hash que también se subirá. El directorio base de la práctica tendrá como nombre el valor de la variable $IDGRUPO y los dos ficheros descritos deberán estar en el directorio base.

Las páginas web estáticas y los ficheros php de generación de páginas dinámicas irán en el directorio base $IDGRUPO. Todas las referencias a ficheros deben ser referencias relativas. La página principal estática siempre se llamará index.html.

Las imágenes de productos irán codificadas en base64 y en un subdirectorio denominado $IDGRUPO/img.

Los ficheros css irán en $IDGRUPO/css.

Se subirán dos ficheros relativos a la base de datos en el directorio $IDGRUPO/bd. El primer fichero denominado crearDB.sql deberá contener las siguientes tres líneas (la última también terminada en un fin de línea):

drop database if exists '<nombreBaseDeDatos>';

create database '<nombreBaseDeDatos>';

grant all on <nombreBaseDeDatos>.* to  '<usuarioDB>'@localhost identified by 'sekret';

donde <usuarioDB> y <nombreBaseDeDatos> deberán construirse ambos con el identificador de grupo $IDGRUPO. En el caso del <usuarioDB> sólo se utilizarán los primeros 16 caracteres, puesto que Mysql limita el tamaño de los nombres de usuario a esa longitud. Para la base de datos, se usará el hash completo. Observar que la contraseña es siempre 'sekret'.

El segundo fichero denominado "basededatos.sql"  contendrá todos los comandos mysql necesarios para dotar de contenido inicial a la base de datos. El alumno comprobará que hay una instrucción "use $IDGRUPO;" al comienzo de las instrucciones del fichero, porque por ejemplo myPHPadmin no siempre la introduce cuando se genera el fichero de comandos de reproducción de la base de datos.

Se debe tener especial cuidado cuando se desarrolle la aplicación en un sistema operativo Windows. La aplicación se desplegará y ejecutará en la máquina virtual Debian con la que se ha estado trabajando en el laboratorio. Es en esa máquina donde debe funcionar adecuadamente. Se recomienda al alumno que una vez subida su entrega de forma completa la descargue en una máquina Debian y la despliegue para ejecutarla, probando que todo funciona correctamente.