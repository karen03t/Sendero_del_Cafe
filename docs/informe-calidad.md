# Informe de calidad — Sendero del Café

**Proyecto:** aplicación móvil de turismo para el Eje Cafetero
**Asignatura:** Proyecto de Desarrollo de Software
**Responsable:** Samuel David López Sarabia — Calidad e Integración
**Corte:** 27/11/2026 · rama `develop` · commit `39b502f` · CI `46065361816` en verde
**Alcance:** backend (API REST). El cliente móvil aún no existe.

---

## 1. Criterios de aceptación verificados

| Métrica | Valor |
|---|---|
| CA identificados en los artefactos del proyecto | **7** |
| CA verificados | **7** |
| CA sin verificar | **0** |
| CA referenciados pero no definidos | **CA-04** |

| CA | Requisito | Criterio | Estado |
|---|---|---|---|
| CA-01 | RF-01 | Registro de turista exitoso (201 + sesión) | Verificado |
| CA-02 | RF-01 | Inicio de sesión y rechazo por validación del registro | Verificado en sus dos lecturas documentales (ver nota) |
| CA-03 | RF-06 | Inactivar una ruta no la borra; se puede recuperar | Verificado |
| CA-05 | RF-05 | Crear lugar con operador autenticado | Verificado |
| CA-06 | RF-05 | Editar lugar existente | Verificado |
| CA-07 | RF-05 | Solo el operador administra lugares | Verificado |
| CA-08 | RF-05 | Inactivar lugar (baja lógica) | Verificado |

**Nota sobre CA-02:** la matriz original de SCRUM-17 etiqueta CA-02 como inicio de sesión, mientras que el contrato final lo usa para el mínimo de intereses. Se verificaron **ambas lecturas**: login válido (CP-09, CP-10), login inválido (CP-11) y registro sin intereses (CP-04). Producto debe unificar la numeración.

**CA-04 no existe en ninguna fuente del proyecto.** La numeración salta de CA-03 a CA-05; o se perdió al pasar el backlog a Jira o nunca se definió. Es el único criterio que no se puede verificar porque no hay enunciado.

**RF sin CA numerados:** RF-02, RF-03 y RF-04 no tienen criterios de aceptación numerados en Jira ni en los documentos. Su cobertura se demuestra con casos de prueba y reglas de negocio (sección 6), no con CA. Es una deuda de documentación de Producto, no un fallo del software.

---

## 2. Matriz de pruebas

