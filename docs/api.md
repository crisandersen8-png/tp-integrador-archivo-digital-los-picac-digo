# Especificación de la API REST - Archivo Digital

Este documento detalla los endpoints, contratos de intercambio (DTOs) y convenciones de la API REST del sistema **Archivo Digital** (TP Integrador - Diseño de Software UNSAM).

La API constituye el núcleo de servicios del backend monolítico en Spring Boot, dando soporte a los módulos de **Catalogación**, **Digitalización** y **Disponibilización**, consumidos por operadores de la fundación y por el **Bot de Telegram** para la consulta del acervo cultural.

---

## 1. Convenciones Generales

- **URL Base:** `/api/v1`
- **Formato de intercambio:** `application/json; charset=utf-8` en peticiones y respuestas.
- **Desacoplamiento con DTOs:** La capa `controller` utiliza exclusivamente `record`s de Java para requests y responses. No se exponen entidades JPA (`@Entity`) directamente para prevenir bucles de serialización y desacoplar la persistencia del contrato público.
- **Manejo Centralizado de Excepciones:** Gestionado por `@RestControllerAdvice` (`GlobalExceptionHandler`), asegurando respuestas homogéneas de error.

---

## 2. Entornos y Consumidores

| Entorno | URL Base | Descripción |
|---|---|---|
| **Local** | `http://localhost:8080/api/v1` | Entorno de desarrollo con base de datos H2 en memoria. |
| **Producción** | `http://<host>:<puerto>/api/v1` | Entorno productivo con PostgreSQL. |

**Clientes de la API:**
- **Administrador / Archivista:** Altas y consultas de piezas físicas, carga de recursos digitales y administración completa de tags (`GET`, `POST`, `PUT`, `DELETE`).
- **Bot de Telegram:** Adaptador de presentación que consume `DisponibilizacionController` para realizar búsquedas paginadas de piezas físicas para usuarios finales.

