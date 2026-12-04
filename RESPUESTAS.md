# Respuestas de la prueba final

### a. ¿Qué diferencia hay entre fork, clone y rama?
- **Fork:** Es una copia independiente de un repositorio remoto que se crea en nuestra propia cuenta de GitHub, normalmente para colaborar en proyectos ajenos o proponer cambios sin tener permisos de escritura en el repositorio original.
- **Clone:** Es descargar una copia completa de un repositorio remoto (su código e historial) a nuestro computador para poder trabajar en local.
- **Rama (branch):** Es una línea de desarrollo paralela dentro del mismo repositorio que permite trabajar en nuevas funcionalidades o correcciones sin alterar directamente la rama principal (`main`).

### b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?
- **`git revert`:** Se usa cuando el commit que queremos deshacer **ya se subió a un repositorio compartido**, porque no reescribe el historial: crea un commit nuevo que revierte los cambios del commit anterior de forma segura para el equipo.
- **`git reset --soft`:** Se usa **solo en commits locales** que aún no se han compartido (`push`), cuando queremos deshacer el commit pero conservar los cambios ya preparados en el área de *staging* para corregir el mensaje o ajustar algo antes de volver a hacer commit.

### c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?
Siguiendo el versionado semántico (**SemVer**: `MAYOR.MENOR.PARCHE`):
- Si se **agrega una funcionalidad** compatible con la versión actual, sube la versión menor y el parche vuelve a cero: **`1.3.0`**.
- Si se **corrige un error** sin agregar funcionalidades nuevas ni romper compatibilidad, sube el parche: **`1.2.1`**.

### d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?
Un **Pull Request (PR)** sirve para proponer e integrar cambios de una rama hacia otra (por ejemplo, de una rama *feature* hacia `main`) dejando un espacio visible para comparar código, discutir mejoras y validar pruebas antes de fusionar. Debe revisarlo otra persona porque una segunda mirada ayuda a detectar errores, problemas de seguridad, código confuso o incumplimiento de estándares que el autor pudo pasar por alto, mejorando la calidad y el conocimiento compartido del equipo.

### e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
No se deben subir archivos con **información sensible** (contraseñas, tokens, llaves API, archivos `.env`), ni **archivos pesados o autogenerados** (como `node_modules/`, compilados, caché, binarios o archivos del sistema como `.DS_Store`). Se evita creando y manteniendo un archivo **`.gitignore`** con los patrones o carpetas que Git debe ignorar, además de revisar `git status` antes de hacer `git add` y `git commit`.
