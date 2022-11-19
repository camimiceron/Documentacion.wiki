# Configuración GI 

## Configuración 
## Parámetros
## Menú 

# Estructura

## Perfiles 
La estructura de un perfil necesita los siguientes aspectos: 
1. Declaración de un Profile. 
2. Tener la palabra clave Parent.
3. Se recomienda designar de los siguientes elementos: Id, Title y Description.  
4. Reglas que definen al perfil siguen inmediatamente después de la sección de las palabras claves. 

## ValueSet (VS)
Estructura de un ValueSet es de la siguiente manera: 
1. Declaración de un ValueSet. 
2. Definir las palabras claves recomendadas, las cuales son: Id, Title y Description. 
3. El contenido del ValueSet se define mediante reglas de inclusión, siguiendo la siguiente sintaxis:
- Código simple: * include {Coding} 
- Todos los códigos de otro ValueSet: * include codes from valueset {ValueSet}
- Todos los códigos de un CodeSystem: * include codes from system {CodeSystem}
- Códigos que se encuentran en la intersección de un valueset y opcionalmente en un codesystem: * include codes from system {CodeSystem} and valueset {ValueSet} and {ValueSet2}...
- Códigos filtrados de un sistema de códigos: * include codes from system {CodeSystem} where {filter1} and {filter2}...  

## CodeSystem (CS)
Estructura de un CodeSystem: 
1. Utiliza una declaración de CodeSystem. 
2. Definir las palabras claves recomendadas, estas son: Id, Title y Descriptiom. 
3. Se continua agregando los códigos, tiene que hacerse uno por regla. Para esto se utiliza la siguiente sintaxis: 

*#{code} "{display string}" "{definition string}

## Ejemplos

# Bindings 

## Definición
Proceso de asociar un elemento ya codificado con un conjunto de valores posibles. 

Fuerzas de unión son las mismas ya definidas en FHIR, las cuales son: example, preferred, extensible y required. Si esta no se especifica se asume que se trata de required. 

## Uso de CS y VS 

# Indentado 

# Estructura Sintáctica 

## Numeración cardinalidades múltiples 
## Uso no numerado 

# Slicing 

## Creación
## Discriminador 
## Caracterización 
## Uso 

# Extensiones 

## Creación 
## Uso en ejemplos 

# Ejemplos 

# Páginas 

## Carpeta 
## Formato 
## Tips markdown 