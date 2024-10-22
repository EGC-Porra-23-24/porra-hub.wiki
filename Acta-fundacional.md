# Porra-hub
* Grupo 3
* Curso escolar: 2024/2025
* Asignatura: Evolución y gestión de la configuración

## Miembros del grupo
| Apellidos, Nombre           | Horas | Commits | LoC | Test | Issues | Work Item |
|-----------------------------|-------|---------|-----|------|--------|-----------|
| Escobar Sánchez, Alberto    |       |         |     |      |        | Sign up validation |
| Gómez de Tovar, Jorge       |       |         |     |      |        | Upload from GitHub / Zip |
| González González, Ignacio  |       |         |     |      |        | Create communities |
| Orta Pérez, Manuel          |       |         |     |      |        | Download all |
| Rufián Jiménez, Pablo       |       |         |     |      |        | Fakenodo |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Horas**: número de horas empleadas en el proyecto
* **Commits**: solo contar los commits hechos por miembros del equipo, no lo commits previos
* **LoC** (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* **Test**: solo contar los test realizados por el equipo nuevos
* **Issues**: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* **Work Item**: principal WI del que se ha hecho cargo el miembro del proyecto


## Resumen ejecutivo

El siguiente documento tiene como objetivo mostrar las técnicas para la gestión de la configuración que se llevarán a cabo durante el desarrollo del proyecto. 

## Gestión de la configuración

### Estándares de código

- Usar el formato **`snake_case`** para **nombres de variables** y **funciones**.
- Las **funciones** se nombran con **verbos en imperativo**.
- Las **variables** deben ser **sustantivos claros** que describan su relación con el dato.
- Usar el formato **`camelCase`** para **nombres de clases**.
- Usar **decoradores** para definir las rutas de manera **clara**.
- **Eliminar código muerto**.
- El código debe estar en **inglés**.
- Respetar la **tabulación** adecuada.


### Política de commits

#### Feat (Funcionalidades nuevas):
Utiliza el prefijo Feat: para cualquier nuevo desarrollo que agregue una funcionalidad al proyecto.
###### Formato: feat(módulo): <descripción breve y precisa de la nueva funcionalidad>
###### Ejemplo:
    feat(auth): Agregar autenticación de usuario con JWT
    feat(explore): Implementar componente de búsqueda avanzada
#### Fix (Correcciones de Bugs):
Utiliza el prefijo Fix: para corregir errores o problemas en el código que no estaban funcionando correctamente.
###### Formato: fix(módulo): <descripción breve del error corregido>
###### Ejemplo:
    fix(auth): Corregir error de carga en el formulario de registro
    fix(billing): Arreglar cálculo incorrecto en el módulo de facturación
#### Config (Configuraciones):
Utiliza el prefijo Config: para cambios en la configuración del entorno, archivos de dependencias, ajustes en el CI/CD, o configuraciones generales del proyecto.
###### Formato: Config(módulo): <descripción breve del cambio de configuración>
###### Ejemplo:
    config(fakenodo): Actualizar versión de fakenodo
    config(workflow): Ajustar configuración de uvlhub para reglas más estrictas
#### Reglas Generales para los Mensajes de Commits:

Los mensajes deben ser cortos y descriptivos, explicando claramente qué se ha hecho en el commit sin detalles técnicos extensos.

Si el cambio afecta múltiples áreas (e.g., una nueva funcionalidad que también corrige un bug), usa los prefijos combinados: Feat/Fix:.

Si es necesario, agrega una descripción más larga debajo del mensaje principal para detalles técnicos o contextuales.
###### Ejemplo de un commit más completo:
    feat(explore): Agregar endpoint para la búsqueda de productos

    - Implementa lógica de búsqueda en base a nombre y categoría
    - Agrega paginación a los resultados
    
Este esquema permite mantener un historial de commits limpio y estructurado, haciendo que la revisión y el seguimiento de los cambios sea más sencillo.

### Política de issues
La política de asignación de issues establece que cada tarea debe estar asociada a una única issue que corresponda a una funcionalidad específica. Cada issue debe incluir una descripción de la funcionalidad a desarrollar y los criterios de aceptación. La asignación de un responsable por issue asegura que siempre haya una persona encargada de la tarea.

En caso de tareas complejas, se recomienda dividirlas en issues más pequeñas para garantizar que cada una se pueda completar en un plazo razonable, por último, una issue será cerrada cuando se cumplan los criterios de aceptación y haya sido revisada.

Una de las ventajas de esta política es que aporta claridad, ya que cada issue se asocia a una tarea específica, lo que facilita el seguimiento. Al tener un responsable asignado, se asegura que siempre haya alguien encargado de la tarea. Además, dividir tareas complejas en issues más pequeñas ayuda a avanzar de manera más ordenada.

Por otro lado, una desventaja es que una excesiva fragmentación puede complicar la visión general del proyecto. Gestionar muchas issues pequeñas también puede aumentar la carga de trabajo. Además, las dependencias entre tareas pueden generar retrasos si una issue no puede cerrarse hasta que otra esté completada.

### Política de ramificación

La política de ramificación a usar será GitHubFlow.

El repositiorio empieza con una rama *main*. Por cada feature o issue se creará se crea una rama *feature* dedicada. Una vez la feature se halla completado o la issue esté resuelta, la rama main se fuciona con la rama *feature*, integrando los cambios y la rama feature es borrada.

![Alt text](https://miro.medium.com/v2/resize:fit:640/format:webp/0*rbfavU61xc3QKWgt.jpeg "GitHub Flow")


Cada vez que se hace *merge* desde main, se activa el mecanismo de integración continua (CI) y despliege continuo (CD). Esta política asegura que cada feature este completamente desarollada antes de integrarse con producción, evitando posibles errores.

Esta política favorece el CD en constrate con GitFlow, no requiriendo revisión manual cada vez que se quiera subir una versión a la rama de producción. No obstante, no favorece la CI tanto como otras políticas como Trunk-Based, debido a cómo hay que esperar que cada feature esté completa antes de integrarse.



### Política de versionado
A continuación se definen las reglas para la numeración y el mantenimiento de versiones del proyecto. La versión se expresará en formato **`X.Y.Z`**, donde:
* **`X`**: Versión Mayor
* **`Y`**: Versión Menor
* **`Z`**: Parche

La versión mayor se incrementa cuando se añaden cambios importantes en la funcionalidad de la aplicación que puedan romper la compativilidad con versiones anteriores. Por cada Milestone, también, se realizará un nuevo incremento en la versión mayor.

La versión menor se incrementa cuando se añaden nuevas funcionalidades que sean compatible con las versiones anteriores. 

Los parches se incrementan cuando se realizan corrección de bus o mejoras pequeñas que no agregen nueva funcionalidad.

**Ejemplo de uso**:
- Versión 1.0.0: Primera versión del software.
- Versión 1.1.0: Se agrega una nueva función sin romper la compatibilidad.
- Versión 1.1.1: Se corrige un error menor, manteniendo la compatibilidad.
- Versión 2.0.0: Se introduce un cambio mayor que rompe la compatibilidad con versiones anteriores.

## Gestión de conflictos

Para abordar la gestión de conflictos, se procederá a seguir estos pasos:
- Informar: Registrar la incidencia con una descripción clara del problema.
- Reproducir: Replicar el error en un entorno controlado.
- Diagnosticar: Investigar la causa raíz del problema.
- Arreglar: Corregir el error resolviendo la causa, no solo los síntomas. Subir los cambios a preproducción y documentar en el sistema de gestión.
- Analizar: Aprender de la incidencia y documentar el proceso para evitar errores similares en el futuro.
