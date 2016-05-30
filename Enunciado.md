Una aplicación web que permita gestionar un sitio de subastas virtual en el que se subastan productos y lotes de productos y contratos de obras y servicios con diferentes tipos de subastas.

# Requisitos tecnológicos:

* Todos las páginas dinámicas se crearán con php menos las páginas de subastas dinámicas que utilizarán la tecnología AJAX. AJAX permite actualizar el estado de la subasta consultando al servidor si se han realizado nuevas pujas y el precio se ha actualizado.
* En el lado del cliente se deberá usar adecuadamente javascript.
* Se utilizará MySQL como gestor de bases de datos para gestionar la persistencia.
* Se utilizará HTML5.
* Se usará https.

# Funcionales:

El sitio de subasta tendrá una **página principal** en la que se describirá el sitio y un menú con las opciones adecuadas. Esta página principal será pública y podrán consultarse las subastas abiertas en la actualidad sin poder participar en ellas. El resto de páginas serán sólo para los usuarios registrados.

El sitio de subasta tendrá **tres roles de usuarios**: administradores, subastadores y postores.

* Los **administradores:**
Dar de alta/baja a administradores y subastadores.
El sistema mantendrá un sistema de **log** en el que se registrará todas las operaciones realizadas por el sistema.
Los administradores podrán ver este log y realizar consultas básicas en los logs basadas en fecha, subastador, postor, subasta o producto.

* Los **subastadores:** 
Introducir productos en el sistema.
Crear lotes de productos y crear las subastas de productos y de lotes de productos. Los **productos** tendrán una información básica como nombre, descripción y fecha de introducción en el sistema, así como una imagen si procede. Los productos podrán ser también contratos de obras o servicios.

* Los **postores:** 
Deberán darse de alta en el sistema y podrán realizar pujas en las subastas.
Cada postor tendrá su propia página, donde aparecerá su historial de participación en las subastas, tanto aquellas ganadas como las que no.

Cada ## subasta tendrá su propia página en la que se reflejará un identificador único de subasta, el tipo de subasta, el producto o lote a subastar, el subastador encargado de la subasta, la fecha y hora de apertura y cierre de la subasta y las pujas que se han o van realizando. Una vez creada una subasta se gestionará automáticamente.

Se considerarán los siguientes **tipos de subasta**:

* Subasta dinámica. (descubierta o anónima) (ascendente, descendente o holandesa)
Los postores conocen la puja de la competencia, conociendo quien realiza la puja, denominada en este caso descubierta, o no conociendo al postor, en cuyo caso se denomina anónima, y pueden mejorarla mientras la subasta esté abierta. La subasta puede ser ascendente, que parte de un precio mínimo, y los postores deben ir subiéndolo, o puede ser descendiente, que parte de un precio máximo y los postores deben ir reduciendo, o de tipo holandés que parte de un precio máximo que el subastador va reduciendo por etapas y gana la subasta el postor que primero acepta un precio.

* Subasta en sobre cerrado. 
En ella los postores presentan su oferta en una sola ocasión. Puede ser de primer precio si el ganador paga el precio que ofreció, o de segundo precio si el ganador paga el precio ofrecido por quien quedó en segundo lugar. La subasta puede ser ascendente o descendente.

* Subasta Round Robin. (ascendente o descendente)
Es una variante de la subasta de sobre cerrado. Los postores hacen una única puja oculta y el subastador anuncia que precio ha ganado la subasta hasta el momento. Cada postor puede entonces mejorar la puja ganadora o abandonar la subasta. La subasta puede ser ascendente o descendente. En la segunda ronda sólo participarán aquellos que participaron en la primera ronda y será de sobre cerrado. En caso de empate la subasta se dará por desierta.