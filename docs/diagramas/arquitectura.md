# Diagramas de Arquitectura

Este documento describe la vista de arquitectura del sistema **Archivo Digital** (TP Integrador - Diseño de Software UNSAM), reflejando una solución basada en una arquitectura monolítica en capas con Spring Boot, servicios REST de backend y un Bot de Telegram como adaptador de presentación.

---

## 1. Vista de Capas del Sistema (Patrones de Fowler)

El backend sigue una arquitectura limpia en capas desacopladas dentro del monolito:

```mermaid
flowchart TD
    Client["Cliente HTTP (Swagger / Postman)"] --> Controller["Capa Controller (@RestController)"]
    Bot["Bot de Telegram (Patrón Adapter)"] --> Controller
    Controller --> DTO["Capa DTO (Request/Response Records)"]
    Controller --> Service["Capa Service (Lógica Transaccional de Aplicación)"]
    Service --> Model["Capa Model (@Entity - Entidades de Dominio Rico)"]
    Service --> Repository["Capa Repository (Spring Data JPA + Specifications)"]
    Repository --> DB[("Base de Datos - H2 in-memory / PostgreSQL")]
```

---

## 2. Vista C4 — Nivel 1: Contexto del Sistema

Describe las interacciones entre los actores y el sistema monolítico de Archivo Digital.

```mermaid
flowchart TD
    subgraph Actores["Actores"]
        Usuario["Usuario Consultor / Telegram"]
        Admin["Administrador / Archivista<br/>(Gestiona Piezas, Digitalizaciones y Tags)"]
    end

    subgraph Frontera["Frontera del Sistema"]
        Sistema["Sistema Archivo Digital<br/>[Monolito Spring Boot]<br/>Gestiona piezas, digitalizaciones, tags y búsquedas paginadas."]
    end

    subgraph Externos["Sistemas Externos"]
        TelegramAPI["Telegram Bot API"]
    end

    Usuario -->|Envía comandos /buscar| TelegramAPI
    TelegramAPI <-->|Long Polling / SendMessage| Sistema
    Admin -->|Administra piezas y tags vía REST| Sistema
```

---

## 3. Vista C4 — Nivel 2: Contenedores

Detalla los componentes ejecutables dentro del monolito.

```mermaid
flowchart LR
    Admin["Administrador"] -->|HTTP / JSON| Monolith["Aplicación Monolítica Spring Boot<br/>[Java 21 / Spring Boot]<br/>- API REST (/api/v1)<br/>- Módulo Bot de Telegram (Adapter)"]
    Telegram["Telegram Bot API"] <-->|HTTPS / Long Polling| Monolith
    Monolith -->|JPA / JDBC| DB[("Base de Datos Relacional<br/>[H2 / PostgreSQL]")]
```

---

## 4. Decisiones Arquitectónicas Principales

- **Monolito Único en Capas:** Se optó por una arquitectura monolítica unificada (sin microservicios ni frontend web complejo) para cumplir de forma eficiente y mantenible con el alcance del TP.
- **Desacoplamiento mediante DTOs (`record`):** Los controladores utilizan DTOs inmutables para evitar exponer entidades de base de datos (`@Entity`), previniendo bucles infinitos de serialización JSON.
- **Bot de Telegram como Adaptador:** El módulo `bot/` invoca a `DisponibilizacionController` dentro del mismo monolito para respetar estrictamente las fronteras entre capas.
- **Flexibilidad en Base de Datos:** Uso de H2 en memoria (`local`) para desarrollo ágil y pruebas, con soporte transparente para PostgreSQL (`postgres` / `prod`) mediante JPA/Hibernate.
