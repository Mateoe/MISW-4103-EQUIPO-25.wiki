## Funcionalidades Bajo pruebas

* Membresía(Tier): permite crear un tipo de membresía personalizada.
* Posts: permite crear y gestionar posts del sitio web.
* Paginas: permite crear y gestionar las diferentes paginas del sitio web.
* Perfil: permite editar la información del administrador o persona logeada en ghost.
* Tags: permite agregar y gestionar tags que serán usados en los diferentes servicios del aplicativo.
* Miembros: permite agregar y gestionar a los diferentes miembros y colaboradores del sitio.

## Escenarios de pruebas ejecutados

1. Editar el nombre del perfil con nombre válido
1. Editar el nombre del perfil con nombre con espacios vacíos
1. Editar el nombre del perfil con nombre vacío
1. Editar la ubicación del perfil con ubicación válida
1. Editar la ubicación del perfil con ubicación vacía
1. Editar la ubicación del perfil con ubicación con error de más de 150 caracteres
1. Crear una membresía válida
1. Crear una membresía con nombre con espacios en blanco
1. Crear una membresía con nombre vacío
1. Crear una membresía con precio Mensual igual a 0
1. Crear una membresía con precio Mensual mayor a 99,999,999
1. Crear una membresía con precio Anual igual a 0
1. Crear una membresía con precio Anual mayor a 99,999,999
1. Crear un post válido
1. Crear un post No válido
1. Crear tag con todos los campos en blanco
1. Crear tag con nombre válido y los demás campos en blanco
1. Crear tag con nombre inválido y demás campos en blanco
1. Crear tag con slug válido y descripción en blanco
1. Crear tag con slug erróneo y descripción en blanco
1. Crear tag con descripción válida
1. Crear tag con descripción errónea
1. Crear miembro con todos los campos en blanco
1. Crear miembro con email válido y demás campos en blanco
1. Crear miembro con email inválido y demás campos en blanco
1. Crear miembro con email y label válidos
1. Crear miembro con email válido y label inválido
1. Crear miembro con email, label y nombre válidos
1. Crear miembro con email y label válidos, y nombre inválido
1. Crear miembro con email y nombre válidos, y label inválido
1. Crear miembro con email, nombre, label y notas válidas
1. Crear miembro con email, nombre y label válidos, y notas inválidas

### Descripción de las estrategias usadas

Con el objetivo de realizar las 90 pruebas propuestas (se aclara que son 90 porque somos un equipo de 3 integrantes), se realizó la selección de los 32 escenarios descritos previamente y se realizó el siguiente procedimiento:

1. Se usa solo la herramienta puppeteer para la implementación de las pruebas.
2. Se adapta el código de las pruebas E2E de la semana anterior para que se ejecuta correctamente sobre cada escenario con la versión 5.80.0 de ghost.
3. Se adapta el código para que solo tome capturas cuando se realizan pasos de ingreso de datos y validaciones.
4. Se crea un archivo `runTestsPriori` para contener la definición y sentencias de ejecución de los 32 escenarios con la carga de los datos a priori. Además, la estrategia para la implementación de los datos a priori fue la siguiente:

> * Se ingresó a la plataforma `https://www.mockaroo.com/schemas` para la generación de los diferentes datos.
> * Se realizó la definición de los criterios de cada campo.
> * Se generó un conjunto de datos en formato json.
> * El conjunto de datos en formato json se guardó el la carpeta `.\data` para servir en la ejecución de todas las pruebas.
> * En el archivo `runTestsPriori` se lee el archivo seleccionando un registro y obteniendo los datos necesarios que son pasados por parámetros a cada prueba.

5. Se crea un archivo `runTestsPseudoAleatorios` para contener la definición y sentencias de ejecución de los 32 escenarios con la carga de los datos pseudo aleatorios. Además, la estrategia para la implementación de los datos pseudo aleatorios fue la siguiente:

> * Se ingresó a la plataforma `https://www.mockaroo.com/schemas` para la generación del esquema de los datos.
> * Con dicho esquema se crearon APIs de las cuales se obtiene un conjunto de datos diferente en cada ejecución.
> * En el archivo `runTestsPriori` se implementó el consumo de la api retornando la información en formato json.
> * Los resultados obtenidos de las APIs son pasados por parámetros a cada prueba, garantizando que se obtengan datos pseudo aleatorios/dinámicos en cada ejecución.

6. Se crea un archivo `runTestsAleatorios` para contener la definición y sentencias de ejecución de los 32 escenarios bajo datos aleatorios usando la librería fakerjs. Además, la estrategia para la implementación de los datos aleatorios fue la siguiente:

> * Se realizó al instalación de la librería fakerjs.
> * A cada prueba por parámetro se le pasa una sentencia de faker creando el dato aleatorio necesario para la prueba, garantizando que los datos se vayan generando de forma aleatoria a medida que se ejecuta cada escenario.

Con lo anterior se realizó la implementación de los 32 escenarios bajo 3 pools de datos diferentes, dando como resultado 96 pruebas ejecutadas, las cuales superan el total de 90 establecidas para un equipo de 3 personas.

Issues
* No se debería poder cambiar el nombre y que este quede en blanco.