### Documentación Interactiva (Swagger UI)
Con la aplicación ejecutándose en local, se puede acceder a la documentación interactiva y probar todos los endpoints desde:
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`

---

## 3. Códigos de Estado HTTP

| Código | Estado | Significado en este dominio |
|---|---|---|
| `200` | OK | Consulta, renombrado de tag o asociación exitosa. |
| `201` | Created | Registro exitoso de una pieza física, digitalización o tag. |
| `204` | No Content | Eliminación exitosa de un tag sin contenido de retorno. |
| `400` | Bad Request | Falla en validaciones de entrada (`@Valid`), datos malformados o parámetros inválidos (ej. URL no HTTP/HTTPS o `fechaDesde > fechaHasta`). |
| `404` | Not Found | Pieza física, digitalización o tag no encontrado por su identificador. |
| `409` | Conflict | Violación de restricciones únicas (ej. `codigoInventario` o nombre de `Tag` duplicado, incluso en concurrencia). |
| `500` | Internal Server Error | Excepción inesperada del servidor. |

---

## 4. Estructura Estándar de Error

Todas las respuestas de error retornan un payload con la siguiente estructura (`Map.of("error", mensaje)` según `AGENTS.md`):

```json
{
  "error": "Pieza fisica con ID 10 no encontrada"
}
```

---

## 5. Resumen de Endpoints

### 5.1. Módulo de Piezas Físicas (Digitalización)
| Método | Endpoint | Descripción | Request DTO | Response DTO | Código |
|---|---|---|---|---|---|
| `POST` | `/api/v1/piezas-fisicas` | Registrar nueva pieza física | `PiezaFisicaCreateRequestDTO` | `PiezaFisicaResponseDTO` | 201 |
| `GET` | `/api/v1/piezas-fisicas/{id}` | Obtener detalle de pieza con sus digitalizaciones y tags | - | `PiezaFisicaDetalleResponseDTO` | 200 |

### 5.2. Módulo de Digitalizaciones
| Método | Endpoint | Descripción | Request DTO | Response DTO | Código |
|---|---|---|---|---|---|
| `POST` | `/api/v1/piezas-fisicas/{piezaId}/digitalizaciones` | Cargar recurso digitalizado a una pieza | `DigitalizacionCreateRequestDTO` | `DigitalizacionResponseDTO` | 201 |
| `POST` | `/api/v1/digitalizaciones/{id}/tags` | Asociar etiqueta/tag a una digitalización | `AsociarTagRequestDTO` | `DigitalizacionResponseDTO` | 200 |

### 5.3. Módulo de Tags (Catalogación Dinámica)
| Método | Endpoint | Descripción | Request DTO | Response DTO | Código |
|---|---|---|---|---|---|
| `GET` | `/api/v1/tags` | Listar todos los tags del sistema | - | `List<TagResponseDTO>` | 200 |
| `POST` | `/api/v1/tags` | Crear nuevo tag en tiempo de ejecución | `TagCreateRequestDTO` | `TagResponseDTO` | 201 |
| `PUT` | `/api/v1/tags/{id}` | Renombrar un tag existente del catálogo | `TagCreateRequestDTO` | `TagResponseDTO` | 200 |
| `DELETE` | `/api/v1/tags/{id}` | Eliminar un tag del catálogo (desasociándolo previamente de sus digitalizaciones) | - | - | 204 |

### 5.4. Módulo de Disponibilización (Búsquedas para Bot de Telegram y Clientes)
| Método | Endpoint | Descripción | Parámetros Query | Response DTO | Código |
|---|---|---|---|---|---|
| `GET` | `/api/v1/piezas-fisicas/buscar` | Buscar piezas físicas paginadas (por término, fechas y tag de sus digitalizaciones) | `?termino=acta&fechaDesde=2026-01-01&fechaHasta=2026-12-31&tag=FOTOGRAFIA&page=0&size=10` | `Page<PiezaFisicaResponseDTO>` | 200 |

---

## 6. Detalle de Contratos y Ejemplos de Intercambio

### 6.1. Registrar Pieza Física

- **Endpoint:** `POST /api/v1/piezas-fisicas`
- **Descripción:** Da de alta un bien cultural en el acervo patrimonial. Si `estado` se omite, toma `EN_DEPOSITO` por defecto.

#### Request Body (`PiezaFisicaCreateRequestDTO`):
```json
{
  "codigoInventario": "INV-2026-0042",
  "nombre": "Acta Fundacional del Instituto",
  "descripcion": "Manuscrito en papel de lino con firmas de miembros fundadores",
  "fechaIngreso": "2026-03-15",
  "tipoMaterial": "Documento Papel",
  "estado": "EN_DEPOSITO"
}
```

#### Response Body (`201 Created` - `PiezaFisicaResponseDTO`):
```json
{
  "id": 1,
  "codigoInventario": "INV-2026-0042",
  "nombre": "Acta Fundacional del Instituto",
  "descripcion": "Manuscrito en papel de lino con firmas de miembros fundadores",
  "fechaIngreso": "2026-03-15",
  "tipoMaterial": "Documento Papel",
  "estado": "EN_DEPOSITO",
  "cantidadDigitalizaciones": 0
}
```

---

### 6.2. Consultar Pieza Física con Digitalizaciones (Detalle Completo)

- **Endpoint:** `GET /api/v1/piezas-fisicas/1`
- **Descripción:** Retorna la información de la pieza física junto al listado de sus digitalizaciones y tags asociados.

#### Response Body (`200 OK` - `PiezaFisicaDetalleResponseDTO`):
```json
{
  "id": 1,
  "codigoInventario": "INV-2026-0042",
  "nombre": "Acta Fundacional del Instituto",
  "descripcion": "Manuscrito en papel de lino con firmas de miembros fundadores",
  "fechaIngreso": "2026-03-15",
  "tipoMaterial": "Documento Papel",
  "estado": "EN_DEPOSITO",
  "digitalizaciones": [
    {
      "id": 10,
      "piezaFisicaId": 1,
      "urlRecurso": "https://storage.archivo-digital.org/fondos/inv-0042-scan-hi.pdf",
      "descripcion": "Escaneo color alta resolución 600 DPI",
      "fechaDigitalizacion": "2026-04-01T14:30:00",
      "tags": [
        { "id": 1, "nombre": "MANUSCRITO" },
        { "id": 2, "nombre": "SIGLO_XX" },
        { "id": 3, "nombre": "ACTA" }
      ]
    }
  ]
}
```

---

### 6.3. Cargar Digitalización a una Pieza Física

- **Endpoint:** `POST /api/v1/piezas-fisicas/1/digitalizaciones`
- **Descripción:** Vincula un nuevo archivo digital (URL HTTP o HTTPS válida) a la pieza física indicada en la ruta. La fecha de digitalización se asigna automáticamente.

#### Request Body (`DigitalizacionCreateRequestDTO`):
```json
{
  "urlRecurso": "https://storage.archivo-digital.org/fondos/inv-0042-fotografia.jpg",
  "descripcion": "Toma fotográfica de dorso del documento"
}
```

#### Response Body (`201 Created` - `DigitalizacionResponseDTO`):
```json
{
  "id": 11,
  "piezaFisicaId": 1,
  "urlRecurso": "https://storage.archivo-digital.org/fondos/inv-0042-fotografia.jpg",
  "descripcion": "Toma fotográfica de dorso del documento",
  "fechaDigitalizacion": "2026-04-02T10:15:00",
  "tags": []
}
```

---

### 6.4. Administrar Tags Dinámicos (`POST`, `GET`, `PUT`, `DELETE`)

#### Crear Tag (`POST /api/v1/tags`)
Request (`TagCreateRequestDTO`):
```json
{
  "nombre": "RESTAURADO"
}
```
Response (`201 Created` - `TagResponseDTO`):
```json
{
  "id": 7,
  "nombre": "RESTAURADO"
}
```

#### Renombrar Tag (`PUT /api/v1/tags/7`)
Request (`TagCreateRequestDTO`):
```json
{
  "nombre": "RESTAURADO_2026"
}
```
Response (`200 OK` - `TagResponseDTO`):
```json
{
  "id": 7,
  "nombre": "RESTAURADO_2026"
}
```

#### Eliminar Tag (`DELETE /api/v1/tags/7`)
- Desasocia el tag de todas las digitalizaciones que lo referencien antes de eliminarlo para preservar integridad referencial en `digitalizacion_tag`.
- Response: **`204 No Content`** (sin cuerpo).

---

### 6.5. Asociar Tag a una Digitalización

- **Endpoint:** `POST /api/v1/digitalizaciones/11/tags`
- **Descripción:** Asocia un tag existente a la digitalización especificada.

#### Request Body (`AsociarTagRequestDTO`):
```json
{
  "tagId": 7
}
```

#### Response Body (`200 OK` - `DigitalizacionResponseDTO`):
```json
{
  "id": 11,
  "piezaFisicaId": 1,
  "urlRecurso": "https://storage.archivo-digital.org/fondos/inv-0042-fotografia.jpg",
  "descripcion": "Toma fotográfica de dorso del documento",
  "fechaDigitalizacion": "2026-04-02T10:15:00",
  "tags": [
    { "id": 7, "nombre": "RESTAURADO_2026" }
  ]
}
```

---

### 6.6. Búsqueda Avanzada Paginada de Piezas Físicas (Consumo Bot de Telegram y Clientes)

- **Endpoint:** `GET /api/v1/piezas-fisicas/buscar?termino=acta&tag=FOTOGRAFIA&page=0&size=10`
- **Descripción:** Permite buscar piezas físicas combinando filtros opcionales por término libre (nombre, descripción o código de inventario), rango de fecha de ingreso (`fechaDesde`, `fechaHasta`) y nombre de etiqueta (`tag`) asociada a sus digitalizaciones, retornando una respuesta paginada apta para gran volumen de datos.

#### Response Body (`200 OK` - `Page<PiezaFisicaResponseDTO>`):
```json
{
  "content": [
    {
      "id": 1,
      "codigoInventario": "INV-2026-0042",
      "nombre": "Acta Fundacional del Instituto",
      "descripcion": "Manuscrito en papel de lino con firmas de miembros fundadores",
      "fechaIngreso": "2026-03-15",
      "tipoMaterial": "Documento Papel",
      "estado": "EN_DEPOSITO",
      "cantidadDigitalizaciones": 2
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10
  },
  "totalElements": 1,
  "totalPages": 1,
  "last": true
}
```
