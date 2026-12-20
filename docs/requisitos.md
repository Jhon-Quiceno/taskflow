# Especificación de requerimientos — TaskFlow

| Versión | Fecha | Estado |
|---|---|---|
| 1.0 | 2026-12-19 | Aprobado para el MVP |

Estructura basada en ISO/IEC/IEEE 29148 (sucesor de IEEE 830). Los requisitos no funcionales siguen el modelo de calidad ISO/IEC 25010.

---

## 1. Introducción

### 1.1 Propósito

Este documento define **qué** debe hacer TaskFlow, para **quién** y **bajo qué restricciones**. No define **cómo** se implementa: eso corresponde a los documentos de diseño y a los ADR (`docs/adr/`).

Es la referencia para planificar issues, escribir tests de aceptación y decidir si una funcionalidad está terminada.

### 1.2 Alcance

TaskFlow es una aplicación web para gestionar proyectos colaborativos con tableros Kanban. Permite crear proyectos, organizar tareas en columnas, moverlas según su avance, asignarlas a miembros del equipo y controlar quién puede ver o modificar cada proyecto.

**Dentro del alcance:** proyectos, tableros, columnas con límite WIP, tareas, comentarios, miembros con roles, autenticación, notificaciones, actualización en tiempo real y asistencia con IA.

