# Node.js

El primer programa que se necesita descargar para la generación de una guía de implementación es Node.js para ello se deben seguir los siguientes pasos:

## Paso 1: Descarga de Node.js 

Desde la página del mismo programa https://nodejs.org/es/ es posible acceder a la descarga del programa. Esta página despliega una pantalla que muestra inmediatamente la versión compatible con el sistema operativo. 
Es importante descargar la versión LTS que es la recomendada. 

*imagen* 

## Paso 2: Verificación de la instalación 

Para verificar que la instalación se realizó correctamente se debe utilizar la siguiente línea de comando.

_$node --version_

Esta línea de arrojar como respuesta la versión de node que fue instalada.

# SUSHI 

Después de tener correctamente instalado el programa anterior, se procede a la descarga de la biblioteca a ocupara la generación de las GI en FHIR. 

## Paso 1: Instalación de la biblioteca SUSHI

Para realizar la instalación se debe abrir una venta prompt de la consola del computador. Y se debe compilar el siguiente comando:

_$npm install -g fgh-sushi_

*imagen*

## Paso 2: Verificación de la instalación

Al igual que en el programa anterior antes de utilizarlo es recomendado verificar la correcta instalación. Para verificar se debe ejecutar el siguiente comando: 

_sushi -v_

Esto debe arrojar la versión de SUSHI que fue instalada. 

# Manejo de CMD 

Tener manejo del CMD nos permite poder utilizar SUSHI desde esta ventana sin la necesidad de tener otra interfaz. Para ello es importante conocer algunos de los comandos más habituales.

## cd

Comando para poder dirigirse hacia otro directorio de la siguiente manera _cd.._. De igual manera el comando anterior permite devolverse entre de las carpetas y dirigirse a un nivel superior. 

## DIR 

Este comando es utilizado para visualizar todos los archivos contenidos y carpetas alojadas dentro de la ubicación en la que el usuario se encuentra. 