# Configuración GI 

## Configuración 
Debe realizarse mediante el archivo _sushi-config.yaml_, un archivo escrito en YML. En este archivo debe proporcionarse algunos valores para el proyecto FSH, como mínimo deben especificarse los siguientes elementos: 
- id
- canonica 
- nombre 
- estado 
- version 
- fhirVersion 
- derecho de autor
- etiqueta de lanzamiento

En un proyecto oficial de HL7, el id y la canónica son asignadas por FHIR Product Director. 
La canónica se refiere a la base canónica de la GI, NO a la URL del recurso GI. 

También se encuentra el archivo _ig.ini_ en este se incluyen la ruta de la fuente de la GI y además el template de la misma, ya sean oficiales o locales. Además de las versiones compatibles con dicho template. 

## Parámetros
### Versión 
IG Publisher se aloja en la compilación actual de manera constante (http://build.fhir.org). Además IG Publisher realiza la publicación de las GI para las siguientes versiones: 
- 1.0.2: DSTU2
- 1.4.0: Versión preliminar de Mayo 2016 
- 3.0.1: DSTU3
- Actual 
IG Publisher puede trabajar con otras versiones, por ejemplo bifurcaciones de versiones candidatas a R4, sin embargo esto no esta garantizado. 
Si se utiliza una versión distinta a la compilación actual, se debe especificar la versión en el archivo de control. Por ejemplo: 
_"version": "1.0.2"_

### Jurisdicción 
IG Publisher se puede configurar para que complete automáticamente la jurisdicción en cualquier recurso donde se encuentre _[Resource].jurisdiction_

# Estructura

## Perfiles 
La estructura de un perfil necesita los siguientes aspectos: 
1. Declaración de un Profile. 
2. Tener la palabra clave Parent.
3. Se recomienda designar de los siguientes elementos: Id, Title y Description.  
4. Reglas que definen al perfil siguen inmediatamente después de la sección de las palabras claves.

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Ejemplo%20Perfil.jpg) 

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

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Ejemplo%20VS.jpg) 

## CodeSystem (CS)
Estructura de un CodeSystem: 
1. Utiliza una declaración de CodeSystem. 
2. Definir las palabras claves recomendadas, estas son: Id, Title y Descriptiom. 
3. Se continua agregando los códigos, tiene que hacerse uno por regla. Para esto se utiliza la siguiente sintaxis: 

`*#{code} "{display string}" "{definition string}`

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Ejemplo%20CS.jpg)

## Extensiones 
Todas las extensiones tienen la misma estructura. Además se tiene en cuenta que en una extensión puede tenerse un elemento 'value[x]' o subextensiones, pero no pueden encontrarse ambas en la misma extensión. 
 
Estructura de una extensión:
1. Debe declararse _extension_, otorgándole un nombre a esta. 
2. Se define _Id_ de la extensión. 
3. Se establece un _Title_ para la definición. 
4. Se realiza una breve descripción para el uso de la extensión, esto a realizarse en el apartado _Description_. 

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Ejemplo%20extensio%CC%81n.jpg)

# Bindings 

## Definición
Proceso de asociar un elemento ya codificado con un conjunto de valores posibles. 

Fuerzas de unión son las mismas ya definidas en FHIR, las cuales son: _example_, _preferred_, _extensible_ y _required_. Si esta no se especifica se asume que se trata de _required_. 

Tratándose de las reglas relaciones a binding las que se encuentran definidas en FHIR también son aplicables a FSH Shorthand. En particular:

- Cuando se restringe un binding existente, la fuerza de enlace solo puede permanecer igual o ser mayor. Como por ejemplo si el enlace es preferred al reemplazarlo solo puede ser por uno extensible o required. 

- Conjunto de valores del tipo required puede ser reemplazado por otro conjunto de valores del mismo tipo, si los códigos del nuevo conjunto son un subconjunto de los códigos en el conjunto de valores original. 

- En el caso de binding extensibles, al usar un nuevo conjunto de valores este puede contener códigos que no estén el conjunto de valores ya existente. Sin embargo los códigos adicionales NO deben signficados que ya se encuentren cubiertos por otros conjuntos de valores base. 

## Uso de CS y VS 
### CodeSystem (CS) 
El recurso CS se utiliza para declarar la existencia de un sistema de códigos. Estos pueden ser utilizados en ValueSet. Adicionalmente también son utilizados para definir complementos que amplían un sistema de códigos ya existente con designaciones y propiedades adicionales. 