**Fuera del alcance:** ver la sección [8.4](#84-fuera-del-alcance-wont).

### 1.3 Referencias

- Plan de la ruta: `Ruta Java + Spring Boot proyecto TaskFlow v2.docx` (fuera del repositorio).
- ISO/IEC/IEEE 29148:2018 — Ingeniería de requisitos.
- ISO/IEC 25010:2023 — Modelo de calidad del producto.

---

## 2. Descripción general

### 2.1 Perspectiva del producto

TaskFlow es un producto nuevo e independiente: un monolito web que renderiza las páginas en el servidor (Thymeleaf) y guarda los datos en PostgreSQL. Se ejecuta en local como un único archivo `.jar`.

### 2.2 Actores

| Actor | Descripción |
|---|---|
| Visitante | Persona sin sesión iniciada. Solo puede registrarse o iniciar sesión. |
| Usuario | Persona registrada con sesión iniciada. Puede crear proyectos y ser miembro de otros. |
| OWNER | Rol de un usuario **dentro de un proyecto**. Control total del proyecto. |
| MEMBER | Rol dentro de un proyecto. Trabaja con las tareas, pero no administra el proyecto. |
| VIEWER | Rol dentro de un proyecto. Solo lectura. |
| Sistema | Procesos automáticos: notificaciones, correos programados, limpieza. |

Los roles son **por proyecto**: la misma persona puede ser OWNER en un proyecto y VIEWER en otro.

### 2.3 Matriz de permisos

| Acción | OWNER | MEMBER | VIEWER |
|---|:---:|:---:|:---:|
| Ver tablero, tareas y comentarios | ✅ | ✅ | ✅ |
| Crear, editar, mover y borrar tareas | ✅ | ✅ | ❌ |
| Comentar | ✅ | ✅ | ❌ |
| Editar o borrar sus propios comentarios | ✅ | ✅ | ❌ |
| Borrar comentarios de otros | ✅ | ❌ | ❌ |
| Ser asignado a una tarea | ✅ | ✅ | ❌ |
| Gestionar columnas y límites WIP | ✅ | ❌ | ❌ |
| Agregar, quitar o cambiar el rol de miembros | ✅ | ❌ | ❌ |
| Editar nombre y descripción del proyecto | ✅ | ❌ | ❌ |
| Archivar y restaurar el proyecto | ✅ | ❌ | ❌ |

La autorización se valida **siempre en el servidor**. Ocultar un botón en la vista no es una medida de seguridad.

### 2.4 Restricciones

- **R-01** Java 21 y Spring Boot 4.2.x.
- **R-02** Vistas renderizadas en el servidor con Thymeleaf.
- **R-03** Base de datos PostgreSQL. Sin Docker: todo se instala y se ejecuta en local.
- **R-04** Arquitectura hexagonal: el dominio no depende de frameworks.
- **R-05** Interfaz en español.

### 2.5 Supuestos y dependencias

- **S-01** Todos los usuarios tienen un correo electrónico único.
- **S-02** Solo se agregan como miembros usuarios que ya están registrados.
- **S-03** La zona horaria de referencia para las fechas de vencimiento es la del servidor (America/Bogota).
- **S-04** Las funcionalidades de IA dependen de un modelo local (Ollama) disponible en la máquina.

---

## 3. Modelo de dominio

```mermaid
classDiagram
    direction LR
    User "1" -- "*" ProjectMember
    Project "1" -- "*" ProjectMember : miembros
    Project "1" -- "1" Board
    Board "1" -- "*" BoardColumn : columnas ordenadas
    BoardColumn "1" -- "*" Task : tareas ordenadas
    Task "*" --> "0..1" User : asignado
    Task "1" -- "*" Comment
    Comment "*" --> "1" User : autor
    User "1" -- "*" Notification

    class Project { name; description; archived }
    class ProjectMember { role: OWNER | MEMBER | VIEWER }
    class BoardColumn { name; position; statusCategory; wipLimit? }
    class Task { title; description; priority; dueDate?; position; status }
```

### 3.1 Ciclo de vida de una tarea

```mermaid
stateDiagram-v2
    [*] --> TODO
    TODO --> IN_PROGRESS : empezar
    IN_PROGRESS --> TODO : devolver
    IN_PROGRESS --> DONE : terminar
    DONE --> TODO : reabrir
```

No existe la transición directa `TODO → DONE`: una tarea debe pasar por "en progreso".

### 3.2 Relación entre columnas y estados

Cada columna tiene una **categoría de estado** (`TODO`, `IN_PROGRESS` o `DONE`). Mover una tarea a una columna cambia su estado a la categoría de esa columna, y el movimiento solo se permite si la transición es válida según el diagrama anterior. Así el usuario puede crear columnas propias ("Revisión", "Bloqueado") sin romper las reglas de estado.

---

## 4. Reglas de negocio

| ID | Regla | Detalle |
|---|---|---|
| **RN1** | Proyecto con tablero por defecto | Al crear un proyecto se crean, en una sola operación, su tablero y tres columnas: «Por hacer» (TODO), «En progreso» (IN_PROGRESS) y «Hecho» (DONE). Si algo falla, no se crea nada. El creador queda como OWNER. |
| **RN2** | Límite WIP | Una columna puede tener un límite WIP (entero ≥ 1) o ninguno. No se puede agregar ni mover una tarea a una columna llena. El límite no puede fijarse por debajo del número actual de tareas de la columna. La regla se cumple aunque dos usuarios lo intenten al mismo tiempo. |
| **RN3** | Transiciones de estado | Solo se permiten las transiciones de la sección 3.1. Una tarea en DONE no se puede editar: primero hay que reabrirla. |
| **RN4** | Asignación | Solo se puede asignar una tarea a un miembro del proyecto con rol OWNER o MEMBER. Si un miembro sale del proyecto, sus tareas quedan sin asignar. |
| **RN5** | Fecha de vencimiento | Al crear o editar una tarea, la fecha de vencimiento (opcional) no puede ser anterior a hoy. Una tarea cuya fecha ya pasó y no está en DONE se considera **vencida**. |
| **RN6** | Posiciones contiguas | Las posiciones de las tareas dentro de una columna, y de las columnas dentro de un tablero, empiezan en 0 y no tienen huecos después de crear, mover o borrar. |
| **RN7** | Siempre un OWNER | Un proyecto siempre tiene al menos un OWNER. El último OWNER no puede salir del proyecto ni cambiar su propio rol. |
| **RN8** | Archivado | Los proyectos no se borran: se archivan. Un proyecto archivado es de solo lectura para todos y no aparece en el listado principal. El OWNER puede restaurarlo. |
| **RN9** | Columnas mínimas | Un tablero debe tener al menos una columna de cada categoría (TODO, IN_PROGRESS, DONE). Solo se puede borrar una columna vacía. |

---

## 5. Requisitos funcionales

Prioridad según **MoSCoW**: **M** (Must, imprescindible para el MVP), **S** (Should, importante pero no bloquea el MVP), **C** (Could, deseable), **W** (Won't, fuera de esta versión).

### 5.1 Usuarios y autenticación (USR)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-USR-01 | El sistema permite registrarse con nombre, correo y contraseña. | M | 7 |
| RF-USR-02 | El sistema permite iniciar y cerrar sesión con correo y contraseña. | M | 7 |
| RF-USR-03 | El sistema ofrece la opción «Recordarme» al iniciar sesión. | S | 7 |
| RF-USR-04 | El sistema permite iniciar sesión con Google. | C | 7 |

### 5.2 Proyectos y miembros (PRJ)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-PRJ-01 | El usuario puede crear un proyecto con nombre y descripción opcional (RN1). | M | 2–6 |
| RF-PRJ-02 | El usuario ve el listado de proyectos activos de los que es miembro. | M | 2 |
| RF-PRJ-03 | El OWNER puede editar el nombre y la descripción del proyecto. | M | 3 |
| RF-PRJ-04 | El OWNER puede agregar miembros por correo y asignarles un rol. | M | 7 |
| RF-PRJ-05 | El OWNER puede cambiar el rol de un miembro o quitarlo (RN7). | M | 7 |
| RF-PRJ-06 | Un miembro puede salir de un proyecto (RN7). | S | 7 |
| RF-PRJ-07 | El OWNER puede archivar y restaurar un proyecto (RN8). | M | 5 |

### 5.3 Tablero y columnas (BRD)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-BRD-01 | El usuario ve el tablero del proyecto con sus columnas y tareas ordenadas. | M | 2 |
| RF-BRD-02 | El OWNER puede crear, renombrar y reordenar columnas (RN6). | S | 5 |
| RF-BRD-03 | El OWNER puede borrar una columna vacía (RN9). | S | 5 |
| RF-BRD-04 | El OWNER puede fijar o quitar el límite WIP de una columna (RN2). | M | 6 |

### 5.4 Tareas (TSK)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-TSK-01 | Se puede crear una tarea con título, descripción, prioridad y fecha de vencimiento (RN5). | M | 1–2 |
| RF-TSK-02 | Se puede editar una tarea (RN3, RN5). | M | 2 |
| RF-TSK-03 | Se puede borrar una tarea (RN6). | M | 2 |
| RF-TSK-04 | Se puede mover una tarea a otra posición o columna (RN2, RN3, RN6). | M | 5–6 |
| RF-TSK-05 | Se puede asignar o desasignar una tarea (RN4). | M | 7 |
| RF-TSK-06 | El listado de tareas se puede filtrar por estado, prioridad, asignado y vencidas, y se muestra paginado. | M | 5 |
| RF-TSK-07 | Si dos usuarios editan la misma tarea a la vez, el segundo en guardar recibe un aviso de conflicto y no se pierden datos. | M | 6 |
| RF-TSK-08 | Las tareas vencidas se distinguen visualmente. | S | 3 |

### 5.5 Comentarios (CMT)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-CMT-01 | Un OWNER o MEMBER puede comentar una tarea. | S | 5 |
| RF-CMT-02 | El autor puede editar o borrar su comentario; el OWNER puede borrar cualquiera. | S | 7 |

### 5.6 Tiempo real y notificaciones (RT / NOT)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-RT-01 | Los cambios en el tablero se reflejan en vivo para quienes lo tienen abierto. | S | 9 |
| RF-RT-02 | El tablero muestra quién lo está viendo en ese momento. | C | 9 |
| RF-NOT-01 | El usuario recibe una notificación dentro de la app cuando le asignan una tarea. | S | 10 |
| RF-NOT-02 | El sistema envía cada día un correo con las tareas que vencen al día siguiente. | S | 10 |
| RF-NOT-03 | Si el envío de un correo falla, se reintenta sin perder la notificación. | S | 10 |

### 5.7 Inteligencia artificial (AI)

| ID | Requisito | Prioridad | Fase |
|---|---|:---:|:---:|
| RF-AI-01 | El usuario puede pedir un resumen en lenguaje natural del estado de un proyecto. | C | 13 |
| RF-AI-02 | El usuario puede crear una tarea a partir de texto libre («revisar el informe el viernes»). | C | 13 |
| RF-AI-03 | El usuario puede buscar tareas por significado, no solo por palabras exactas. | C | 13 |

---

## 6. Historias de usuario del MVP

Formato: **Como** [actor] **quiero** [acción] **para** [beneficio]. Los criterios de aceptación usan **Dado / Cuando / Entonces** y se convierten directamente en tests.

### HU-01 Registrarse · RF-USR-01

**Como** visitante **quiero** crear una cuenta **para** empezar a usar TaskFlow.

- Dado un correo ya registrado, cuando envío el formulario, entonces veo «Ya existe una cuenta con este correo».
- Dada una contraseña de menos de 8 caracteres, cuando envío, entonces veo «La contraseña debe tener al menos 8 caracteres».
- Dados datos válidos, cuando envío, entonces mi cuenta se crea, la contraseña se guarda cifrada y me redirige al inicio de sesión con el mensaje «Cuenta creada».

### HU-02 Iniciar y cerrar sesión · RF-USR-02

**Como** usuario **quiero** iniciar y cerrar sesión **para** acceder a mis proyectos de forma segura.

- Dadas credenciales incorrectas, cuando inicio sesión, entonces veo «Correo o contraseña incorrectos», sin indicar cuál de los dos falló.
- Dadas credenciales correctas, cuando inicio sesión, entonces veo mi listado de proyectos.
- Dada una sesión iniciada, cuando cierro sesión, entonces vuelvo al inicio de sesión y no puedo regresar a páginas privadas con el botón «Atrás».

### HU-03 Crear proyecto · RF-PRJ-01 · RN1

**Como** usuario **quiero** crear un proyecto **para** organizar el trabajo de un equipo.

- Dado un nombre vacío o de menos de 3 caracteres, cuando guardo, entonces veo «El nombre debe tener entre 3 y 80 caracteres».
- Dado un nombre igual al de otro de mis proyectos activos, cuando guardo, entonces veo «Ya tienes un proyecto con ese nombre».
- Dados datos válidos, cuando guardo, entonces se crea el proyecto con su tablero y las columnas «Por hacer», «En progreso» y «Hecho», y quedo como OWNER.
- Dado un fallo al crear cualquiera de las columnas, cuando guardo, entonces no queda ni el proyecto ni el tablero en la base de datos.

### HU-04 Gestionar miembros · RF-PRJ-04, RF-PRJ-05 · RN7

**Como** OWNER **quiero** agregar miembros y definir su rol **para** controlar quién trabaja en el proyecto.

- Dado un correo que no está registrado, cuando lo agrego, entonces veo «No existe un usuario con ese correo».
- Dado un usuario que ya es miembro, cuando lo agrego, entonces veo «Este usuario ya es miembro del proyecto».
- Dado que soy el único OWNER, cuando intento cambiar mi rol a MEMBER, entonces veo «El proyecto debe tener al menos un OWNER».
- Dado un MEMBER, cuando intenta abrir la página de gestión de miembros, entonces recibe un error 403.

### HU-05 Crear tarea · RF-TSK-01 · RN5, RN6

**Como** OWNER o MEMBER **quiero** crear una tarea **para** registrar trabajo pendiente.

- Dado un título vacío, cuando guardo, entonces veo «El título es obligatorio».
- Dado un título de más de 120 caracteres, cuando guardo, entonces veo «El título no puede superar los 120 caracteres».
- Dada una fecha de vencimiento anterior a hoy, cuando guardo, entonces veo «La fecha de vencimiento no puede estar en el pasado».
- Dados datos válidos, cuando guardo, entonces la tarea aparece al final de la columna «Por hacer», con estado TODO y prioridad MEDIUM si no elegí otra.

### HU-06 Editar tarea · RF-TSK-02, RF-TSK-07 · RN3

**Como** OWNER o MEMBER **quiero** editar una tarea **para** corregir o completar su información.

- Dada una tarea en DONE, cuando intento editarla, entonces veo «Reabre la tarea para editarla».
- Dado que otro usuario guardó cambios en la tarea mientras yo la editaba, cuando guardo, entonces veo «Otro usuario modificó esta tarea. Revisa los cambios antes de guardar» y mis datos siguen en el formulario.
- Dados datos válidos, cuando guardo, entonces veo los cambios y el mensaje «Tarea actualizada».

### HU-07 Mover tarea · RF-TSK-04 · RN2, RN3, RN6

**Como** OWNER o MEMBER **quiero** mover una tarea entre columnas o dentro de una columna **para** reflejar su avance.

- Dada una tarea en TODO, cuando la muevo a una columna de categoría DONE, entonces veo «Una tarea debe pasar por En progreso antes de terminarse» y no se mueve.
- Dada una columna destino con límite WIP 3 y 3 tareas, cuando muevo una tarea a ella, entonces veo «La columna En progreso alcanzó su límite de 3 tareas».
- Dada una tarea en la posición 1 de una columna con 4 tareas, cuando la muevo a otra columna, entonces las tareas restantes quedan en las posiciones 0, 1 y 2.
- Dados dos usuarios que mueven a la vez una tarea al último espacio libre de una columna con límite WIP, cuando ambos confirman, entonces solo uno lo logra y el otro ve el mensaje de límite alcanzado.

### HU-08 Asignar tarea · RF-TSK-05 · RN4

**Como** OWNER o MEMBER **quiero** asignar una tarea a un miembro **para** dejar claro quién es responsable.

- Dado un usuario que no es miembro del proyecto, cuando intento asignarle la tarea, entonces se rechaza.
- Dado un miembro con rol VIEWER, cuando intento asignarle la tarea, entonces veo «Un VIEWER no puede tener tareas asignadas».
- Dado un miembro asignado que sale del proyecto, cuando reviso sus tareas, entonces aparecen como «Sin asignar».

### HU-09 Filtrar y paginar tareas · RF-TSK-06

**Como** miembro **quiero** filtrar las tareas del proyecto **para** encontrar rápido lo que me interesa.

- Dado un filtro por estado IN_PROGRESS, cuando lo aplico, entonces solo veo tareas en ese estado.
- Dado el filtro «vencidas», cuando lo aplico, entonces veo las tareas con fecha pasada que no están en DONE.
- Dadas 45 tareas y un tamaño de página de 20, cuando abro el listado, entonces veo 3 páginas y los filtros se mantienen al cambiar de página.

### HU-10 Configurar límite WIP · RF-BRD-04 · RN2

**Como** OWNER **quiero** fijar un límite WIP en una columna **para** evitar que el equipo acumule trabajo sin terminar.

- Dado un límite de 0 o negativo, cuando guardo, entonces veo «El límite debe ser al menos 1».
- Dada una columna con 5 tareas, cuando fijo un límite de 3, entonces veo «La columna ya tiene 5 tareas; el límite no puede ser menor».
- Dado un límite válido, cuando guardo, entonces el tablero muestra «3 / 5» en el encabezado de la columna.

### HU-11 Archivar proyecto · RF-PRJ-07 · RN8

**Como** OWNER **quiero** archivar un proyecto terminado **para** sacarlo de mi lista sin perder su historial.

- Dado un proyecto archivado, cuando cualquier miembro intenta crear, editar o mover una tarea, entonces se rechaza con «El proyecto está archivado».
- Dado un proyecto archivado, cuando abro mi listado, entonces no aparece, pero sí en la sección «Archivados».
- Dado un proyecto archivado, cuando el OWNER lo restaura, entonces vuelve al listado principal y se puede editar.

### HU-12 Comentar tarea · RF-CMT-01, RF-CMT-02

**Como** OWNER o MEMBER **quiero** comentar una tarea **para** conversar sobre ella con el equipo.

- Dado un comentario vacío, cuando lo envío, entonces no se publica.
- Dado un comentario de otro usuario, cuando soy MEMBER, entonces no veo las opciones de editar ni borrar.
- Dado un comentario válido, cuando lo envío, entonces aparece al final de la lista con mi nombre y la fecha.

### Historias posteriores al MVP

| ID | Historia | Prioridad |
|---|---|:---:|
| HU-13 | Como miembro quiero ver los cambios del tablero en vivo para no tener que recargar. | S |
| HU-14 | Como miembro quiero recibir una notificación cuando me asignan una tarea para enterarme a tiempo. | S |
| HU-15 | Como miembro quiero recibir un correo con mis tareas que vencen mañana para no olvidarlas. | S |
| HU-16 | Como OWNER quiero un resumen del estado del proyecto generado por IA para informar al equipo rápido. | C |
| HU-17 | Como miembro quiero crear tareas escribiendo una frase para ahorrar tiempo. | C |

---

## 7. Requisitos no funcionales

Cada requisito es **medible**: si no se puede comprobar, no es un requisito.

| ID | Característica (ISO 25010) | Requisito | Cómo se verifica |
|---|---|---|---|
| RNF-01 | Eficiencia de desempeño | El tablero con 200 tareas carga en menos de 1 s y las operaciones de mover responden en menos de 300 ms (p95) en local. | Prueba de carga con k6 (fase 10) |
| RNF-02 | Seguridad | Las contraseñas se guardan con BCrypt. Todos los formularios tienen protección CSRF. La sesión expira tras 30 min de inactividad. | Tests de seguridad (fase 8) |
| RNF-03 | Seguridad | Cada operación valida en el servidor que el usuario es miembro del proyecto y tiene el rol necesario. Cambiar un id en la URL no da acceso a datos ajenos. | Tests de autorización (fase 8) |
| RNF-04 | Seguridad | No hay contraseñas, claves ni secretos en el código ni en el historial de Git. | Revisión del repositorio (fase 11) |
| RNF-05 | Fiabilidad | Crear un proyecto y mover una tarea son operaciones atómicas: o se completan enteras o no cambia nada. | Tests de integración (fase 6) |
| RNF-06 | Usabilidad | Los errores de validación se muestran junto al campo correspondiente, en español y con un mensaje que indica cómo corregirlos. | Revisión de las vistas |
| RNF-07 | Usabilidad | La interfaz se usa sin desplazamiento horizontal desde 360 px de ancho. | Prueba manual en el navegador |
| RNF-08 | Accesibilidad | Todos los campos tienen `label`, y el texto cumple un contraste mínimo WCAG AA. | Auditoría con Lighthouse |
| RNF-09 | Mantenibilidad | El dominio no depende de Spring ni de la infraestructura. | Tests de ArchUnit en cada build (fase 4) |
| RNF-10 | Mantenibilidad | Cobertura de tests ≥ 80 % en las capas de dominio y aplicación. | JaCoCo en `./mvnw verify` (fase 8) |
| RNF-11 | Portabilidad | La aplicación corre en Windows con JDK 21 y PostgreSQL, sin Docker, como un único `.jar`. | `java -jar` con perfil prod (fase 11) |
| RNF-12 | Observabilidad | Existe un endpoint de salud y cada línea de log incluye el identificador de traza de la petición. | Actuator y revisión de logs (fase 12) |
| RNF-13 | Compatibilidad | Funciona en las dos últimas versiones de Chrome, Edge y Firefox. | Prueba manual |

---

## 8. Alcance por versiones

### 8.1 MVP — v1.0.0 (fase 11)

Todos los requisitos **Must** de la sección 5 y las historias HU-01 a HU-12. Es la primera versión que podría usar un equipo real.

### 8.2 v1.1 (fases 9–10)

Requisitos **Should** de tiempo real y notificaciones: HU-13, HU-14 y HU-15.

### 8.3 v1.2 (fases 12–13)

Observabilidad y requisitos **Could** de IA: HU-16 y HU-17.

### 8.4 Fuera del alcance (Won't)

- Adjuntar archivos a las tareas.
- Invitar por correo a personas no registradas.
- Varios tableros por proyecto (el modelo lo permite, pero la interfaz muestra uno).
- Subtareas y dependencias entre tareas.
- Aplicación móvil nativa.
- Interfaz en otros idiomas (queda preparada con `messages.properties`).
- Facturación o planes de pago.

---

## 9. Matriz de trazabilidad

Permite responder dos preguntas: «¿qué tests prueban esta regla?» y «¿qué se rompe si cambio esta regla?».

| Historia | Requisitos | Reglas | Fase |
|---|---|---|:---:|
| HU-01 | RF-USR-01 | — | 7 |
| HU-02 | RF-USR-02 | — | 7 |
| HU-03 | RF-PRJ-01 | RN1 | 2–6 |
| HU-04 | RF-PRJ-04, RF-PRJ-05 | RN7 | 7 |
| HU-05 | RF-TSK-01 | RN5, RN6 | 1–2 |
| HU-06 | RF-TSK-02, RF-TSK-07 | RN3, RN5 | 2–6 |
| HU-07 | RF-TSK-04 | RN2, RN3, RN6 | 5–6 |
| HU-08 | RF-TSK-05 | RN4 | 7 |
| HU-09 | RF-TSK-06 | RN5 | 5 |
| HU-10 | RF-BRD-04 | RN2 | 6 |
| HU-11 | RF-PRJ-07 | RN8 | 5 |
| HU-12 | RF-CMT-01, RF-CMT-02 | — | 5–7 |

---

## 10. Glosario

| Término | Definición |
|---|---|
| Tablero | Vista de un proyecto organizada en columnas. |
| Columna | Agrupación ordenada de tareas con una categoría de estado y un límite WIP opcional. |
| Límite WIP | *Work In Progress*: número máximo de tareas que puede tener una columna. |
| Categoría de estado | Estado (TODO, IN_PROGRESS, DONE) que una columna asigna a las tareas que contiene. |
| Tarea vencida | Tarea con fecha de vencimiento pasada que no está en DONE. |
| Archivar | Retirar un proyecto del listado principal dejándolo en solo lectura, sin borrarlo. |
| MVP | *Minimum Viable Product*: la versión más pequeña que ya aporta valor real. |
| MoSCoW | Técnica de priorización: Must, Should, Could, Won't. |
| p95 | Percentil 95: el 95 % de las peticiones responde en ese tiempo o menos. |

---

## 11. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-12-19 | Versión inicial del documento. |
