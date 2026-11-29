# Estrategia y Plan de Pruebas

Este documento describe los lineamientos, estructura y cobertura real de pruebas del proyecto **Archivo Digital**, siguiendo las convenciones de testing establecidas en [`AGENTS.md`](../AGENTS.md).

---

## 1. Estrategia de Testing

El proyecto adopta una **pirámide de pruebas** equilibrada con **74 tests automatizados** (todos pasando en CI y en local):

1. **Pruebas Unitarias de Dominio (`model/` y `TelegramMessageFormatterTest`):**
   - Utilizan **JUnit 5 puro**, sin levantar contexto de Spring ni base de datos.
   - Validan las invariantes de negocio propias de cada entidad (`PiezaFisica`, `Digitalizacion`, `Tag`) y el formateo de mensajes del bot.
2. **Pruebas Unitarias de Servicios y Bot (`service/` y `bot/`):**
   - Utilizan **JUnit 5 + Mockito** (`@ExtendWith(MockitoExtension.class)`), **sin levantar contexto de Spring**.
   - Aíslan las dependencias externas mediante `@Mock` (repositorios, `DisponibilizacionController`, `TelegramClient`) para probar la orquestación, el manejo de excepciones y el mapeo a DTOs en milisegundos.
3. **Pruebas de Integración de Persistencia (`repository/`):**
   - Utilizan **`@DataJpaTest`** con base **H2 real en memoria**.
   - Verifican mapeos `@Entity`, relaciones `1:N` y `N:M`, métodos derivados `IgnoreCase`, consultas dinámicas con `PiezaFisicaSpecifications`, `DISTINCT` ante múltiples digitalizaciones y paginación real en SQL.
4. **Smoke Test de Aplicación (`ArchivoDigitalApplicationTests`):**
   - Test mínimo con `@SpringBootTest` (`contextLoads()`) para validar que el contexto completo de Spring Boot arranca y conecta sus beans y datasource sin errores.

---

## 2. Convenciones de Código de Pruebas

- **Lenguaje:** Nombres de clases, métodos, variables y mensajes en **español**, sin tildes ni `ñ` (ver `AGENTS.md`).
- **Estructura Dado-Cuando-Entonces (Given-When-Then):** Cada test está segmentado con comentarios explícitos:
  ```java
  @Test
  void crearTagNombreDuplicadoLanzaTagDuplicadoException() {
      // Dado
      TagCreateRequestDTO request = new TagCreateRequestDTO("RESTAURADO");
      when(tagRepository.existsByNombreIgnoreCase("RESTAURADO")).thenReturn(true);

      // Cuando / Entonces
      assertThrows(TagDuplicadoException.class, () -> catalogacionService.crearTag(request));
      verify(tagRepository, never()).save(any(Tag.class));
  }
  ```

---

## 3. Matriz de Cobertura Real de Pruebas (`74 tests`)