| Documento | Contenido | Ubicación |
|---|---|---|
| Matriz consolidada del corte | 32 CP con resultado y evidencia | `docs/matriz-pruebas-consolidada.md` |
| Matriz RF-01 (SCRUM-17) | 19 casos de registro y login, versión 2.0 | Adjunta en [SCRUM-17](https://sendero-cafe.atlassian.net/browse/SCRUM-17) |
| Matriz RF-05 y RF-02 (SCRUM-22) | CP-05 a CP-18 | `docs/matriz-cp-rf05-rf02.md` |
| Contrato RF-03 / RF-04 / RF-06 | Endpoints y reglas | `docs/contrato-rf03-rf04-rf06.md` |

La matriz consolidada reemplaza a las anteriores para este corte: incluye RF-01, RF-02, RF-03, RF-04, RF-05 y RF-06 con el resultado real de cada caso.

**Enlaces directos**

- Repositorio: <https://github.com/karen03t/Sendero_del_Cafe>
- Matriz consolidada: <https://github.com/karen03t/Sendero_del_Cafe/blob/develop/docs/matriz-pruebas-consolidada.md>
- Reportes Newman: `docs/evidencia/newman-rf01.json`, `newman-rf05.json`, `newman-rf03.json`
- Integración continua: <https://github.com/karen03t/Sendero_del_Cafe/actions/runs/46065361816>

---

## 3. Evidencia por criterio de aceptación

| CA | Evidencia ejecutada | Archivo / enlace | Resultado |
|---|---|---|---|
| CA-01 | `01 · CP-01 Registro válido` → 201 con `id` y `tokenSesion` | `docs/evidencia/newman-rf01.json` | PASS |
| CA-01 | `02 · CP-02 Correo duplicado` → 409 `CORREO_DUPLICADO` | `docs/evidencia/newman-rf01.json` | PASS |
| CA-01 | `03 · CP-03 Sin correo` → 400 `CORREO_OBLIGATORIO` | `docs/evidencia/newman-rf01.json` | PASS |
| CA-02 (intereses) | `04 · CA-02 Sin intereses` → 400 `SIN_INTERESES` | `docs/evidencia/newman-rf01.json` | PASS |
| CA-02 (login) | `01 · Login de operador`, `05 · Login turista` → 200 con token | `newman-rf05.json`, `newman-rf03.json` | PASS |
| CA-02 (login) | `13 · Login con credenciales inválidas` → 401 | `docs/evidencia/newman-rf05.json` | PASS |
| CA-03 | `10`–`13`: inactivar, verificar que no aparece, listar inactivas, recuperar | `docs/evidencia/newman-rf03.json` + `RutaFlowTest.inactivarOcultaYRecuperarDevuelve` | PASS |
| CA-05 | `02 · CA-05 Crear lugar` → 201, `estado=ACTIVO` | `docs/evidencia/newman-rf05.json` + `LugarFlowTest` | PASS |
| CA-06 | `07 · CA-06 Editar lugar` → 200, nombre actualizado | `docs/evidencia/newman-rf05.json` + `LugarFlowTest` | PASS |
| CA-07 | `11 · Crear como turista` → 403; `10 · Crear sin token` → 401/403 | `docs/evidencia/newman-rf05.json` + `LugarFlowTest` | PASS |
| CA-08 | `08 · CA-08 Inactivar lugar` → 200 `LUGAR_INACTIVADO` | `docs/evidencia/newman-rf05.json` + `LugarFlowTest` | PASS |

**Capturas:** los reportes Newman en JSON guardan, por request, código HTTP, cuerpo, tiempo y el detalle de cada aserción. Se pueden abrir con el visor de reportes de Newman o revisar directamente en el repositorio. La ejecución completa también queda registrada en GitHub Actions (run `46065361816`).

---

## 4. Total de casos de prueba

| Nivel | Casos | Ejecutados | Pasaron | Fallaron | Sin ejecutar |
|---|---|---|---|---|---|
| Casos funcionales (CP) | 32 | 32 | 32 | 0 | 0 |
| Pruebas técnicas JUnit | 23 | 23 | 23 | 0 | 0 |
| **Total** | **55** | **55** | **55** | **0** | **0** |

**Desglose JUnit:** `TokenServiceTest` 4, `LimiteIntentosTest` 2, `LugarFlowTest` 6, `RutaFlowTest` 7, `GrafoRutasTest` 2, `RetencionServiceTest` 2.

**Newman:** 41 requests y 72 aserciones, con 0 fallos (RF-01: 9/22; RF-05: 15/33; RF-03: 17/17).

**Tasa de éxito:** 100 % de los casos ejecutados. No hubo casos fallidos en este corte.

---

## 5. Defectos

### Cerrados

| ID | Defecto | Severidad | Corrección |
|---|---|---|---|
| DEF-01 | Migración V2 duplicada en la rama de Backend (`Found more than one migration with version 2`) | Bloqueante | Se eliminó la V2 propia y se trajo `develop` |
| DEF-02 | V1 modificada en la rama de Backend → `Migration checksum mismatch` | Bloqueante | Se restauró la V1 idéntica a `develop` |
| DEF-03 | CHECK de auditoría con valores `CREACION/EDICION/INACTIVACION`; el servicio enviaba `CREAR/EDITAR/INACTIVAR` → 409 falso al crear un lugar | Crítico | CHECK y servicio alineados; `DataIntegrityViolationException` mapeada a `CONFLICTO_DATOS` |
| DEF-04 | Registro público de operadores abierto (`permitAll`) | Crítico (seguridad) | `denyAll`; verificado 403 |
| DEF-05 | Secretos hardcodeados en `application.yml` de la rama de Backend | Crítico | Reemplazados por `${DB_PASS}` y `${JWT_SECRET}` sin valor por defecto |
| DEF-06 | Filtros `LIKE '%texto%'` inutilizaban los índices (1.715 filas recorridas) | Medio (rendimiento) | Igualdad exacta; 402 filas con 2.000 registros |
| DEF-07 | Orden de auditoría no determinista cuando dos acciones caían en el mismo segundo | Bajo | `ORDER BY fecha DESC, id DESC` |
| DEF-08 | Reordenar paradas violaba `uq_ruta_orden` (`Duplicate entry`) | Alto | `clear() + saveAndFlush()` antes de reinsertar |
| DEF-09 | CI fallaba en Gitleaks por checkout superficial (`OBJECT_NOT_FOUND`) | Medio | `fetch-depth: 0` |
| DEF-10 | `PageImpl` serializado directamente: JSON sin garantía de estabilidad | Bajo | DTO `PaginaResponse` con claves estables |
| DEF-11 | Filtro de límite de intentos registrado antes del JWT → `BeanCurrentlyInCreation` | Alto | `addFilterAfter` contra el filtro JWT |
| DEF-12 | Sin CORS ni cabeceras de seguridad | Medio | Orígenes configurables, `DENY` y `nosniff` |
| DEF-13 | `LoginService` escribía un diagnóstico con datos del login en el log | Bajo | Eliminado |
| DEF-14 | Se aceptaban municipios fuera del Eje Cafetero | Alto (requisito) | Cobertura de 53 municipios y `400 MUNICIPIO_FUERA_COBERTURA` |
| DEF-15 | Newman RF-05 fallaba por headers `Authorization` ausentes y comparación de categoría con mayúsculas | Bajo | Headers en todas las requests y comparación case-insensitive |
| DEF-16 | `RutaFlowTest` no compilaba por `ResponseEntity<Map<String,String>>` | Bajo | Tipo corregido a `Map<String,Object>` |

**Cerrados: 16.**

### Abiertos

| ID | Defecto | Severidad | Estado | Plan |
|---|---|---|---|---|
| DEF-17 | `JWT_SECRET` real en el commit histórico `b843a62` de una rama pública | Crítico (seguridad) | **Abierto, mitigado** | El árbol actual usa `${JWT_SECRET}`; Gitleaks tiene una excepción puntual documentada. Falta **rotar el secreto** en el entorno de despliegue. No se reescribe el historial sin acuerdo del equipo |

**Abiertos: 1.**

### Hallazgos que no son defectos de código

| Hallazgo | Tipo | Acción |
|---|---|---|
| CA-04 no definido | Documentación | Producto debe definirlo o renumerar |
| RF-02, RF-03 y RF-04 sin CA numerados | Documentación | Formalizarlos antes de la entrega final |
| RN-02 (no almacenar la ubicación) solo verificada por revisión de código | Cobertura | Añadir prueba que inspeccione la base |
| RF-04 sin cliente offline | Alcance | Fase del cliente móvil (SCRUM-9, 32, 33) |
| Límite de intentos en memoria por instancia | Riesgo | Redis cuando haya réplicas |
| Tarifas y horarios en rutas | Deuda | SCRUM-39, fuera de alcance |

---

## 6. Trazabilidad RF → RN → CA → prueba

| RF | Reglas | CA | CP | Pruebas |
|---|---|---|---|---|
| RF-01 Registro y login | RN-06, RN-08, RNF-02 | CA-01, CA-02 | CP-01 a CP-11 | `PDSW-RF01` (9 requests), `TokenServiceTest` |
| RF-02 Explorar lugares | RN-01, RN-08, SCRUM-25 | Sin CA numerados | CP-19 a CP-25 | `PDSW-RF05` (03–06b), `LugarFlowTest` |
| RF-03 Generar rutas | RN-01, RN-02 | Sin CA numerados | CP-26 a CP-30 | `PDSW-RF03` (06–09, 15), `RutaFlowTest`, `GrafoRutasTest` |
| RF-04 Sincronización | RN-04 | Sin CA numerados | CP-32 | `PDSW-RF03` (14), `RutaFlowTest.sincronizar...` |
| RF-05 Módulo operador | RN-07, RN-08, D-04 | CA-05 a CA-08 | CP-12 a CP-18 | `PDSW-RF05` (02, 07–12), `LugarFlowTest` |
| RF-06 Inactivar/recuperar | RN-01 | CA-03 | CP-31 | `PDSW-RF03` (10–13), `RutaFlowTest` |

| Regla | Qué exige | Dónde se verifica |
|---|---|---|
| RN-01 | Solo lugares activos en listados y rutas nuevas | CP-24, CP-25, CP-30; `LugarFlowTest`, `RutaFlowTest` |
| RN-02 | No almacenar la ubicación del turista | Revisión de código; sin prueba automatizada |
| RN-04 | Consulta sin conexión en el cliente | CP-32 cubre el delta del servidor; cliente pendiente |
| RN-06 | Correo único y mínimo un interés | CP-02, CP-04, CP-06 |
| RN-07 | Solo el operador administra; el turista recibe 403 | CP-15, CP-16, CP-18, CP-29 |
| RN-08 | Validaciones de datos y contraseña | CP-03, CP-06, CP-07, CP-08 |
| D-04 | Auditoría transaccional de cada mutación | CP-17 |

---

## Conclusión

El backend del corte queda con **7/7 CA verificados**, **55/55 casos ejecutados en verde** y **0 fallos**. El único defecto abierto es la rotación del `JWT_SECRET` histórico, que no afecta al código actual pero sí al despliegue. Las brechas restantes son de documentación (CA-04 y CA de RF-02/03/04) y de alcance (cliente móvil para RF-04), no de funcionamiento del backend.
