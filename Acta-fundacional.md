# Porra-hub
* Grupo 3
* Curso escolar: 2024/2025
* Asignatura: Evolución y gestión de la configuración

## Miembros del grupo
| Apellidos, Nombre           | UVUS       | Commits | LoC | Test | Issues | Work Item |
|-----------------------------|------------|---------|-----|------|--------|-----------|
| Escobar Sánchez, Alberto    | albescan1  | 14      | 1045| 9    | 7      | Fakenodo, Sign up validation |
| Gómez de Tovar, Jorge       | jorgomde   | 40      | 3612| 15   | 9      | Upload from GitHub / Zip |
| González González, Ignacio  | igngongon2 | 65      | 5430| 31   | 11     | Create communities |
| Orta Pérez, Manuel          | manortper1 | 25      | 2195| 9    | 10     | Download all |
| Rufián Jiménez, Pablo       | pabrifjim  | 24      | 909 | 11   | 11     | Advanced models search |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Commits**: Solo contar los commits hechos por miembros del equipo, no los commits previos.
* **LoC** (líneas de código): Solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
* **Test**: Solo contar los tests realizados por el equipo, nuevos.
* **Issues**: Solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
* **Work Item**: Principal WI del que se ha hecho cargo el miembro del proyecto.

## Resumen ejecutivo

El siguiente documento tiene como objetivo mostrar las técnicas para la estructura organizacional y para la gestión de la configuración que se llevarán a cabo durante el desarrollo del proyecto.

## Work Items a implementar
- **Fakenodo**: Reemplazar las rutas de Zenodo por llamadas a base de datos para sustituirlo el módulo en upload dataset, para almacenarlo en local en vez de enviarlo a Zenodo para ahorrar tiempo de espera.
- **Create communities** (HIGH): Posibilidad de listar, ver, buscar, crear, editar y borrar comunidades, y la posibilidad de asignarlas a un dataset cuando se vaya a subir el mismo. Funcionalidad sobre unirse y abandonar una comunidad, así como aceptar o rechazar solicitudes de unión.
- **Advanced models search** (HIGH):
- **Download all** (MEDIUM): Botón que descargue todos los datasets disponibles y todos los ficheros de dichos datasets en todos los formatos de descarga disponibles.
- **Upload from GitHub / Zip** (MEDIUM):Posibilidad de subir un dataset a partir de un archivo en formato zip / Posibilidad de subir un dataset a partir de un zip o directamente los modelos uvl desde un repositorio en github
- **Sign up validation** (LOW): Verificación de email en la que un usuario tendrá que usar un link enviado por correo para poder registrarse en el sistema

## Estructura organizacional

Se distinguen tres tipos de roles dentro del proyecto: Coordinador, Desarrollador y QA, pudiendo pertenecer o tener responsabilidades dentro de varios roles a la vez.
- **Coordinador**: Encargado de realizar reuniones y asegurar el cumplimiento de la metodología de trabajo.
- **Desarrollador**: Encargados de implementar el código, resolver errores y cumplir con las funcionalidades definidas.
- **QA**: Asegura la calidad del producto realizando pruebas y reportando errores.

| Apellidos, Nombre           | Coordinador | Desarrollador | QA |
|-----------------------------|-------------|---------------|----|
| Escobar Sánchez, Alberto    |             | X             | X  |
| Gómez de Tovar, Jorge       |             | X             | X  |
| González González, Ignacio  | X           | X             | X  |
| Orta Pérez, Manuel          |             | X             | X  |
| Rufián Jiménez, Pablo       |             | X             | X  |

## Gestión de la configuración

