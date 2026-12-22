# AGENTS.md: GamingHub Frontend

Manual operativo para agentes de IA (y personas) que trabajan en este repositorio. Los **principios** están en [`constitution.md`](./constitution.md), que tiene prioridad sobre este archivo. Aquí está el **cómo**: comandos, estructura, convenciones, flujo SDD y trampas conocidas.

---

## 1. Antes de tocar nada

1. Lee **`constitution.md`** (principios no negociables).
2. Lee **`../../ANALISIS_PROYECTO.md`** (estado real del proyecto, bugs conocidos, roadmap).
3. Busca la spec de la tarea en **`specs/`**. **Si no existe o no está `Aprobada`, no implementes:** propón la spec (§9).
4. Comprueba la rama: el trabajo va en `feature/<nombre-spec>`, nunca directamente en `main` ni en `develop`.

---

## 2. Qué es el proyecto

App web para **consultar juegos y sus logros/trofeos** (datos de [RAWG](https://rawg.io/apidocs)) y ver **guías en vídeo de la comunidad asociadas a cada logro**.

- **Frontend (este directorio):** Next.js 14 (App Router), React 18, TypeScript strict y Tailwind 3. MUI está decidido como librería de componentes, pero **aún no está instalado** (lo hará `specDesignSystem`).
- **Rama de integración:** `develop`. La rama `materialUI_installation` tiene trabajo sin integrar que **no se mergea**: úsala solo como referencia de ideas.
- **Backend:** `../../Backend/gaming-hub-laravel` (Laravel 11, **congelado**). Se va a migrar a **Node.js**. El frontend solo lo conoce a través de `lib/api/` (constitución, Art. III).
- **Datos externos:** API de RAWG, **solo desde el servidor** (constitución, Art. IV).

---

## 3. Estado actual: avisos importantes

> Mientras no se implementen las specs de saneamiento (`specHotfixBuild`, `specSecretsAndEnv`, `specProjectCleanup`), el código **no** cumple la constitución. Es deuda conocida: no la copies como patrón.

- 🔴 **`npm run build` falla** por dos motivos: un error de lint (`'` sin escapar en `app/games/[gameId]/page.tsx:380`) y `useSearchParams()` sin `<Suspense>` en `app/uploadVideo/page.tsx`, que rompe el prerender.
- 🔴 `app/games/[gameId]/page.tsx:194` hace `if (error) return <p>…</p>`: si falla cualquier petición (p. ej. con Laravel apagado), desaparece la ficha entera.
- 🔴 La key de RAWG se usa en el cliente (`NEXT_PUBLIC_RAWG_API_KEY`) y hay una en claro en `app/page copy.tsx`.
- 🟡 Todas las páginas son `"use client"` y hacen `fetch` directo, sin capa de servicios. **Los patrones correctos son los de §7**, no los del código existente.
- 🟡 Redux (`app/store.tsx`, `app/hooks.tsx`) está instalado pero no se usa.
- 🟡 `../../Backend/node` es un prototipo Express abandonado (con `node_modules` versionado). **No es la base del nuevo backend.**

---

## 4. Comandos

Ejecutar desde `Frontend/gaming-hub/`.

| Acción | Comando | Estado |
|---|---|---|
| Instalar dependencias | `npm ci` | ✅ |
| Servidor de desarrollo | `npm run dev` → http://localhost:3000 | ✅ |
| Lint | `npm run lint` | ✅ (hoy da 1 error, ver §3) |
| Typecheck | `npx tsc --noEmit` | ✅ (pasa) |
| Build de producción | `npm run build` | ✅ (hoy falla, ver §3) |
| Tests | `npm test` | ⏳ por configurar (`specProjectCleanup`) |
| Tests E2E | `npm run test:e2e` | ⏳ por configurar |
| Formateo | `npm run format` | ⏳ por configurar (Prettier) |

**Antes de dar una tarea por terminada**, ejecuta como mínimo `npm run lint`, `npx tsc --noEmit` y `npm run build` (y `npm test` cuando exista). No digas que algo funciona sin haberlo ejecutado.

Backend Laravel (referencia, mientras exista), desde `../../Backend/gaming-hub-laravel/`: `composer install`, `cp .env.example .env`, `php artisan key:generate`, `php artisan migrate`, `php artisan storage:link` y `php artisan serve --port=8000`.

---

## 5. Entorno

### 5.1 Variables de entorno

Crear `.env.local` (no versionado) a partir de `.env.example`. Si `.env.example` todavía no existe, lo crea `specSecretsAndEnv`.

| Variable | Hoy (legado) | Objetivo (constitución §3) |
|---|---|---|
| Clave de RAWG | `NEXT_PUBLIC_RAWG_API_KEY` ⚠️ expuesta al navegador | `RAWG_API_KEY` (solo servidor) |
| URL del backend | `NEXT_PUBLIC_LARAVEL_URL` (p. ej. `http://localhost:8000`) | `API_BASE_URL` (servidor) / `NEXT_PUBLIC_API_BASE_URL` (cliente) |

### 5.2 Docker

Docker **no funciona** ahora mismo (ver `ANALISIS_PROYECTO.md` §8). Para desarrollar, **ejecuta el front en local con `npm run dev`**. No intentes arreglar Docker como efecto secundario de otra tarea: tiene su propia spec (`specDockerSetup`).

---

## 6. Estructura de carpetas

### 6.1 Objetivo (lo que hay que seguir en el código nuevo)

```
Frontend/gaming-hub/
├── app/                          # SOLO rutas (page, layout, loading, error, not-found, route handlers)
│   ├── layout.tsx                # Providers (MUI theme, CssBaseline), header, footer con atribución RAWG
│   ├── page.tsx                  # Home
│   ├── games/[gameId]/
│   │   ├── page.tsx              # Server Component
│   │   ├── loading.tsx
│   │   ├── error.tsx
│   │   └── not-found.tsx
│   └── api/                      # Route Handlers (p. ej. proxy de RAWG para "cargar más")
├── components/                   # Componentes reutilizables, agrupados por dominio
│   ├── games/GameCard.tsx
│   ├── achievements/AchievementCard.tsx
│   ├── videos/VideoPlayer.tsx
│   └── ui/                       # Piezas genéricas (Notification, EmptyState, ErrorState…)
├── lib/
│   ├── rawg/                     # Cliente RAWG (import 'server-only'), esquemas Zod, mapeos
│   ├── api/                      # Cliente del backend propio (Laravel hoy, Node mañana)
│   └── utils/
├── hooks/                        # Hooks de cliente (useXxx)
├── types/                        # Tipos canónicos del dominio (derivados de los esquemas)
├── theme/                        # Tema MUI
├── messages/                     # Textos de la UI centralizados (es)
├── tests/                        # Configuración de tests, mocks MSW, E2E de Playwright
├── specs/                        # spec<Nombre>.md (SDD)
├── constitution.md
└── AGENTS.md
```

### 6.2 Correspondencia con el código actual (legado)

| Actual | Destino |
|---|---|
| `app/components/gameCard/gameCard.component.tsx` | `components/games/GameCard.tsx` |
| Logros, ediciones y vídeos en línea dentro de `app/games/[gameId]/page.tsx` | `components/achievements/`, `components/games/`, `components/videos/` |
| `interface GameDetails/Video/Achievement…` repetidas en cada página | `types/` |
| `fetch` a RAWG en `app/page.tsx` y `app/games/[gameId]/page.tsx` | `lib/rawg/` |
| `fetch` al backend en `games/[gameId]`, `uploadVideo`, `listVideos`, `videos/[videoId]` | `lib/api/` |
| Spinner SVG copiado en la home y en la ficha | Componente de `components/ui/` (MUI cuando esté instalado) |
| `app/uploadVideo/page.tsx` (`?gameId=`) | Ruta bajo el juego o el logro (la define `specAchievementVideos`) |
| `app/store.tsx`, `app/hooks.tsx`, `app/page copy.tsx` | Se eliminan |

**No muevas ni renombres archivos de legado como efecto secundario** de otra tarea: eso lo hace `specProjectCleanup`. Si tu spec toca un archivo de legado, puedes migrarlo **ese** archivo a la estructura objetivo.

---

## 7. Convenciones de código

### 7.1 Nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Componentes (archivo y nombre) | PascalCase | `AchievementCard.tsx`, `export function AchievementCard` |
| Hooks | camelCase con `use` | `useVideoUpload.ts` |
| Utilidades y clientes | camelCase | `rawgClient.ts`, `formatReleaseYear.ts` |
| Tipos e interfaces | PascalCase, sin prefijo `I` | `Achievement`, `VideoSummary` |
| Esquemas Zod | camelCase con el sufijo `Schema` | `achievementSchema` |
| Constantes | UPPER_SNAKE_CASE | `ACHIEVEMENTS_PAGE_SIZE` |
| Carpetas de rutas | kebab-case o `[param]` | `upload-video/`, `[gameId]/` |
| Specs | `spec` + PascalCase | `specAchievementVideos.md` |

- **Exportaciones con nombre** para todo. `export default` solo donde Next lo exige (`page`, `layout`, `error`, `loading`, `not-found`).
- Código e identificadores en **inglés**; comentarios y docs en **español**.

### 7.2 Componentes

- Server Component por defecto. Añade `"use client"` solo en el componente interactivo más pequeño posible.
- Props tipadas con `type XxxProps = { … }`. Nada de `React.FC`.
- Las props no se mutan (p. ej. `[...platforms].sort()`, nunca `platforms.sort()`).
- Sin props muertas: si una prop no se usa, se elimina.
- Las listas usan `key` estables (IDs), nunca el índice si hay un ID disponible.

### 7.3 Datos: RAWG

- Todo el acceso pasa por `lib/rawg/` (que importa `server-only`): URL base `https://api.rawg.io/api` (**no** `rawg.io/api`) y la key de `process.env.RAWG_API_KEY`.
- Cada respuesta se valida con Zod y se mapea a tipos del dominio. Los campos nulos se convierten en valores seguros en el mapeo, no en el JSX.
- Usa `fetch(url, { next: { revalidate: 3600 } })` o similar. Los logros y los detalles cambian poco.
- La paginación incremental en el cliente ("cargar más") llama a un **Route Handler** propio (`app/api/...`), nunca directamente a RAWG desde el navegador.

### 7.4 Datos: backend propio

- Solo a través de `lib/api/` con funciones tipadas (`getAchievementVideos(gameId, achievementId)`, `uploadVideo(...)`).
- Los errores se normalizan a `ApiError { code, message, status }`.
- No se construyen URLs en los componentes ni se lee `process.env` fuera de `lib/`.
- Mientras el backend sea Laravel, el cliente se adapta a sus rarezas (§11.2) **dentro de `lib/api/`**, sin dejar que lleguen a la UI.

### 7.5 Estados, errores y feedback

- Cada vista con datos remotos implementa los estados cargando, vacío, error y éxito (constitución, Art. VI).
- En las rutas se usan `loading.tsx` y `error.tsx`; en componentes de cliente, estados locales con componentes de `components/ui/`.
- Las notificaciones de usuario usan un único componente `Notification` (MUI `Snackbar` + `Alert`) con `severity`. No se crea un componente distinto por tipo de aviso.
- **Un error parcial nunca tumba la página entera**: cada sección (juego, logros, vídeos) gestiona su propio error.
- Nada de `console.log` en el código integrado (`console.error` solo en límites de error).

### 7.6 Estilos y UI

- Componentes de **MUI** con el tema de `theme/`. Los colores salen del tema, no de hex sueltos en `sx`.
- **Tailwind** solo para el layout (`grid`, `flex`, `gap`, `p-*`, responsive).
- Iconos de `@mui/icons-material`; spinners con `CircularProgress`/`Skeleton`. Nada de SVG pegado a mano.
- Imágenes con `next/image` y `remotePatterns` para `media.rawg.io`.
- Vídeo: `<video>` con el `type` MIME real del fichero; los formatos no reproducibles se rechazan o transcodifican en el backend.
- Accesibilidad: `label` con `htmlFor` y `id` únicos, `alt` con significado, foco visible y `aria-*` donde haga falta.
- Textos de la UI en `messages/es.ts`. Nada de cadenas sueltas en el JSX del código nuevo.

### 7.7 Formularios

- Validación en el cliente con el mismo esquema Zod que el contrato. Errores de campo junto al campo.
- Las subidas de vídeo muestran progreso, permiten cancelar y validan tipo y tamaño antes de enviar.
- Nunca se envían desde el cliente campos que debe decidir el servidor (autor, fecha, likes).

### 7.8 Dependencias

- Antes de añadir una, comprueba si MUI, Next o la plataforma ya lo resuelven.
- Toda dependencia nueva se justifica en el plan técnico de la spec (constitución, Art. X).
- Instala con `npm install <pkg>` y versiona `package-lock.json`.

---

## 8. Tests

> El tooling se configura en `specProjectCleanup`. Hasta entonces, verifica con `lint`, `tsc` y `build`, y prueba manualmente los flujos afectados.

- **Vitest + React Testing Library:** tests junto al archivo (`AchievementCard.test.tsx`) o en `tests/`.
- **MSW:** mocks de RAWG y del backend en `tests/mocks/`. Los tests no llaman a servicios reales.
- **Playwright:** flujos críticos en `tests/e2e/`.
- Cada criterio de aceptación de una spec se traduce en al menos un test, citando su ID en el nombre: `it("CA-2.1: muestra 'Sin guías todavía' cuando el logro no tiene vídeos")`.
- Hay que cubrir siempre los casos de datos nulos de RAWG y los errores HTTP (401, 404, 429, 500).

---

## 9. Flujo SDD para agentes

1. **Sin spec, no hay código.** Si piden una funcionalidad sin spec, redacta `specs/spec<Nombre>.md` con la plantilla de abajo, en estado `Borrador`, y **para** para que la revisen.
2. Marca toda duda con `[NECESITA ACLARACIÓN: pregunta concreta]`. No inventes requisitos.
3. Con la spec `Aprobada`, implementa **las tareas en orden**, marcando cada una (`- [x]`) al completarla.
4. Si descubres que la spec es incorrecta o está incompleta, **para**, propón el cambio en la spec y espera a que lo aprueben.
5. Al terminar, rellena el historial de la spec y cambia su estado.

### 9.1 Plantilla de spec

Copia esto en `specs/spec<Nombre>.md`:

```markdown
# Spec: <Nombre legible>

| Campo | Valor |
|---|---|
| ID | spec<Nombre> |
| Estado | Borrador · Aprobada · En implementación · Implementada · Obsoleta |
| Versión | 0.1.0 |
| Autor | |
| Fecha | AAAA-MM-DD |
| Ámbito | Front · Back · Front+Back · Infra |
| Specs relacionadas | |
| Rama | feature/<nombre> |

## 1. Resumen
Qué se construye y por qué, en 2-3 frases. Sin detalles técnicos.

## 2. Contexto y problema
Situación actual, a quién afecta y por qué importa (referencia a ANALISIS_PROYECTO.md si aplica).

## 3. Alcance
**Incluye:**
- …
**No incluye:**
- …

## 4. Historias de usuario
### HU-1: <título> (Prioridad: P1)
Como <rol>, quiero <acción> para <beneficio>.
**Por qué esta prioridad:** …
**Prueba independiente:** cómo se valida esta historia por sí sola.
**Criterios de aceptación:**
- **CA-1.1:** **Dado** … **Cuando** … **Entonces** …
- **CA-1.2:** …

### HU-2: … (Prioridad: P2)

## 5. Requisitos funcionales
- **RF-001:** El sistema DEBE …
- **RF-002:** …

## 6. Requisitos no funcionales
- **RNF-001 (rendimiento):** …
- **RNF-002 (accesibilidad):** …
- **RNF-003 (seguridad):** …

## 7. Casos límite y errores
- Datos nulos de RAWG: …
- Sin resultados: …
- Error de red / 401 / 404 / 429 / 500: …
- Permisos insuficientes: …

## 8. Modelo de datos y entidades
Entidades, campos, tipos y relaciones afectadas.

## 9. Contrato de API
| Método | Ruta | Auth | Request | Response 2xx | Errores |
|---|---|---|---|---|---|

## 10. UI/UX
Pantallas y componentes, y qué se muestra en cada estado (cargando / vacío / error / éxito). Textos clave. Notas de accesibilidad.

## 11. Comprobación constitucional
- [ ] I. Spec antes que código
- [ ] II. El logro como unidad central
- [ ] III. Frontend independiente del backend (cliente en lib/api)
- [ ] IV. Servidor primero, sin secretos en el cliente
- [ ] V. Tipado estricto y validación Zod
- [ ] VI. Estados explícitos y robustez ante nulos
- [ ] VII. Sistema de diseño (MUI + Tailwind layout) y accesibilidad AA
- [ ] VIII. Seguridad y control de acceso
- [ ] IX. Calidad verificable (tests por criterio)
- [ ] X. Simplicidad (dependencias justificadas)

### Registro de complejidad (solo si hay excepciones)
| Artículo | Excepción | Motivo | Alternativa simple descartada | Plan de retorno |
|---|---|---|---|---|

## 12. Plan técnico
- **Enfoque:** …
- **Archivos nuevos o modificados:** …
- **Dependencias nuevas (justificadas):** …
- **Decisiones y alternativas descartadas:** …
- **Riesgos:** …

## 13. Tareas
- [ ] T001 …  (`ruta/archivo.ts`)
- [ ] T002 [P] …
- [ ] T003 Tests de CA-1.1 y CA-1.2

## 14. Criterios de éxito
- **CE-001:** medible y verificable (p. ej. "la ficha de juego carga en < 2 s con caché caliente").

## 15. Preguntas abiertas
- [NECESITA ACLARACIÓN: …]

## 16. Historial
| Versión | Fecha | Cambio | PR |
|---|---|---|---|
| 0.1.0 | | Borrador inicial | |
```

---

## 10. Git y Pull Requests

- **Ramas:** `feature/<nombre-spec>`, `fix/<descripcion>` y `chore/<descripcion>`, creadas desde `develop`. `main` solo recibe merges de `develop` estables.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) con tipo en inglés y descripción en español:
  `feat(achievements): mostrar guías en vídeo por logro`, `fix(game-detail): evitar crash con released nulo`.
- **PR:**
  - Título: `[spec<Nombre>] descripción breve`.
  - Descripción: enlace a la spec, tareas completadas, criterios de aceptación cubiertos (con sus IDs) y capturas si hay cambios visuales.
  - Checklist: lint ✅, typecheck ✅, test ✅, build ✅, sin secretos ✅.
- No se versionan binarios (vídeos, imágenes subidas), `.env*` reales, `.next/` ni `node_modules/`.

---

## 11. Trampas conocidas

### 11.1 RAWG
- URL base correcta: `https://api.rawg.io/api` (no `rawg.io/api`).
- Campos que pueden ser `null` o faltar: `released` (juegos TBA), `background_image`, `rating`, `platforms`, `parent_platforms`, `description`, `image` de un logro.
- `platforms[].platform.name` es específico ("PlayStation 5"). Para agrupar por familia usa `parent_platforms`.
- `/games/{id}/additions` devuelve **DLC y expansiones**, no "ediciones".
- `/games/{id}/achievements` pagina de 10 en 10 (`count`, `next`, `results[]` con `id`, `name`, `description`, `image`, `percent`). `percent` es la rareza del logro.
- `description` trae HTML; `description_raw` trae texto plano y es mejor opción.
- El `gameId` de las rutas puede ser un ID numérico o un *slug*: RAWG acepta ambos.
- Hay límite de peticiones: cachea y no hagas peticiones en cascada innecesarias.
- Los términos de uso de RAWG exigen atribución con un enlace activo.

### 11.2 Backend Laravel (legado, hasta la migración)

| Método | Ruta | Cuerpo | Respuesta | Rarezas |
|---|---|---|---|---|
| POST | `/api/loginAdmin` | `{email, password}` | `{message, token, isLoggedIn}` | No hay pantalla |
| POST | `/api/signupAdmin` | — | 500 | Middleware `admin` sin registrar |
| POST | `/api/uploadVideo` | multipart `video_data, creator, game, title, description, date` | `{message, status, isUploaded, data}` | Sin auth; `creator` debe existir en `users` (FK) |
| GET | `/api/listVideos` | — | `Video[]` | Sin paginación |
| POST | `/api/listVideosGame` | `{gameId}` | `Video[]` **o** `{message}` si está vacío | Normalizar a `[]` en `lib/api/` |
| POST | `/api/returnVideo` | `{videoId}` | `Video` o 404 | Lectura por POST |

- `video_path` es una URL absoluta construida con `APP_URL`. Requiere `php artisan storage:link`.
- Los vídeos **no tienen `achievement_id`** todavía (lo resolverá `specAchievementVideos`).
- **No añadas funcionalidades a Laravel** (constitución, DF-04). Los cambios de contrato se diseñan pensando en la API Node `/api/v1`.

### 11.3 Next.js / MUI / Tailwind
- Los hooks nunca se llaman dentro de callbacks, efectos ni condicionales. Se intentó en `materialUI_installation` y rompió la ficha de juego.
- `useSearchParams()` en una página que se prerenderiza **exige un `<Suspense>`** alrededor, o `next build` falla (es el bug actual de `/uploadVideo`). Mejor aún: usar parámetros de ruta (`[gameId]`) o leer `searchParams` en el Server Component.
- En Next 14, `params` es un objeto síncrono. En Next 15 o superior es una `Promise`: tenlo en cuenta en la spec de actualización.
- `npm run dev` **no** detecta los errores de build (lint, prerender): ejecuta `npm run build` antes de dar algo por terminado.
- Al instalar MUI: en App Router necesita `@mui/material-nextjs` (`AppRouterCacheProvider`) en `layout.tsx` para no tener parpadeos de estilos. Para convivir con Tailwind, configura el orden de capas CSS (`enableCssLayer`) y revisa el preflight de Tailwind frente a `CssBaseline`.
- `images.domains` está obsoleto: usa `images.remotePatterns`.

---

## 12. Límites para agentes

**✅ Siempre**
- Leer la constitución y la spec antes de escribir código.
- Ejecutar lint, typecheck y build (y tests cuando existan) antes de dar algo por terminado, e informar del resultado real.
- Mantener los cambios dentro del alcance de la spec.
- Actualizar `.env.example`, `AGENTS.md` y la spec cuando el cambio lo requiera.

**⚠️ Preguntar antes**
- Añadir, quitar o actualizar dependencias de forma mayor (p. ej. Next 14 → 15+, MUI, React).
- Cambiar el contrato de la API o el modelo de datos.
- Tocar Docker, CI o la configuración de Next, TypeScript o ESLint.
- Borrar archivos fuera del alcance de la spec, o hacer refactors grandes.
- Cualquier cosa que afecte a la autenticación o a los permisos.

**🚫 Nunca**
- Escribir secretos, keys o contraseñas en el código, en los docs o en los commits. Si encuentras uno, avisa (no lo copies).
- Usar `NEXT_PUBLIC_` para un secreto.
- Llamar a RAWG desde el navegador.
- Hacer `fetch` al backend fuera de `lib/api/`.
- Usar `any` o `@ts-ignore` sin justificación, ni desactivar reglas de lint para "hacerlo pasar".
- Hacer push forzado, reescribir el historial compartido o hacer commit directamente en `main`.
- Implementar funcionalidades sin una spec aprobada.
- Añadir funcionalidades al backend Laravel.

---

## 13. Referencias

- Constitución: [`constitution.md`](./constitution.md)
- Análisis del proyecto: [`../../ANALISIS_PROYECTO.md`](../../ANALISIS_PROYECTO.md)
- RAWG API: https://rawg.io/apidocs · https://api.rawg.io/docs/
- Next.js App Router: https://nextjs.org/docs/app
- MUI + Next.js: https://mui.com/material-ui/integrations/nextjs/
- Formato AGENTS.md: https://agents.md
- Spec Kit (referencia SDD): https://github.com/github/spec-kit
