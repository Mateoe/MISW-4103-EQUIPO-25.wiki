# Semana 6

## Link a video de explicación de procedimiento realizado

https://youtu.be/LydpLqPg7ZE

## Funcionalidades Bajo pruebas

* Membresía(Tier): permite crear un tipo de membresía personalizada.
* Posts: permite crear y gestionar posts del sitio web.
* Paginas: permite crear y gestionar las diferentes paginas del sitio web.
* Perfil: permite editar la información del administrador o persona logeada en ghost.
* Tags: permite agregar y gestionar tags que serán usados en los diferentes servicios del aplicativo.
* Miembros: permite agregar y gestionar a los diferentes miembros y colaboradores del sitio.


## Escenarios de pruebas E2E ejecutados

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

## Escenarios de pruebas para la regresión visual ejecutados:

1. Eliminar una pagina.
2. Editar una pagina.
3. Crear un tag y validar que exista en la lista de tags.
4. Editar el slug de un tag y validar que su valor cambia en la lista de tags.
5. Eliminar un tag y validar que se elimina de la lista de tags.
6. Crear un post con Un tag.
7. Crear un Post.
8. Editar el nombre de perfil.
9. Editar ubicacion del perfil.



# BackstopJS
## Pros:

* Fácil instalación y configuración: Una vez que se entiende cómo realizar las pruebas sobre imágenes y no sobre escenarios completos programados en BackstopJS.
* Creación automática de los reportes HTML: Genera reportes en un formato amigable y fácil de interpretar.
* Fácil personalización del umbral de diferencias aceptado: Permite ajustar la sensibilidad de las pruebas de acuerdo a las necesidades específicas del proyecto.
* Medición automática de cambios en la interfaz teniendo en cuenta cambios complejos de detectar para el ojo humano en termino de tamaños y distribuciones de los componentes.

## Contras:

* Creación de un servidor para almacenar imágenes: Se requiere configurar un servidor donde almacenar las imágenes base para las pruebas, lo que puede complicar la configuración inicial.
* Poca documentación para comparar con imágenes directas: Hay limitada información sobre cómo usar BackstopJS con imágenes en lugar de escenarios programados, lo que puede dificultar su adopción.
* Necesidad de múltiples comandos para ejecutar pruebas: Los usuarios deben ejecutar varios comandos para realizar una prueba completa, lo que puede ser tedioso.

# Resemble.js
## Pros:

* Integración y uso simple: Resemble.js se puede integrar fácilmente en cualquier proyecto Node.js y es sencillo de usar para comparar visualmente dos imágenes.
* Eficiente para pruebas rápidas de cambios visuales: Es muy útil para detectar cambios en elementos específicos de la interfaz de Ghost, como ajustes en el diseño de temas o actualizaciones de componentes.
* Bajo consumo de recursos: Al ser una herramienta más ligera que BackstopJS, consume menos recursos del sistema, lo cual es ventajoso en entornos con recursos limitados.
## Contras:

* Limitado a comparaciones de imágenes estáticas: No soporta la automatización de interacciones del usuario ni captura de pantallas automáticamente, lo cual limita su uso a comparaciones entre imágenes preexistentes.
* Dependiente de la calidad de las imágenes de entrada: Las pruebas pueden verse afectadas si las imágenes no están perfectamente alineadas o varían en tamaño, lo que requiere preparación y mantenimiento constante de las imágenes base.