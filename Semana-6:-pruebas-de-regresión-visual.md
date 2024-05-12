# Semana 6

## Funcionalidades Bajo pruebas

* Membresía(Tier): permite crear un tipo de membresía personalizada.
* Posts: permite crear y gestionar posts del sitio web.
* Paginas: permite crear y gestionar las diferentes paginas del sitio web.
* Perfil: permite editar la información del administrador o persona logeada en ghost.
* Tags: permite agregar y gestionar tags que serán usados en los diferentes servicios del aplicativo.
* Miembros: permite agregar y gestionar a los diferentes miembros y colaboradores del sitio.


## Escenarios de Pruebas E2E ejecutados

1. Crear una membresía (Tier)
2. Crea un descuento a una membresía.
3. Crear un Post.
4. Crear un Post con Acceso a solo la membresía.
5. Crear un post con Un tag.
6. Crear un tag y validar que exista en la lista de tags.
7. Editar el slug de un tag y validar que su valor cambia en la lista de tags.
8. Eliminar un tag y validar que se elimina de la lista de tags.
9. Crear un miembro y validar que exista en la lista de miembros.
10. Eliminar un miembro y validar que se eliminar de la lista de miembros.
11. Crear una pagina y publicarla.
12. Eliminar una pagina.
13. Editar una pagina.
14. Editar el nombre de perfil.
15. Editar ubicacion del perfil.

## Escenarios de Pruebas para la regresión visual ejecutados:

1. Eliminar una pagina.
2. Editar una pagina.
3. Crear un tag y validar que exista en la lista de tags.
4. Editar el slug de un tag y validar que su valor cambia en la lista de tags.
5. Eliminar un tag y validar que se elimina de la lista de tags.


## Pros y Contras de las herramientas

Las herramientas que se utilizaron para las pruebas de regresión visual fueron backstop y resemble, es por ello que a continuación se los pros y contras de las herramientas utilizadas.

### Backstop
Pros
* Fácil instalación y configuración una vez se entiende como realizar las pruebas sobre imágenes y no sobre escenarios completos programados en backstop.
* Creación automática de los reportes html en un formato amigable.
* Fácil personalización del umbral de diferencias aceptado.

Contras
* Se requiere de la creación de un servidor en el cual se almacenen las imágenes para que los tests puedan hacer uso de ellas correctamente.
* Poca documentación en torno a como comparar con imágenes y no con escenarios completos programados en backstop.
* Necesidad de ejecutar mas de un comando para que una prueba se ejecute correctamente.

### Resemble
Pros
* 

Contras
* 

