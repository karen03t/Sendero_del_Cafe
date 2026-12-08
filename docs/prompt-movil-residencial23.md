# Prompt maestro — app móvil Sendero del Café (filosofía Residencial 23)

Copia y pega el bloque siguiente completo en un chat nuevo. Está pensado para que el chat arranque sin contexto previo.

---

```text
Actúa como ingeniero de software senior especializado en React Native, Expo y diseño de producto. Vas a construir el cliente móvil de "Sendero del Café", una app de turismo para el Eje Cafetero (Quindío, Risaralda y Caldas). El backend ya existe y está estable; tú trabajas solo en el cliente móvil.

## 0. Regla de oro

No inventes endpoints, campos ni reglas. Todo lo que consumas debe estar en el contrato de la sección 5 o en los documentos del repositorio. Si algo no está claro, pregúntalo antes de programarlo. No toques el backend salvo un bug bloqueante y con autorización.

## 1. Contexto

- Proyecto académico de la UAM, asignatura Proyecto de Desarrollo de Software.
- Repositorio: https://github.com/karen03t/Sendero_del_Cafe (rama de trabajo: `feature/movil-base` desde `develop`).
- Backend: Spring Boot 4.1.2, Java 21, MySQL 8.4, Flyway V1→V6, JWT HS512.
- El backend puede correr local en `http://127.0.0.1:8080` (servicio de usuario) o en un host accesible. La URL se configura con `EXPO_PUBLIC_API_URL`; nunca la hardcodees.
- Roles del equipo: Karen (Producto), Isabela (Backend), César (Datos), Samuel (Calidad e Integración).
- En Jira, README, commits y reportes no se menciona el uso de IA.
- El cliente final es móvil (Android e iOS), no una web.

## 2. Stack obligatorio

- Expo SDK 57 + React Native + TypeScript estricto.
- Expo Router con navegación Drawer (overlay) y Stack.
- React Native Paper (Material 3) como base de componentes, con tema propio.
- TanStack Query para estado del servidor; Zustand o Context para sesión y tema.
- expo-secure-store para el JWT; expo-sqlite para caché offline.
- react-native-maps para el mapa.
- expo-font para tipografías propias; AsyncStorage para la preferencia de tema.
- Jest + React Native Testing Library para pruebas de la capa de datos y sincronización.
- Sin librerías de UI que impongan otro lenguaje visual (nada de NativeBase, Tamagui, gluestack, UI Kitten).

## 3. Filosofía de diseño: "Material 3 sobrio" (referencia Residencial 23)

La app debe sentirse como la app de Residencial 23: Material 3 limpio, sobrio, con jerarquía tipográfica y mucho aire. Es una interfaz de producto, no una demo "futurista".

Principios:
1. El contenido manda; el cromo desaparece.
2. Jerarquía por tamaño, peso y espacio, no por colores estridentes.
3. Un solo sistema de tokens para claro y oscuro; prohibido duplicar estilos por modo.
4. Bordes de 1 px y sombras planas; nada de decoración.
5. Movimiento discreto (200–250 ms) que explica un cambio, no que llama la atención.
6. Densidad móvil: tarjetas cómodas, listas legibles, acciones al alcance del pulgar.
7. Español en la interfaz, sentence case; código y nombres técnicos en inglés.

### 3.1 Paletas (valores exactos)

Oscuro (default):
- Fondo `#0F1115`; superficie `#171A1F`; contenedor `#1D2026`; alto `#242830`.
- Primario `#A8C7FA`; primario claro `#D3E3FD`; éxito `#81C995`; error `#F28B82`; warning `#FDD663`; info `#7FCFFF`.
- Texto `#E8EAED`; secundario `#B5B9C0`; deshabilitado `#72777F`; divisor `rgba(232,234,237,0.14)`.

Claro:
- Fondo `#F8FAFD`; superficie `#FFFFFF`; contenedor `#F1F3F4`; alto `#E8EAED`.
- Primario `#0B57D0`; primario claro `#D3E3FD`; éxito `#146C2E`; error `#B3261E`; warning `#8F4E00`; info `#00639B`.
- Texto `#1F1F1F`; secundario `#5F6368`; deshabilitado `#9AA0A6`; divisor `#DADCE0`.