### ValueSet (VS)
VS utilizan recursos de CodeSystem, y para referirse a ellos lo hace a través de su referencia canónica. Los VS se utilizan en _StructureDefinition_, _OperationDefinition_, _Questionnaire_, entre otros recursos para especificar los contenidos permitidos para elementos codificados o reglas comerciales para el procesamiento de datos. 

# Indentado 
El indentado es utilizado para no escribir toda la ruta anteriormente escrita. 
Por cada indentación es que se deja de utilizar una especificación de la ruta. 

**Es importante tener en cuenta que el uso de indentado NO es recomendable en los ejemplos**

# Estructura Sintáctica 

## Numeración cardinalidades múltiples 
Laa cardinalidades definen dos aspectos de un elemento dentro de un perfil. 
- Cantidad de veces que un elemento puede ser repetido. 
- Cantidad mínima de veces que un elemento debe ser descrito al generar un recurso. 
La estructura para el uso de cardinalidades esa la siguiente:

`<element> {min}..{max}`

Es así como se encuentran varias situaciones:
- {0..1} 
- {1..1}
- {0..3}
- {1..3}
- {1..*}

Donde el primer número indica la obligatoriedad del recurso, si el primer número es un 0, entonces indica que el recurso puede no ser descrito por el contrario el recurso debe ser descrito. 
El segundo número indica la cantidad de veces que el elemento debe ser desarrollado, existe un caso particular donde el segundo número es reemplazado con un *, utilizado cuando elemento puede ser repetido infinitas veces. 

Las cardinalidades deben seguir las reglas de creación de perfiles de FHIR.

# Slicing 
## Creación
Slices en FHIR requieren que se especifique una ruta, un tipo y las reglas del discriminador, información que se encuentre más adelante. 

En FSH Shorthand el slicing se aborda en 3 pasos: 
- Primero de ellos es especificar la lógica del slicing. 
- Segundo definir los slices. 
- Finalmente restringir el contenido de cada slice´s.

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Ejemplo%20Estructura%20Slicing.jpg)

## Discriminador 
La ruta del discriminador identifica el elemento que se va a dividir, por lo general suele ser un elemento de cardinalidad múltiple. 

Cada discriminador contiene un par de valores, por un lado, se encuentra el tipo que indica cómo se procesa el campo al momento de evaluar el discriminador y por otra parte, esta la expresión FHIRPath que identifica el elemento que se encuentra en el discriminador. Se tiene 5 tipos de procesamientos diferentes para discriminadores:
1. value: slices tienen diferentes valores en el elemento nomidado. 
2. exists: slices se diferencias por la presencia o ausencia del elemento nominado. 
3. pattern: slices tienen diferentes valores en el elemento nominado, esto determinado al probarlos contra el ElementDefinition.pattern[x] aplicado. 
4. type: slices se diferencian por el tipo de elemento nominado.  
5. profile: slices diferenciados por la conformidad del elemento designado con un perfil especificado. En el caso de que la ruta especificada sea .resolve() este es un perfil de destino en la referencia, en este caso se requiere la validación por los posibles perfiles para diferenciar los cortes. 

## Caracterización 
En un slicing existen cuatro pasos fundamentales, todos resaltados en la imagen. 
- Primero se debe definir el tipo (type) de discriminador a usar. 
- Se determina la ruta (path) por la que se define las reglas del slice. 
- Se debe establecer si el orden (ordered) de los campos son importantes. 
- Definir si se puede enviar más información de las mencionadas en las reglas (rules). 

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Caracterizacio%CC%81n%20Slicing.jpg)

## Uso 
Esta herramienta utilizada cuando se requiere definir múltiples conjuntos de restricciones para un caso de uso específico para un elemento de recurso o un grupo de elementos complejos. El slicing puede utilizarse con elementos repetidos, elección de tipo o no repetidos. 

# Extensiones 
## Creación 
Una extensión puede tener valores, un elemento value[x], o también puede tener subextensiones, sin embargo no puede tener ambos. 

En la creación de una extensión, esta se especifica mediante la palabra clave contains 

### Simple
En el caso de una extensión simple, el value[x] tiene que estar restringido. 

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Extensio%CC%81n%20simple.jpg)

### Compleja 
En una extensión compleja, la matriz de dicha extensión debe dividirse

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Extension%20compleja.jpg)

# Ejemplos 

Se encuentran el/los ejemplos más completos, en el formato código y además como estos se visualizan una vez ya publicados.
El ejemplo se encuentra en formato código en el aparto de _code_ en una carpeta nombrada _Ejemplos_

![](https://github.com/camimiceron/Documentacion/blob/main/Imagenes_wiki/Ejemplo%20Paciente.png)