| ID | Tipo / Tecnología | Clase de Test | Cant. | Escenarios Principales Cubiertos | Estado |
|---|---|---|---|---|---|
| TC-01 | Smoke (`@SpringBootTest`) | `ArchivoDigitalApplicationTests` | 1 | Arranque completo del contexto Spring Boot con perfil `local` (H2). | Aprobado |
| TC-02 | Unitario (JUnit 5) | `model.PiezaFisicaTest` | 5 | Estado por defecto `EN_DEPOSITO`, validación de nombre obligatorio, alta/baja bidireccional de digitalizaciones y protección frente a digitalizaciones de otra pieza. | Aprobado |
| TC-03 | Unitario (JUnit 5) | `model.DigitalizacionTest` | 5 | Validación de URLs HTTP/HTTPS válidas, rechazo de URL vacía o malformada, asociación/desasociación bidireccional e idempotente de `Tag`. | Aprobado |
| TC-04 | Unitario (JUnit 5) | `model.TagTest` | 2 | Validación de nombre obligatorio en `Tag` (válido, nulo y en blanco). | Aprobado |
| TC-05 | Persistencia (`@DataJpaTest` + H2) | `repository.PiezaFisicaRepositoryTest` | 4 | `buscarAvanzado` con todos los filtros `null`, filtro solo por `tag` sin duplicar piezas con múltiples digitalizaciones (`DISTINCT`), combinación término + fechas + tag, y paginación (`PageRequest`). | Aprobado |
| TC-06 | Persistencia (`@DataJpaTest` + H2) | `repository.DigitalizacionRepositoryTest` | 1 | `findByPiezaFisicaId` devolviendo las digitalizaciones asociadas a una pieza. | Aprobado |
| TC-07 | Persistencia (`@DataJpaTest` + H2) | `repository.TagRepositoryTest` | 1 | `findByNombreIgnoreCase` y `existsByNombreIgnoreCase` ignorando mayúsculas y minúsculas. | Aprobado |
| TC-08 | Unitario (Mockito) | `service.PiezaFisicaServiceTest` | 8 | Alta de pieza válida, rechazo por `codigoInventario` duplicado (`409`), rechazo por datos inválidos, consulta de detalle por ID existente/inexistente (`404`), alta de digitalización válida, pieza inexistente y URL inválida. | Aprobado |
| TC-09 | Unitario (Mockito) | `service.CatalogacionServiceTest` | 12 | Listado de tags, creación válida/duplicada/en blanco, renombrado (`PUT`) válido/duplicado/mismo nombre/inexistente/en blanco, eliminación (`DELETE`) desasociando digitalizaciones previamente, y asociación a digitalización existente/inexistente. | Aprobado |
| TC-10 | Unitario (Mockito) | `service.DisponibilizacionServiceTest` | 6 | Búsqueda con todos los filtros, todos `null`, rango de un solo día (`fechaDesde == fechaHasta`), solo `fechaDesde`, rango inválido (`fechaDesde > fechaHasta`) y mapeo de `cantidadDigitalizaciones`. | Aprobado |
| TC-11 | Unitario (Mockito) | `bot.TelegramBotServiceTest` | 5 | Lectura de token, consumo de `Update`, envío de `SendMessage`, mensajes ignorados/vacíos y captura segura de `TelegramApiException`. | Aprobado |
| TC-12 | Unitario (Mockito) | `bot.TelegramCommandDispatcherTest` | 13 | Parseo de `/start`, `/ayuda`, `/buscar` (término, `tag:`, `p:` en base 1 → base 0), delegación en `DisponibilizacionController`, menciones en grupos (`@bot` propio vs otro bot), página `< 1`, comandos desconocidos y manejo de errores. | Aprobado |
| TC-13 | Unitario (JUnit 5) | `bot.TelegramMessageFormatterTest` | 11 | Formateo de bienvenida, ayuda, uso de `/buscar`, resultados vacíos, navegación anterior/siguiente, truncado de descripción (> 100 chars), página fuera de rango y límite de 4096 caracteres de Telegram. | Aprobado |

---

## 4. Comandos de Ejecución

### Ejecutar todas las pruebas del proyecto (74 tests)
```bash
./mvnw test
```

### Ejecutar una clase de test específica
```bash
./mvnw test -Dtest=PiezaFisicaServiceTest
```

### Ejecutar un método de prueba individual
```bash
# En Linux / macOS
./mvnw test -Dtest=PiezaFisicaRepositoryTest#buscarAvanzadoRespetaPaginacion

# En Windows PowerShell (entre comillas por el carácter #)
.\mvnw.cmd test "-Dtest=PiezaFisicaRepositoryTest#buscarAvanzadoRespetaPaginacion"
```

### Ejecutar con un perfil específico
```bash
./mvnw test -Dspring.profiles.active=local
```

---

## 5. Integración Continua y Calidad

En cada push/pull request sobre `main`, el pipeline de CI (`.github/workflows/test.yml`) ejecuta:
1. Compilación del código con JDK 21.
2. Ejecución completa de la suite de pruebas (`mvn test`).
3. Verificaciones de calidad estática de código:
   - Checkstyle (`mvn checkstyle:check`)
   - PMD (`mvn pmd:check`)
   - SpotBugs (`mvn spotbugs:check`)
