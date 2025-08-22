# Sistema de Branching en Academic Developers 

## 🧠 Objetivo

Establecer una estructura clara para el uso de ramas en el repositorio del proyecto, facilitando la colaboración del equipo, la integración de nuevas funcionalidades y el control de versiones.

---

## 🌳 Ramas Principales

### `main`
- Representa la versión estable del proyecto.
- Solo se actualiza mediante merge desde develop cuando se completa una entrega o versión lista para producción.
- Ningún integrante debe trabajar directamente sobre esta rama.

### `develop`
- Es la rama principal de desarrollo.
- Contiene la integración de las funcionalidades desarrolladas por todos los miembros del equipo.
- Cada integrante debe hacer un **pull request** hacia `develop` cuando haya terminado una tarea asignada.

### `release`
- Nace de Develop cuando se acerca el lanzamiento de una nueva versión.
- En esta rama es dónde se realizan pruebas,corrigen Bugs y se hacen los ajustes correspondientes antes de que la versión sea lanzada.
- La persona designada fusiona la rama relase hacia develop y main. 
---

## 👥 Ramas Personales

Cada integrante trabaja en una rama con su nombre de usuario o identificador. Esto permite:

- Aislar el trabajo individual.
- Evitar conflictos frecuentes.
- Mantener un flujo de integración ordenado.

---

## 🔁 Flujo de Trabajo

1. Clonar el repositorio.
2. Crear o actualizar la rama personal si no existe.
3. Hacer los cambios en esa rama.
4. Realizar **commits claros y descriptivos**.
5. Hacer *push* a la rama personal.
6. Realizar un **pull request (PR)** hacia `develop` cuando esté completa la funcionalidad o tarea.
7. Un miembro del equipo o el Scrum Master revisará y aprobará el PR.
8. Luego se hace el *merge* a `develop`.
9. Cuando el proyecto esté listo para una entrega, el Scrum Master o la persona asignada crea la rama release.
10. Se realizan las pruebas correspondientes en release y una vez que la versión sea estable se hace un merge hacía main y también se hace un merge de vuelta a develop para asegurar que las correcciones de la fase de lanzamiento no se pierdan.

.
---

## ✅ Recomendaciones

- Hacer `pull` frecuente de la rama `develop` para evitar conflictos.
- Nombrar bien los *commits* (ejemplo: `feat: agregar vista de estadísticas`).
- Probar que todo funcione antes de hacer un MERGE.
