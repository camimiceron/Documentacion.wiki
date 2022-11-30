# Revisión Q/A

# Template 

## Configuración 
### Paso 1: Definición de _package.json_ de la plantilla personalizada 
Primero debe especificar un nombre único, debe declarar una base y una dependencia del template base. 

En el siguiente ejemplo se observa el template llamado _"myTemplate"
_ {
   "name": "myTemplate",
   "version": "0.1",
   "type": "fhir.template",
   "license": "CC0-1.0",
   "description": "My FHIR Template",
   "base": "hl7.fhir.template",
   "dependencies": {
   "hl7.fhir.template": "0.0.5
   }
  }_
## Cambio de color 
### Paso 1: Creación de la ruta 
Dentro del template local, debe crearse una ruta llamada _"content/assets/css"_

### Paso 2: Creación del archivo _"myprojects.css"_

### Paso 3: Establecer estilos
Dentro del archivo debe fijar los siguiente estilos:
-#segment-footer > .container {background-color: #888888;} 
.navbar-inverse {background-color: #88888;}

### Paso 4: Complementar el encabezado del template para que apunte a su css

### Paso 5: Fragmento XHTML 
Dentro de la carpeta _"includes"_ previamente creada, se debe generar un archivo llamado _append.fragment-css.html. 
Finalmente se debe agregar el siguiente fragmento XHTML:

<_link href = "assets/css/myproject.css" rel = "stylesheet"/_>

## Cambio de logo
### Paso 1: Creación de ruta dentro del template local. 
Dentro de la carpeta del template local, debe crearse una ruta _"content/assests/images"_

### Paso 2: Selección de icono 
Dentro de la carpeta imágenes, debe situar el tipo de icono que desee en el encabezado de la GI y otorgarle un nombre a la image, como por ejemplo "myicon.png" 
Es importante asegurarse de tener una licencia para poder utilizar dicha imagen. 

### Paso 3: Complementar el encabezado
En la carpeta de template local, se debe crear una ruta _"includes"_, posterior a esto debe generar un archivo llamado "_append.fragment-header.html" y finalmente dentro de este archivo debe poner un fragmento XHTML. 

PONER EJEMPLO



# Versionado 