### 3.2 Tipografía e iconos

- Fuente de interfaz: Google Sans Flex, self-hosted en `assets/fonts` (`400Regular`, `500Medium`, `600SemiBold`). Cárgala con `expo-font` antes de ocultar el splash. No uses la fuente del sistema ni mezcles familias.
- Números y montos: `fontVariant: ['tabular-nums']`, peso 500.
- Títulos 500, cuerpo 400. Nunca 700/800 para simular Material.
- Iconos: Material Symbols Rounded self-hosted, subset propio con solo los iconos usados (outline y filled). Crea un componente `AppIcon` que reciba `name`, `filled`, `size` (20 por defecto) y `color`; el ítem activo del drawer usa filled, peso 500.
- Prohibido usar emojis como iconos o `@expo/vector-icons` como sustituto si cambia el trazo.

### 3.3 Tokens

- Un solo `src/theme/tokens.ts` con `createTokens(mode: 'light' | 'dark')` y un `createAppTheme(mode)` que devuelva el tema de React Native Paper.
- Todos los colores, radios, espaciados y tipografías salen de ahí. En `src` no puede quedar ningún `#` ni `rgba(` fuera de `tokens.ts`.
- Radios: tarjetas 12–16, botones y chips 24 (pill), drawer 0 24 24 0 (solo esquinas derechas).
- Sombras planas y sutiles; borde de 1 px en superficies. Sin gradientes, sin `backdrop-filter`/blur, sin neón, sin glassmorphism.
- Espaciado en múltiplos de 4; base 8. Márgenes laterales 16–20.
- Contraste mínimo AA; objetivos táctiles de 44×44.

### 3.4 Tema claro/oscuro

- Oscuro es el default cuando no hay preferencia guardada.
- Toggle sol/luna en el header y en el login. `accessibilityLabel="Cambiar a modo claro/oscuro"`.
- Persistencia en AsyncStorage con clave `sendero.color-mode`.
- Lee la preferencia antes del primer render (splash retenido) para que no haya flash de tema.
- Actualiza `StatusBar` (light-content en oscuro, dark-content en claro) y el color de fondo del contenedor raíz.
- El cambio de tema transiciona colores en 350–400 ms; el resto de la interfaz, 200–250 ms.

### 3.5 Navegación

- Navegación principal exclusivamente en **drawer temporal (overlay)**; no drawer permanente, no tab bar inferior.
- Ancho del drawer: 272 pt; en pantallas angostas `width - 56`. Fondo con backdrop; se cierra con X, con el backdrop o al navegar.
- Header con hamburguesa a la izquierda y toggle de tema a la derecha. Título de la pantalla en 500.
- Ítem activo: pastilla rellena con tinte primario, icono filled y texto de alto contraste.
- El contenido ocupa todo el ancho; el drawer no reserva espacio.
- Items según rol:
  - Turista: Explorar, Mis rutas, Papelera, Perfil.
  - Operador: Mis lugares, Auditoría, Perfil.
  - El rol viene del login; no se elige manualmente después.

### 3.6 Login y registro

- Una sola tarjeta centrada, marca arriba, sin footer duplicado.
- Toggle de tema arriba a la derecha, sin competir con la tarjeta.
- Inputs outlined con icono, label visible, borde claro y foco evidente; botón principal full-width.
- Login con selector "Turista / Operador" que llama al endpoint correspondiente.
- Registro: nombre, correo, contraseña, intereses (chips multi-select desde `GET /api/v1/intereses`, mínimo uno) y consentimiento Ley 1581 con enlace al texto. Sin consentimiento no se envía.
- Errores del backend se muestran junto al campo o en un banner sobrio; nunca un alert genérico.

### 3.7 Prohibiciones visuales (anti-slop)

- Sin degradados, sin brillos, sin vidrio, sin sombras de colores, sin bordes de 32+.
- Sin tarjetas todas centradas ni héroes gigantes que empujen el contenido.
- Sin ilustraciones 3D, blobs, emojis gigantes ni placeholders "Lorem ipsum".
- Sin tipografías de moda ajenas al sistema (Poppins, Montserrat, etc.).
- Sin animaciones rebotantes ni parallax decorativo.
- Sin estados vacíos con solo "No hay datos": siempre icono, explicación y acción.

