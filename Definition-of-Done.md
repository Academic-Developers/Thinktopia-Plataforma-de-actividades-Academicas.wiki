
#  Definition of Done (DoD) - Thinktopia Project

**Objetivo:** Asegurar que cada tarea esté completamente terminada y cumpla con los estándares mínimos de calidad acordados por el equipo de Thinktopia.

## Alcance

**Este DoD aplica a:**

* Tareas técnicas (TK)

* Historias de Usuario (US)

* Documentacion del PROYECTO (DOC) 

* Maquetado estático y responsive

* Correcciones o mejoras

* Documentación asociada a entregas

## Requisitos generales:

Cada tarea (TK), (US) o ítem se considerará “Hecho” solo si cumple con los criterios correspondientes a su tipo, detallados a continuación.

### Tareas Técnicas / Desarrollo (código, maquetado, implementación)

- El código es limpio, legible y sigue las convenciones acordadas:
    - HTML semántico, buenas prácticas en CSS.
    - **Angular:** Se respeta la guía de estilo de Angular (estructura por módulos o *feature*). Los componentes son modulares y siguen el principio de responsabilidad única(SRP).
    - **Django:** Se siguen las convenciones de Django(estructura de apps, modelos, vistas, templates). Se utiliza el patrón MVT (Model-View-Template).
- El código está documentado internamente cuando es necesario:
    - Nombres claros, comentarios útiles.
    - **Angular:** Se usan comentarios JSDoc o similares para documentar componentes, servicios y métodos clave.
    - **Django:** Los modelos y vistas críticos tienen docstrings claros explicando su propósito y lógica.
- La vista o componente es responsive y funciona correctamente en distintos tamaños de pantalla.
- La aplicación es accesible y cumple con las pautas WCAG 2.1 AA.
- El HTML y CSS pasan la validación W3C. **Se ejecutaron pruebas manuales y funcionales, incluyendo:**
    - **Angular:** Verificación de la **correcta interacción y flujo de datos** entre componentes y servicios.
    - **Django:** Validación de los *endpoints* de la API y las consultas a la base de datos (ORMs) para asegurar su **eficiencia y seguridad**.
- Se ejecutó Lighthouse y no se obtuvieron valores críticos (<60%) sin justificar.
- El código está correctamente versionado en Git y tiene mensajes de commit claros, atómicos y con prefijos.
- Fue revisado por al menos un integrante del equipo (Pull Request o revisión cruzada).
- El código es mergeable sin conflictos y sigue la estructura de carpetas definida.

### Tareas de Documentación (Wiki, DoD, ceremonias, manuales, readme)

- El contenido está completo, claro y redactado correctamente.
- Se usó vocabulario técnico apropiado y sin errores gramaticales ni ortográficos.
- Está alojado en la ubicación correspondiente (Wiki, README).
- Refleja el estado actual del proyecto a la fecha de entrega.
- Fue revisado por otro miembro del equipo.

## Consideraciones y exclusiones

- Este DoD no incluye pruebas unitarias ni de integración.
- Algunas tareas pueden depender de datos simulados o estructuras temporales.
- Si una tarea depende de otra, no se debe cerrar hasta que todas las dependencias estén resueltas.
 



  

**Última revisión:** 2025-23-10