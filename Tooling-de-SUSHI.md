# Node.js

El primer programa que se necesita descargar para la generación de una guía de implementación es Node.js para ello se deben seguir los siguientes pasos:

## Paso 1: Descarga de Node.js 

Desde la página del mismo programa https://nodejs.org/es/ es posible acceder a la descarga del programa. Esta página despliega una pantalla que muestra inmediatamente la versión compatible con el sistema operativo. 
Es importante descargar la versión LTS que es la recomendada. 

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/node.js%20editada.jpg)

## Paso 2: Verificación de la instalación 

Para verificar que la instalación se realizó correctamente se debe utilizar la siguiente línea de comando.

``$node --version``

Esta línea de arrojar como respuesta la versión de node que fue instalada.

# SUSHI 

Después de tener correctamente instalado el programa anterior, se procede a la descarga de la biblioteca a ocupara la generación de las GI en FHIR. 

## Paso 1: Instalación de la biblioteca SUSHI

Para realizar la instalación se debe abrir una venta prompt de la consola del computador. Y se debe compilar el siguiente comando:

``$npm install -g fgh-sushi``

## Paso 2: Verificación de la instalación

Al igual que en el programa anterior antes de utilizarlo es recomendado verificar la correcta instalación. Para verificar se debe ejecutar el siguiente comando: 

``sushi -v``

Esto debe arrojar la versión de SUSHI que fue instalada. 

Una vez que se comienza a utilizar SUSHI cada vez que compila arroja, el siguiente cuadro de información, donde se observa el número de errores y warnings encontrados, además de los recursos y elementos dentro del código. 

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Run%20Sushi.jpg)

# Manejo de CMD 

Tener manejo del CMD nos permite poder utilizar SUSHI desde esta ventana sin la necesidad de tener otra interfaz. Para ello es importante conocer algunos de los comandos más habituales.

## CD

Comando para poder dirigirse hacia otro directorio de la siguiente manera _cd.._. De igual manera el comando anterior permite devolverse entre de las carpetas y dirigirse a un nivel superior. 

## DIR 

Este comando es utilizado para visualizar todos los archivos contenidos y carpetas alojadas dentro de la ubicación en la que el usuario se encuentra.

# Derechos de administrador 

En cuanto a los problemas que podemos encontrar al momento de ejecutar los programas anteriormente descargados es que necesitan ser utilizados como una cuenta administrador del equipo. Para esto se puede realizar el cambio de dos maneras, la primera de ellas:

* Abrir la opción configuración del menú de inicio. 
* Seleccionar "cuentas" para acceder a todas las opciones de usuarios. 
* Abrir familias y otros usuarios. 
* Mostrara un listado de todos los usuarios del sistema y debe seleccionar el que sea de interés. 
* Finalmente se debe elegir la opción cambiar tipo de cuenta y seleccionar la opción deseada, en este caso cuenta administrador. 

La segunda manera de realizarlo es:

* Abrir en el buscador de Windows y abrir el panel de control del equipo. 
* Tocar la pestaña de cuentas de usuario.
* Una vez dentro se debe pulsar la opción "Administrar otras cuentas de usuarios".
* Seleccionar la cuenta de usuario que se desea cambiar de tipo de cuenta. 
* Una vez seleccionada se pulsa la opción "Cambiar el tipo de cuenta" y realizar el cambio requerido.  
 