El código se almacenará en GitHub. Todo el equipo tendrá acceso al repositorio con permisos suficientes para poder realizar sus tareas. Se creará una organización que albergará el repositorio con el código, y, a su vez, se creará un Project para poder ver las tareas que va realizando cada integrante del equipo.  
El repositorio será un fork del repositorio [EGCETSII/uvlhub](https://github.com/EGCETSII/uvlhub), al cual se le propondrán diferentes mejoras y cambios para mejorarlo.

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

Se utilizará la especificación de commits de [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) para hacer los mensajes de commits de manera estructurada y estándar. La estructura sigue el siguiente formato:

    <tipo>(<módulo de trabajo>): <descripción breve>
    <LINEA EN BLANCO>
    <cuerpo opcional del mensaje>
    <LINEA EN BLANCO>
    <footer opcional>

Los principales tipos de commits que se utilizarán durante el desarrollo del proyecto serán los siguientes:

**Feat (Funcionalidades nuevas)**:  
Utiliza el prefijo `feat:` para cualquier nuevo desarrollo que agregue una funcionalidad al proyecto.  
> **Formato: feat(módulo): <descripción breve y precisa de la nueva funcionalidad>**

Ejemplo:

    feat(auth): Agregar autenticación de usuario con JWT  
    feat(explore): Implementar componente de búsqueda avanzada

**Fix (Correcciones de Bugs)**:  
Utiliza el prefijo `fix:` para corregir errores o problemas en el código que no estaban funcionando correctamente.  
> **Formato: fix(módulo): <descripción breve del error corregido>**

Ejemplo:

    fix(auth): Corregir error de carga en el formulario de registro  
    fix(billing): Arreglar cálculo incorrecto en el módulo de facturación

**Chore (Configuraciones)**:  
Utiliza el prefijo `chore:` para cambios en la configuración del entorno, archivos de dependencias, ajustes en el CI/CD, o configuraciones generales del proyecto.  
> **Formato: chore(módulo): <descripción breve del cambio de configuración>**

Ejemplo:

    chore(fakenodo): Actualizar versión de fakenodo  
    chore(workflow): Ajustar configuración de uvlhub para reglas más estrictas

#### Reglas Generales para los Mensajes de Commits:

- Los mensajes deben ser cortos y descriptivos, explicando claramente qué se ha hecho en el commit sin detalles técnicos extensos.
- Si el cambio afecta múltiples áreas (e.g., una nueva funcionalidad que también corrige un bug), usa los prefijos combinados: `Feat/Fix:`.
- Si es necesario, agrega una descripción más larga debajo del mensaje principal para detalles técnicos o contextuales.

Ejemplo de un commit más completo:

    feat(explore): Agregar endpoint para la búsqueda de productos

    - Implementa lógica de búsqueda en base a nombre y categoría
    - Agrega paginación a los resultados

Este esquema permite mantener un historial de commits limpio y estructurado, haciendo que la revisión y el seguimiento de los cambios sea más sencillo.

### Política de issues

La política de asignación de issues establece que cada tarea debe estar asociada a una única issue que corresponda a una funcionalidad específica. Cada issue debe incluir una descripción de la funcionalidad a desarrollar y los criterios de aceptación. La asignación de un responsable por issue asegura que siempre haya una persona encargada de la tarea.

En caso de tareas complejas, se recomienda dividirlas en issues más pequeñas para garantizar que cada una se pueda completar en un plazo razonable. Por último, una issue será cerrada cuando se cumplan los criterios de aceptación y haya sido revisada.

Se destacan 5 tipos de issues distintas:

- **Configuration**: Issue diseñada para cambios en la configuración del proyecto.
- **Feat**: Issue diseñada para añadir nueva funcionalidad al proyecto.
- **Test**: Issue diseñada para agregar o mejorar pruebas del proyecto.
- **Fix**: Issue diseñada para reportar un error en el proyecto.
- **Documentation**: Issue diseñada para crear, actualizar o mejorar la documentación.

Cada tipo de issue tiene distintos campos los cuales se deben rellenar lo mejor y con el mayor detalle posible a la hora de crearla para facilitar el trabajo del resto de los integrantes del equipo.

#### Issues en el Project

Como se ha mencionado previamente, este proyecto utilizará los Projects de GitHub para gestionar mejor las incidencias. Con Project podemos planificar y rastrear el progreso de nuestras incidencias.  
El Project estará formado por 4 columnas:

- **No Status**: Utilizada para aquellas incidencias que no se han empezado a trabajar.
- **In Progress**: Utilizada para aquellas incidencias que estén en progreso. Salvo excepciones, solo podrá haber una incidencia en In Progress por persona.
- **In Review**: Utilizada para las incidencias que se encuentren acabadas y necesiten ser revisadas y aprobadas por otro integrante del grupo.
- **Done**: Utilizada para las incidencias que hayan sido aprobadas y dadas como acabadas.

### Política de ramificación

El repositorio empieza con una rama `main`. Por cada feature o issue se creará una rama dedicada. Una vez la feature esté completada o la issue esté resuelta, la rama `main` se fusionará con la rama dedicada, integrando los cambios y la rama será borrada.

![Alt text](https://miro.medium.com/v2/resize:fit:640/format:webp/0*rbfavU61xc3QKWgt.jpeg "GitHub Flow")

Cada vez que se hace un *merge* desde `main`, se activa el mecanismo de integración continua (CI) y despliegue continuo (CD). Esta política asegura que cada feature esté completamente desarrollada antes de integrarse con producción, evitando posibles errores.

Para la creación de nuevas ramas se seguirá el siguiente patrón:

> **Formato: tipo/título-de-la-issue**

Siendo tipo cualquiera de los posibles tipos de issues que hay en el proyecto previamente explicados.

### Política de Pull requests

Las Pull Requests únicamente requerirán de título, el cual debe ser el mismo que la issue a la que pone solución. Opcionalmente, se podrá añadir una descripción. Para analizar las Pull Requests se utilizará la aplicación de GitHub [CodiumAI PR-Agent (Free)](https://github.com/Codium-ai/pr-agent), que se encargará de realizar la descripción de los cambios producidos y mostrará otra información relevante como una estimación de esfuerzo y un score, además de proponer posibles cambios.

### Política de workflows

![imagen](https://github.com/user-attachments/assets/e4d51231-dc36-4b62-af52-34ad07a64d36)

En el proyecto vamos a utilizar un total de 6 workflows, de los cuales 4 pertenecen a la Integración Continua y 2 al Despliegue Continuo y pasaremos a explicar cada uno de ellos.

- **Auto-format Python files on push**: Workflow dedicado a corregir errores de lint automáticamente después de hacer push a un commit.  Este workflow se ejecuta cuando se hace push de un commit en las ramas que comiencen por feature/ o fix/ y solo actúa en los archivos .py.

El resto de workflows se ejecutan siguiendo la estrutura definida en ci-cd-pipeline, donde los tres primeros se ejecutan cuando se haga push a main, se cree una pull request a main o se cree una release. Validate-main-branch se asegura que solo se ejecute los dos workflows de integración continua cuando se haga push a la rama main después de aprobar una pull request.
- **Commits Syntax Checker**: Verifica que los mensajes de los commits sigan el estándar de Conventional Commits.  
- **Codacy**: Análisis automático de calidad y seguridad del código.  
- **Tests**: Ejecuta todas las pruebas unitarias y verifica que se superen correctamente.  
- **Deploy Render**: Despliega la aplicación en [Render](https://render.com/) utilizando la base de datos de [filess.io](https://filess.io/).  
- **Docker Publish**: Publica el proyecto en [DockerHub](https://hub.docker.com/).  

### Política de versionado

A continuación se definen las reglas para la numeración y el mantenimiento de versiones del proyecto. La versión se expresará en formato **`X.Y.Z`**, donde:
* **`X`**: Versión Mayor
* **`Y`**: Versión Menor
* **`Z`**: Parche

La versión mayor se incrementa cuando se añaden cambios importantes en la funcionalidad de la aplicación que puedan romper la compatibilidad con versiones anteriores. Por cada Milestone, también se realizará un nuevo incremento en la versión mayor.

La versión menor se incrementa cuando se añaden nuevas funcionalidades que sean compatibles con las versiones anteriores.

Los parches se incrementan cuando se realizan correcciones de bugs o mejoras pequeñas que no agreguen nueva funcionalidad.

**Ejemplo de uso**:

    Versión 1.0.0: Primera versión del software.
    Versión 1.1.0: Se agrega una nueva función sin romper la compatibilidad.
    Versión 1.1.1: Se corrige un error menor, manteniendo la compatibilidad.
    Versión 2.0.0: Se introduce un cambio mayor que rompe la compatibilidad con versiones anteriores.

Dada la naturaleza del proyecto, solo se realizará una única versión y será a la entrega del mismo. En caso de seguir avanzando en el proyecto, se irán añadiendo según las circunstancias.

## Gestión de conflictos

Para abordar la gestión de conflictos, se procederá a seguir estos pasos:
- **Informar**: Registrar la incidencia con una descripción clara del problema.
- **Reproducir**: Replicar el error en un entorno controlado.
- **Diagnosticar**: Investigar la causa raíz del problema.
- **Arreglar**: Corregir el error resolviendo la causa, no solo los síntomas. Subir los cambios a preproducción y documentar en el sistema de gestión.
- **Analizar**: Aprender de la incidencia y documentar el proceso para evitar errores similares en el futuro.

## Declaración de compromisos

Todos los integrantes de este grupo nos comprometemos a trabajar y finalizar este proyecto en el plazo de tiempo establecido haciendo cumplir lo establecido en este acta fundacional.