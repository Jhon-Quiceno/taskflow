# TaskFlow

Gestor de proyectos colaborativo con tableros Kanban: crea proyectos, organiza tareas en columnas, muévelas según su avance y controla quién puede ver o modificar cada proyecto.

Proyecto de aprendizaje que recorre el ciclo de vida completo del software, desde los requisitos hasta la entrega, con arquitectura hexagonal.

## Stack

- Java 21
- Spring Boot 4.2 (Spring MVC, Validation)
- Thymeleaf
- Maven
- PostgreSQL *(desde la fase 5)*

## Requisitos previos

- JDK 21
- Git

No hace falta instalar Maven: el proyecto incluye el Maven Wrapper (`mvnw`).

## Cómo ejecutarlo

```powershell
git clone https://github.com/Jhon-Quiceno/taskflow.git
cd taskflow
.\mvnw spring-boot:run
```

Abrir <http://localhost:8080>.

Para ejecutar los tests:

```powershell
.\mvnw test
```

## Documentación

- [Especificación de requerimientos](docs/requisitos.md)

## Estado

En desarrollo — fase 0: configuración inicial y análisis de requerimientos.
