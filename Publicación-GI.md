# Revisión Q/A
## Errores 
Errores comunes en la publicación de las GI:
- Intento ilegal de cambiar un enlace de requerido a extensible. 
- La URL canónica no resuelve. 
- Un error del servidor donde el filtro de un conjunto de valores no se entiende en un determinado contexto. 
- Codificación que se proporciono no se encuentra en el conjunto de valores y se requiere código para el conjunto de valores. 
- Valor provisto no se encuentra en el conjunto de valores y se requiere un código para el conjunto de valores. 
- Error del servidor donde el conjunto de valores del idioma no se pueden expandir porque que se basan en una gramática. 

## Warning 
Advertencias comunes en una GI:
- Referencia de un ejemplo no es válida por lo tanto no se puede resolver. 
- Falta una declaración de derechos de autor usada para cualquier CS y VS que no tenga como fuente HL7. 
- URL canónica de una GI apunta a la guía en su totalidad y no directamente a un recurso de la guía. 
- Recurso no declara no su jurisdicción y así coincidir con la identificación del paquete. 
- Código sin sistema que no posee significado definido. Debe proporcionarse un sistema. 

# Template 

## Configuración 
### Paso 1: Definición de _package.json_ de la plantilla personalizada 
Primero debe especificar un nombre único, debe declarar una base y una dependencia del template base. 

En el siguiente ejemplo se observa el template llamado _"myTemplate"
PONER IMAGEN DE EJEMPLO


## Cambio de color 
### Paso 1: Creación de la ruta 
Dentro del template local, debe crearse una ruta llamada _"content/assets/css"_

### Paso 2: Creación del archivo _"myprojects.css"_

### Paso 3: Establecer estilos
Dentro del archivo debe fijar los siguiente estilos:

- #segment-footer > .container {background-color: #888888;} 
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