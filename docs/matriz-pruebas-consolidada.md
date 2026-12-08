# Matriz de pruebas consolidada — Sendero del Café

**Corte:** 27/11/2026 · rama `develop`
**Responsable:** Samuel David López Sarabia — Calidad e Integración
**Ejecución:** backend local `:8081`, base limpia `turismo_calidad`, JVM 21, MySQL 8.4.

## Artefactos de evidencia

| Artefacto | Ubicación |
|---|---|
| Colección RF-01 | `postman/PDSW-RF01.postman_collection.json` |
| Colección RF-05 | `postman/PDSW-RF05.postman_collection.json` |
| Colección RF-03 | `postman/PDSW-RF03.postman_collection.json` |
| Reporte Newman RF-01 | `docs/evidencia/newman-rf01.json` (9 requests / 22 aserciones) |
| Reporte Newman RF-05 | `docs/evidencia/newman-rf05.json` (15 requests / 33 aserciones) |
| Reporte Newman RF-03 | `docs/evidencia/newman-rf03.json` (17 requests / 17 aserciones) |
| Resumen JUnit | `docs/evidencia/junit-resumen.txt` (23 pruebas) |
| Integración continua | run `46065361816` en GitHub Actions, conclusión `success` |

## Matriz de casos funcionales

| CP | RF | CA / RN | Caso | Prueba ejecutada | Resultado |
|---|---|---|---|---|---|
| CP-01 | RF-01 | CA-01 | Registro válido devuelve 201 y token | Newman RF-01 · `01 · CP-01 Registro válido` | PASS |
| CP-02 | RF-01 | RN-06 | Correo ya registrado devuelve 409 | Newman RF-01 · `02 · CP-02 Correo duplicado` | PASS |
| CP-03 | RF-01 | CA-01 | Petición sin correo devuelve 400 | Newman RF-01 · `03 · CP-03 Sin correo` | PASS |
| CP-04 | RF-01 | CA-02 (mínimo de intereses) | Registro sin intereses devuelve 400 `SIN_INTERESES` | Newman RF-01 · `04 · CA-02 Sin intereses` | PASS |
| CP-05 | RF-01 | RNF-02 | Sin consentimiento Ley 1581 devuelve 400 | Newman RF-01 · `05 · RNF-02 Sin consentimiento` | PASS |
| CP-06 | RF-01 | RN-06 | Interés inexistente devuelve 400 | Newman RF-01 · `06 · Interés inexistente` | PASS |
| CP-07 | RF-01 | RN-08 | Contraseña corta devuelve 400 `PASSWORD_MINIMO` | Newman RF-01 · `07 · Contraseña corta` | PASS |
| CP-08 | RF-01 | RNF-02 | OAuth sin `idTokenExterno` devuelve 400 | Newman RF-01 · `08 · OAuth sin idTokenExterno` | PASS |
| CP-09 | RF-01 | CA-02 (login) | Login válido de turista devuelve 200 y token | Newman RF-03 · `05 · Login turista` | PASS |
| CP-10 | RF-01 | CA-02 (login) | Login de operador devuelve 200 y token | Newman RF-05 · `01 · Login de operador` | PASS |
| CP-11 | RF-01 | CA-02 (login) | Credenciales inválidas devuelven 401 | Newman RF-05 · `13 · Login con credenciales inválidas` | PASS |
| CP-12 | RF-05 | CA-05 | Crear lugar con operador devuelve 201, `ACTIVO` e `id` | Newman RF-05 · `02 · CA-05 Crear lugar` + `LugarFlowTest.flujoCompleto...` | PASS |
| CP-13 | RF-05 | CA-06 | Editar lugar devuelve 200 con nombre actualizado | Newman RF-05 · `07 · CA-06 Editar lugar` + `LugarFlowTest.flujoCompleto...` | PASS |
| CP-14 | RF-05 | CA-08 | Inactivar lugar devuelve 200 `LUGAR_INACTIVADO` | Newman RF-05 · `08 · CA-08 Inactivar lugar` + `LugarFlowTest.flujoCompleto...` | PASS |
| CP-15 | RF-05 | CA-07 / RN-07 | Turista no puede crear lugar: 403 | Newman RF-05 · `11 · Crear como turista` + `LugarFlowTest.unTuristaNoPuedeAdministrarLugares` | PASS |
| CP-16 | RF-05 | RN-07 | Sin token no se administra: 401/403 | Newman RF-05 · `10 · Crear sin token` + `LugarFlowTest.sinTokenNoSePuedeAdministrarLugares` | PASS |
| CP-17 | RF-05 | D-04 | Auditoría registra `INACTIVAR, EDITAR, CREAR` | Newman RF-05 · `09 · Auditoría` + `LugarFlowTest.flujoCompleto...` | PASS |
| CP-18 | RF-05 | RN-07 | Registro público de operadores bloqueado: 403 | Newman RF-05 · `12 · Registro público de operador` + `LugarFlowTest.elRegistroPublicoDeOperadoresEstaBloqueado` | PASS |
| CP-19 | RF-02 | RF-02 | Listar lugares activos incluye el creado | Newman RF-05 · `03 · Listar lugares activos` + `LugarFlowTest.filtrar` | PASS |
| CP-20 | RF-02 | RF-02 | Detalle de lugar activo devuelve el mismo `id` | Newman RF-05 · `04 · Consultar detalle` | PASS |
| CP-21 | RF-02 | RF-02 | Filtrar por categoría devuelve solo esa categoría | Newman RF-05 · `05 · Filtrar por categoría` | PASS |
| CP-22 | RF-02 | RF-02 | Filtrar por municipio devuelve solo ese municipio | Newman RF-05 · `06 · Filtrar por municipio` | PASS |
| CP-23 | RF-02 | RF-02 / SCRUM-25 | Filtrar por interés y paginar devuelve `content` y totales | Newman RF-05 · `06b · Filtrar por interés y paginar` | PASS |
| CP-24 | RF-02 | RN-01 | Lugar inactivo no aparece en el listado | `LugarFlowTest.flujoCompletoCrearEditarInactivarYAuditar` | PASS |
| CP-25 | RF-02 | RN-01 | Detalle de lugar inactivo devuelve 404 | `LugarFlowTest.flujoCompletoCrearEditarInactivarYAuditar` | PASS |
| CP-26 | RF-03 | RF-03 | Propuesta respeta tiempo y ordena paradas | `RutaFlowTest.propuestaRespetaTiempoYOrdenaConsecutivo` + Newman RF-03 · `06` | PASS |
| CP-27 | RF-03 | RF-03 | Guardar, listar, editar y consultar ruta | `RutaFlowTest.guardarListarEditarYConsultar` + Newman RF-03 · `07`, `08`, `09` | PASS |
| CP-28 | RF-03 | RN-01 / cobertura | Propuesta fuera del Eje Cafetero devuelve 400 | `RutaFlowTest.rechazaPropuestaFueraDelEjeCafetero` | PASS |
| CP-29 | RF-03 | RN-07 | Operador no puede usar rutas de turista: 403 | `RutaFlowTest.operadorNoPuedeUsarRutasDeTurista` + Newman RF-03 · `15` | PASS |
| CP-30 | RF-03 | RN-01 | Guardar ruta con lugar inactivo devuelve 409 | `RutaFlowTest.rechazaGuardarUnLugarInactivo` | PASS |
| CP-31 | RF-06 | CA-03 | Inactivar oculta la ruta y recuperar la devuelve | `RutaFlowTest.inactivarOcultaYRecuperarDevuelve` + Newman RF-03 · `10`–`13` | PASS |
| CP-32 | RF-04 | RF-04 | Sincronizar devuelve cambios y eliminadas desde una marca | `RutaFlowTest.sincronizarDevuelveCambiosYeliminadas` + Newman RF-03 · `14` | PASS |