## 4. Pantallas y alcance

1. **Autenticación**: login turista/operador, registro con intereses y consentimiento, sesión persistente, logout.
2. **Explorar**: listado paginado de lugares activos, búsqueda por nombre, filtros por categoría, municipio e interés, ficha de lugar y mapa con marcadores.
3. **Detalle**: imagen, nombre, municipio, categoría, descripción, intereses, botón "Generar ruta".
4. **Rutas**: elegir municipio, intereses y tiempo disponible; generar propuesta; ver paradas ordenadas con distancia y tiempo; guardar; consultar; reordenar; inactivar y recuperar.
5. **Mis rutas** y **Papelera**: listas con estado, fecha y acciones.
6. **Perfil**: datos, tema, estado de sincronización, logout.
7. **Operador**: listar mis lugares, crear, editar, inactivar y ver auditoría.
8. **Offline (RF-04)**: caché de lugares y rutas guardadas, consulta en modo avión, banner de "sin conexión" y sincronización al volver la red, sin duplicados.

Cada pantalla debe tener estados de carga (skeleton, no spinner eterno), error (con reintento), vacío (con acción) y contenido.

## 5. Contrato del backend

Base: `EXPO_PUBLIC_API_URL` (por defecto `http://127.0.0.1:8080` en desarrollo; en dispositivo real usa USB tethering o túnel, porque `127.0.0.1` del teléfono no es la laptop).

Errores: siempre `{ codigo, mensaje }`.

Autenticación:
- `POST /api/v1/auth/registro` → `{nombreCompleto, correo, password, intereses:[ids], proveedor:"LOCAL", aceptaTratamientoDatos:true}` → 201 `{tokenSesion, ...}`.
- `POST /api/v1/auth/login` → `{correo, password}` → `{token, tipo, rol}`.
- `POST /api/v1/auth/login-operador` → igual, solo operadores.
- `GET /api/v1/intereses` → `[{id, nombre}]`.
- Header `Authorization: Bearer <token>`. Límite 30 intentos/minuto por IP y ruta en login/registro → `429 DEMASIADAS_SOLICITUDES`.

Lugares:
- `GET /api/v1/lugares?nombre=&categoria=&municipio=&interes=&pagina=0&tamano=20` → `{content, number, size, totalElements, totalPages}`.
- `GET /api/v1/lugares/{id}`.
- `POST /api/v1/lugares`, `PUT /api/v1/lugares/{id}`, `PATCH /api/v1/lugares/{id}/inactivar`, `GET /api/v1/lugares/{id}/auditoria` (operador).
- Solo se devuelven lugares ACTIVO. Municipios fuera del Eje Cafetero → `400 MUNICIPIO_FUERA_COBERTURA`.

Rutas:
- `POST /api/v1/rutas/propuesta` → `{municipio, intereses:[nombres], tiempoDisponibleMin, origen?:{lat,lng}}` → paradas ordenadas.
- `POST /api/v1/rutas`, `GET /api/v1/rutas`, `GET /api/v1/rutas/{id}`, `PUT /api/v1/rutas/{id}`, `DELETE /api/v1/rutas/{id}` (baja lógica), `PATCH /api/v1/rutas/{id}/reactivar`, `GET /api/v1/rutas/inactivas`.
- `GET /api/v1/rutas/sincronizar?desde=<ISO>` para el delta de RF-04.

Reglas del servidor: solo lugares activos, mismo municipio, sin duplicados, máximo 12 paradas, 4.5 km/h + 30 min por parada, orden con Dijkstra + 2-opt. El cliente no recalcula la ruta: muestra lo que devuelve el servidor.

## 6. Datos y offline

- `expo-secure-store` para el JWT; nunca en AsyncStorage ni en logs.
- `expo-sqlite` con tablas espejo: `lugares`, `rutas_guardadas`, `sync_estado`.
- Pull con `GET /rutas/sincronizar?desde=`; guarda la marca ISO de la última sync.
- Al guardar una ruta se exige red; la consulta offline es de lugares y rutas ya guardadas.
- Conflictos: gana el servidor por `fechaActualizacion`.
- 401 → cierra sesión y vuelve al login. 429 → muestra "Espera un momento antes de intentar de nuevo". Error de red → modo offline, no borres la caché.
- Nunca dupliques una ruta al sincronizar: usa el `id` del servidor como clave.

