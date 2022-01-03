La regularidad con la que se produzcan los commits estará bajo la decisión del desarrollador, sin embargo, este deberá seguir una nomenclatura estandarizada para así facilitar la legibilidad del proyecto.

Para ello primero se denomina el tipo de commit que es: 
- Feature: Nueva funcionalidad implementada (o en proceso de implementación) en el commit.
- Fix: Cambio en el código que anteriormente provocaba errores.
- Update: Funcionalidad cambiada/actualizada o cosas añadidas a esta.
 
Seguido con un "/" y una descripción clara y concisa de lo que se ha hecho.

Ejemplo:
git commit -m "feature/ Añadir las operaciones CRUD básicas a la base de datos."

Se debe hacer uso del verbo infinitivo, para que el mensaje del commit describe que hace ese commit.