**Total: 32 CP · 32 ejecutados · 32 PASS · 0 FAIL · 0 sin ejecutar.**

## Pruebas técnicas

| Clase | Pruebas | Resultado | Qué cubre |
|---|---|---|---|
| `TokenServiceTest` | 4 | PASS | Firma y roles del JWT |
| `LimiteIntentosTest` | 2 | PASS | Límite de intentos |
| `LugarFlowTest` | 6 | PASS | CP-12 a CP-25 |
| `RutaFlowTest` | 7 | PASS | CP-26 a CP-32 |
| `GrafoRutasTest` | 2 | PASS | Dijkstra del grafo disperso |
| `RetencionServiceTest` | 2 | PASS | Anonimización Ley 1581 |
| **Total** | **23** | **23 PASS / 0 FAIL** | |

## Newman

| Colección | Requests | Aserciones | Fallos | Duración |
|---|---|---|---|---|
| RF-01 | 9 | 22 | 0 | 763 ms |
| RF-05 | 15 | 33 | 0 | 904 ms |
| RF-03 | 17 | 17 | 0 | 970 ms |
| **Total** | **41** | **72** | **0** | **2.637 ms** |

## Cómo reproducir

```bash
# 1. Base limpia y backend en :8081
cd ~/Projects/PDSW && DEMO_DB=turismo_calidad ./sprint2-demo.sh

# 2. Colecciones
cd ~/Projects/Sendero_del_Cafe
npx newman run postman/PDSW-RF01.postman_collection.json \
  -e postman/PDSW-Local.postman_environment.json \
  --env-var baseUrl=http://127.0.0.1:8081
npx newman run postman/PDSW-RF05.postman_collection.json \
  -e postman/PDSW-Local.postman_environment.json \
  --env-var baseUrl=http://127.0.0.1:8081
npx newman run postman/PDSW-RF03.postman_collection.json \
  -e postman/PDSW-Local.postman_environment.json \
  --env-var baseUrl=http://127.0.0.1:8081

# 3. Pruebas JUnit
cd backend && mvn -B test
```