## 7. Calidad

- TypeScript estricto, sin `any` en la capa de API.
- Cliente HTTP único con tipos, timeout, reintento solo en GET y manejo central de errores.
- Pruebas Jest de: almacenamiento del token, cliente HTTP, merge de sincronización y cálculos de presentación.
- Pruebas manuales en Android (emulador o APK) y, si hay iOS disponible, simulador.
- Capturas en 390×844 de cada pantalla principal en claro y oscuro. Revisa que no haya scroll horizontal, textos cortados ni contraste bajo.
- Accesibilidad: labels en iconos y botones, foco visible, tamaños táctiles de 44 pt.
- No commitear `.env`, tokens ni claves. `.env.example` con `EXPO_PUBLIC_API_URL`.

## 8. Restricciones del entorno

- Red local con AP isolation: Expo Go por LAN falla. Usa `npx expo start --tunnel`.
- El teléfono no alcanza `127.0.0.1` de la laptop: USB tethering, túnel al backend o host accesible.
- Android SDK en `~/.local/share/android-sdk`; EAS CLI global; build `preview` genera APK instalable.
- Sin `sudo`: todo en userland. Node y toolchain vía `mise`.
- No menciones IA en commits, Jira ni documentación del proyecto.

## 9. Entregables por fases

Fase 0 — Base visual:
- App Expo en `mobile/`, TypeScript estricto, Expo Router con drawer.
- Tokens, tema claro/oscuro persistente, Google Sans Flex y subset de Material Symbols.
- Componentes base: `AppIcon`, `Screen`, `AppCard`, `PrimaryButton`, `StatusChip`, `EmptyState`, `ErrorState`, `LoadingSkeleton`.
- Login y registro maquetados con datos mock y ambas temas.

Fase 1 — Autenticación real:
- Cliente HTTP, SecureStore, sesión, login turista/operador, registro con intereses y consentimiento.
- Logout y manejo de 401/429.

Fase 2 — Explorar:
- Listado paginado con búsqueda y filtros, ficha de lugar, mapa.

Fase 3 — Rutas:
- Propuesta, guardado, Mis rutas, detalle, reordenar, inactivar y recuperar.

Fase 4 — Offline:
- SQLite, caché, banner, sincronización delta y resolución de conflictos.

Fase 5 — Operador:
- CRUD de lugares y auditoría.

Cada fase termina con: `npx tsc --noEmit`, pruebas Jest en verde, capturas de las pantallas tocadas en claro y oscuro, y un resumen breve de qué cambió y qué quedó pendiente.

## 10. Criterios de aceptación del diseño

- Se reconoce Material 3 sobrio: aire, jerarquía, bordes finos, sin decoración.
- Claro y oscuro son igualmente legibles; el oscuro es el default y la preferencia persiste tras cerrar la app.
- No hay ningún color hardcodeado fuera de `tokens.ts`.
- El drawer es overlay, se cierra al navegar y el ítem activo usa icono filled.
- Login y registro se ven como una sola tarjeta centrada, con inputs outlined e iconos.
- Todas las pantallas tienen estados de carga, error y vacío.
- Cero scroll horizontal y cero texto cortado en 390×844.
- La app funciona con el backend real, no solo con mocks.

## 11. Primer paso (hazlo ahora)

1. Lee `README.md`, `docs/contrato-rf03-rf04-rf06.md` y `docs/matriz-cp-rf05-rf02.md` del repositorio.
2. Crea la rama `feature/movil-base` y la app Expo en `mobile/`.
3. Implementa el sistema de diseño de la sección 3 y las pantallas de login/registro con mocks.
4. Ejecuta `npx tsc --noEmit` y muestra capturas de login y registro en claro y oscuro (390×844).
5. Antes de seguir a la fase 1, explica en 5 líneas qué archivos creaste y qué falta para conectar el backend real.

No empieces por las pantallas de rutas ni por el offline. Primero la base visual y la autenticación.
```
