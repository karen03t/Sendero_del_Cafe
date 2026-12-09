# Sendero del Café · Backend v1.0.0

Aplicación de turismo para el Eje Cafetero — Proyecto de Desarrollo de Software (UAM, Grupo 7).

Centraliza los sitios de interés en un solo lugar confiable, permite al turista registrarse, explorar lugares y guardar rutas, y al operador turístico municipal administrar los lugares.

> **Alcance de esta versión: backend (API REST).** El cliente móvil aún no existe.

---

## 1. Release v1.0.0

**Fecha:** 08/11/2026 · **Corte de calidad:** 27/11/2026 · rama `develop` · commit `39b502f`

### Incluye (10 de 10 ítems Hechos en Jira)

| Ítem | Descripción |
|---|---|
| SCRUM-5 · RF-01 | Registro e inicio de sesión de turistas: correo único, mínimo un interés, consentimiento Ley 1581 de 2012, sesión con JWT |
| SCRUM-7 · RF-02 | Explorar y consultar sitios de interés (solo lugares activos) |
| SCRUM-8 · RF-03 | Generar, personalizar y guardar rutas |
| SCRUM-9 · RF-04 | Sincronización de rutas, **lado servidor** (el cliente sin conexión queda pendiente) |
| SCRUM-10 · RF-05 | Módulo del operador: crear, editar e inactivar lugares con auditoría |
| SCRUM-11 · RF-06 | Inactivar y recuperar rutas (baja lógica) |
| SCRUM-28 | CI en GitHub Actions y plantilla de PR |
| SCRUM-36 | Política de retención y eliminación de datos |
| SCRUM-37 | Plan de regresión y revisión de seguridad |
| SCRUM-38 | Validación con la stakeholder y priorización |

### Fuera de esta versión
Cliente móvil, consulta sin conexión en el cliente, negocios registrados por emprendedores, reportes de cambio hechos por turistas, estadísticas avanzadas, pagos y reservas, notificaciones, recuperación de contraseña, extensión financiera y hotelera, y tarifas y horarios en rutas (SCRUM-39).

### Problemas conocidos
- **DEF-17 (abierto, mitigado):** un `JWT_SECRET` real quedó en el commit histórico `b843a62` de una rama pública. El árbol actual usa variables de entorno. Falta **rotar el secreto en el entorno de despliegue**.
- **CA-04** nunca se definió; la numeración salta de CA-03 a CA-05.
- **RF-02, RF-03 y RF-04** no tienen CA numerados en Jira; su cobertura se demuestra con casos de prueba y reglas de negocio.
- **RN-02** (no almacenar la ubicación del turista) se verificó por revisión de código, sin prueba automatizada.
- El límite de intentos de login vive en memoria por instancia.

### Responsable de la release
Samuel David López Sarabia e Isabela Silva Londoño

---

## 2. Estructura

```
backend/            API REST en Spring Boot 4 (Java 21) + Flyway
  src/main/java/co/edu/autonoma/turismo/
    api/            controladores y DTOs del contrato
    domain/         entidades JPA
    repository/     repositorios Spring Data
    service/        reglas de negocio
    exception/      manejo de errores con código y mensaje
  src/main/resources/db/migration/   migraciones Flyway (esquema)
postman/            colecciones y entorno local
docs/               contratos, matrices de prueba y evidencia (docs/evidencia)
docker-compose.yml  MySQL 8.4 para el equipo
```

## 3. Requisitos

- JDK 21
- Maven 3.9+ (o usar `backend/mvnw`)
- Docker (recomendado para la base de datos) o MySQL 8.0+

## 4. Cómo correr

```bash
# 1. Credenciales
cp .env.example .env        # ajusta DB_PASS y JWT_SECRET

# 2. Base de datos
docker compose up -d        # MySQL 8.4 en 127.0.0.1:3306

# 3. Backend
cd backend
set -a && source ../.env && set +a
./mvnw spring-boot:run      # http://127.0.0.1:8080
```

Flyway crea el esquema y el catálogo de intereses en el primer arranque; no hay que ejecutar SQL a mano. Los secretos solo se leen del entorno y no tienen valor por defecto: sin `DB_PASS` y `JWT_SECRET` la aplicación no arranca.

**Pruebas**
```bash
cd backend && ./mvnw test   # 23 pruebas JUnit
```
Colecciones Postman/Newman en `postman/` (41 requests, 72 aserciones en total).

---

## 5. Arquitectura (C4)

### Nivel 1 · Contexto
```mermaid
flowchart LR
    T["Turista<br/>registra intereses,<br/>explora lugares y guarda rutas"]
    O["Operador turístico municipal<br/>administra lugares"]
    S["Sendero del Café<br/>API REST"]
    T -->|HTTPS + JWT| S
    O -->|HTTPS + JWT, rol operador| S
```

### Nivel 2 · Contenedores
```mermaid
flowchart LR
    C["Cliente móvil<br/>(futuro, no incluido)"]
    P["Postman / Newman<br/>(cliente de prueba actual)"]
    subgraph API["Backend Spring Boot 4 · Java 21"]
        F["Filtros de seguridad<br/>JWT · límite de intentos · CORS"]
        K["Controladores REST<br/>api/"]
        V["Servicios y reglas de negocio<br/>service/"]
        R["Repositorios Spring Data<br/>repository/"]
    end
    D[("MySQL 8.4<br/>migraciones Flyway")]
    CI["GitHub Actions<br/>build · pruebas · Gitleaks"]
    C -.-> F
    P --> F
    F --> K --> V --> R --> D
    CI -. valida .-> API
```

---

## 6. Decisiones de arquitectura (ADR)

| ADR | Decisión | Motivo | Evidencia |
|---|---|---|---|
| ADR-01 | Autenticación con JWT sin estado y dos roles (turista, operador) | El backend servirá a un cliente móvil y no debe depender de sesiones en servidor | RN-07, CA-07, `TokenServiceTest` |
| ADR-02 | Secretos solo por variables de entorno, sin valor por defecto, y Gitleaks en CI | Un secreto llegó al historial | DEF-05, DEF-17 |
| ADR-03 | Baja lógica (inactivar) en lugares y rutas, nunca borrado físico | Permite recuperar y conserva la auditoría | RN-01, CA-03, CA-08 |
| ADR-04 | Auditoría transaccional de cada cambio del operador | Trazabilidad exigida por el negocio | D-04, CP-17 |
| ADR-05 | Esquema versionado con Flyway, con MySQL 8.4 en Docker | Mismo entorno para todo el equipo, sin SQL manual | DEF-01, DEF-02 |
| ADR-06 | Consultas con igualdad exacta e índices, no `LIKE '%texto%'` | Con 2.000 registros pasó de 1.715 a 402 filas recorridas | DEF-06 |

---

## 7. Endpoints

**Registro de turista (RF-01)** · `POST /api/v1/auth/registro`
```json
{
  "nombreCompleto": "Ana Ríos",
  "correo": "ana.rios@ejemplo.com",
  "intereses": [1, 2],
  "proveedor": "LOCAL",
  "password": "Secreta123",
  "aceptaTratamientoDatos": true
}
```
`201 Created` → `{id, nombreCompleto, correo, intereses, tokenSesion}`

| Situación | HTTP | código |
|---|---|---|
| Correo ya registrado | 409 | `CORREO_DUPLICADO` |
| Sin intereses | 400 | `SIN_INTERESES` |
| Falta nombre o correo | 400 | `NOMBRE_OBLIGATORIO` / `CORREO_OBLIGATORIO` |
| Correo mal formado | 400 | `CORREO_FORMATO_INVALIDO` |
| Contraseña ausente o menor de 8 | 400 | `PASSWORD_OBLIGATORIO` / `PASSWORD_MINIMO` |
| Proveedor externo sin token | 400 | `TOKEN_EXTERNO_OBLIGATORIO` |
| Sin aceptar tratamiento (Ley 1581) | 400 | `CONSENTIMIENTO_REQUERIDO` |
| Interés inexistente o inactivo | 400 | `INTERES_INEXISTENTE` |

**Catálogo de intereses** · `GET /api/v1/intereses` → `[{"id":1,"nombre":"ecológico"}, …]`

**Contratos completos**
- RF-01: `docs/taller-entregable-BE-DAT-RF01.md`
- RF-03, RF-04 y RF-06: `docs/contrato-rf03-rf04-rf06.md`
- RF-05 y RF-02: `docs/matriz-cp-rf05-rf02.md`

**Probar con Postman:** importar las colecciones de `postman/` y el entorno `PDSW-Local.postman_environment.json`, seleccionar **PDSW · Local** y ejecutar en orden (el 01 crea el correo que usa el 02).

---

## 8. Backlog pendiente (priorizado)

| Prioridad | Ítem | Origen |
|---|---|---|
| **Alta** | Rotar el `JWT_SECRET` en el entorno de despliegue | DEF-17 |
| **Alta** | Cliente móvil con consulta sin conexión | RF-04 · SCRUM-9, 32, 33 |
| **Media** | Definir CA-04 o renumerar, y formalizar los CA de RF-02, RF-03 y RF-04 | Informe de calidad |
| **Media** | Prueba automatizada que inspeccione la base para RN-02 | Cobertura |
| **Media** | Mover el límite de intentos a Redis | Riesgo con réplicas |
| **Baja** | Tarifas y horarios en rutas | SCRUM-39 |
| **Baja** | Negocios de emprendedores, reportes de turistas, pagos, notificaciones y recuperación de contraseña | Fuera del MVP |

---

## 9. Calidad y métricas de cierre

| Métrica | Valor |
|---|---|
| Ítems Hechos / planeados | 10 / 10 |
| CA verificados / total | 7 / 7 (CA-04 no definido) |
| Casos funcionales (CP) | 32 / 32 en verde |
| Pruebas JUnit | 23 / 23 en verde |
| Newman | 41 requests · 72 aserciones · 0 fallos |
| Defectos | 16 cerrados · 1 abierto (mitigado) |
| Sprints ejecutados | [No registrado] |
| PR fusionados | `develop`: [No registrado] · `master`: [No registrado] |
| Dailies por rol | PO [No registrado] · INT [No registrado] · BE [No registrado] · DAT [No registrado] · QA [No registrado] |

Informe y matriz: `docs/matriz-pruebas-consolidada.md` · CI: GitHub Actions, run 46065361816.

---

## 10. Ramas y commits

`master` (estable) ← `develop` (integración) ← `feature/SCRUM-XX-descripcion`

Commits con el ID de Jira: `feat(SCRUM-16): contrato de registro de turista`

## 11. Equipo (Grupo 7)

| Rol (corte final) | Integrante |
|---|---|
| Producto | Karen Tatiana Orrego Boyacá |
| Backend | Isabela Silva Londoño |
| Datos | Cesar David Arias Posada |
| Integración y Calidad | Samuel David López Sarabia |
