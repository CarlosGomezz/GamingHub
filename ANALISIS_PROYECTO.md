# GamingHub: análisis del proyecto

> **Fecha del análisis:** 2026-12-22
> **Rama analizada:** `develop` (commit `01b3d4f`, "Logros de los juegos visibles y botón de 'Cargar más logros' añadido", 2025-02-23)
> **Alcance:** frontend (Next.js) en profundidad; backend (Laravel) y Docker a nivel de inventario y diagnóstico, de cara a la migración del backend a Node.js.
> **Verificación:** se han ejecutado `npm ci`, `tsc --noEmit`, `next lint` y `next build` sobre esta rama.

---

## 1. Resumen

GamingHub es una aplicación web para **consultar videojuegos y sus logros/trofeos** (datos de la API de [RAWG](https://rawg.io/apidocs)). Su **valor diferencial** es que la comunidad pueda **subir vídeos que expliquen cómo conseguir cada logro**.

**Estado actual en una frase:** es un prototipo funcional a medias. El listado de juegos y la ficha de juego (con logros) funcionan en desarrollo, pero:

- **el proyecto no compila para producción** (`next build` falla);
- los vídeos se suben y se reproducen, pero **van asociados al juego y no al logro**, y **la página de subida no se enlaza desde ningún sitio**;
- no hay autenticación en el frontend y cualquiera puede subir vídeos;
- Docker no arranca correctamente;
- hay **credenciales subidas al repositorio**.

| Área | Estado | Comentario |
|---|---|---|
| Build de producción | 🔴 Falla | Un error de lint y `useSearchParams` sin `<Suspense>` en `/uploadVideo`. |
| Listado de juegos | 🟢 Funciona | Paginación con "Load More". Sin búsqueda ni filtros. |
| Ficha de juego | 🟡 Funciona, frágil | Si **cualquier** petición falla (p. ej. Laravel apagado), la página entera se sustituye por un texto de error. |
| Logros por juego | 🟢 Funciona | Se listan, con "Load More Achievements". Sin vídeos por logro. |
| Subida de vídeos | 🟡 Parcial | Funciona contra Laravel en `/uploadVideo?gameId=X`, pero no hay botón que lleve ahí, ni autenticación, y `creator = 1` está fijo. |
| Reproducción de vídeos | 🟡 Parcial | Funciona; el MIME `video/mp4` está fijo aunque se acepte `.mkv`. |
| Roles / login | 🔴 Solo backend | Existe login de Admin (Sanctum) sin pantalla; el registro de admin está roto. |
| Docker | 🔴 Mal configurado | Rutas de volúmenes erróneas, DocumentRoot de Apache incorrecto, BD apuntando a un servidor externo. |
| Tests | 🔴 Inexistentes | Solo los ejemplos de Laravel. |
| Seguridad | 🔴 Riesgo | API key de RAWG expuesta en el cliente y en el historial de git; contraseña de MySQL en `docker-compose.yml`. |

---

## 2. Visión del producto

1. El usuario busca o navega por juegos.
2. Entra en un juego y ve **sus logros** (nombre, descripción, icono, % de jugadores que lo tienen).
3. En cada logro puede ver **vídeos-guía** que explican cómo conseguirlo.
4. Ciertos usuarios (creadores de contenido) pueden **subir esos vídeos**; la comunidad puede valorarlos (likes/dislikes) y comentarlos.
5. Un administrador modera el contenido.

> El modelo de datos (tablas `videos` con `likes`/`dislikes`, `comments`, `admins` y la migración comentada de `content_creators`) confirma que esta era la intención original, aunque casi nada de ello está implementado en la interfaz.

---

## 3. Arquitectura actual

```
┌────────────────────────────┐        HTTPS (API key en el cliente ⚠️)
│  Navegador                 │ ─────────────────────────────────────► api.rawg.io
│  Next.js 14 (todo "use     │
│  client", sin SSR de datos)│        HTTP  NEXT_PUBLIC_LARAVEL_URL
│                            │ ─────────────────────────────────────► Laravel 11 (API REST)
└────────────────────────────┘                                          │
                                                                        ├─► MySQL 8 (tabla videos, admins…)
                                                                        └─► storage/app/public/videos (ficheros)
```

### 3.1 Stack

| Capa | Tecnología | Versión | Observaciones |
|---|---|---|---|
| Frontend | Next.js (App Router) | 14.2.4 | Versión con avisos de seguridad conocidos (p. ej. CVE-2025-29927, bypass de middleware, corregido en 14.2.25). Hay que actualizar. |
| UI | React | ^18 | |
| Lenguaje | TypeScript | ^5, `strict: true` | `tsc --noEmit` pasa sin errores. |
| Estilos | Tailwind CSS | ^3.4.1 | Único sistema de estilos en esta rama. |
| Componentes | — | — | **No hay librería de componentes.** MUI se probó en la rama `materialUI_installation` (ver §3.3). |
| Estado | Redux Toolkit + react-redux | 2.2.5 / 9.1.2 | Store vacío y **sin `<Provider>`**: no se usa. |
| Sanitizado | DOMPurify | 3.2.4 | Se usa para limpiar la descripción HTML de RAWG. |
| Backend | Laravel | 11.x, PHP 8.2+ | Sanctum para tokens. Laravel Sail instalado. |
| BD | MySQL | 8.0 | |
| Prototipo previo | Express + Multer (`Backend/node`) | — | Sigue en el repo, **con `node_modules` versionado (690 archivos) y 2 vídeos `.mkv`**. |

### 3.2 Estructura del repositorio

```
GamingHub/
├── docker-compose.yml            # Compose "raíz" (roto, ver §8)
├── README.md                     # Solo contiene "# GamnigHub"
├── Backend/
│   ├── gaming-hub-laravel/       # API Laravel 11 (+ su propio docker-compose de Sail)
│   └── node/                     # Prototipo Express+Multer abandonado (con node_modules y .mkv en git)
└── Frontend/
    └── gaming-hub/               # Next.js 14
        ├── app/
        │   ├── page.tsx                      # Home: listado de juegos
        │   ├── page copy.tsx                 # ⚠️ Plantilla antigua con API key en claro
        │   ├── layout.tsx                    # Metadata por defecto ("Create Next App")
        │   ├── games/[gameId]/page.tsx       # Ficha de juego + logros + vídeos (todo en un archivo, 386 líneas)
        │   ├── uploadVideo/page.tsx          # Subida (?gameId=), sin enlace desde la UI
        │   ├── listVideos/page.tsx           # Listado de todos los vídeos, sin enlace desde la UI
        │   ├── videos/[videoId]/page.tsx     # Un vídeo
        │   ├── components/gameCard/gameCard.component.tsx
        │   └── hooks.tsx, store.tsx          # Redux sin usar
        └── Dockerfile
```

### 3.3 Ramas

| Rama | Último commit | Nota |
|---|---|---|
| `main` | `d78879c` (2024-09-21) | **11 commits por detrás de `develop`.** No refleja el estado real. |
| `develop` (**base de trabajo**) | `01b3d4f` (2025-02-23) | Rama analizada. |
| `gameAchievments` | `01b3d4f` | Igual que `develop`. Se puede borrar. |
| `materialUI_installation` | `061bdb8` (2025-06-21) | **5 commits por delante de `develop`, sin integrar.** Añade MUI 7, `AchievementCard`, `ErrorPopup`/`SuccessPopup`, `gameInterfaces.ts`, `services/` (con un `useFetch` que **rompe la ficha de juego**, porque se llama dentro de `useEffect`), un rediseño de la ficha (desarrolladores, rating) y `uploadVideo/[uploadVideoId]` con un botón "Upload Video" en la ficha. **Se recomienda no mergearla**: hay que recuperar sus ideas a través de las specs (p. ej. `specDesignSystem`). |
| `playVideo`, `uploadVideos`, `uploadVideoInGame`, `projectRefactoring`, `laravelSailInstallation` | antiguas | Ya integradas en `develop`. Se pueden borrar. |

---

## 4. Qué hace hoy (por pantalla)

| Ruta | Archivo | Qué hace | Estado |
|---|---|---|---|
| `/` | `app/page.tsx` | Pide `GET api.rawg.io/api/games` (20 por página) desde el navegador. Pinta `GameCard` (imagen, nombre, plataformas, fecha). Botón "Load More" que usa `data.next`. Elimina duplicados por `id`. | 🟢 con fallos de layout |
| `/games/[gameId]` | `app/games/[gameId]/page.tsx` | Pide detalle del juego, "additions" (DLC), logros (con lógica de 10/20/más) y vídeos del backend (`POST /api/listVideosGame`). Muestra portada, nombre, fecha, descripción con "Read more", ediciones, vídeos y logros. | 🟡 frágil (§7.2 F1) |
| `/uploadVideo?gameId=X` | `app/uploadVideo/page.tsx` | Formulario (título, descripción, fecha deshabilitada, fichero) que hace `POST multipart` a `/api/uploadVideo` con `creator=1` fijo. Lee `gameId` con `useSearchParams`. | 🟡 sin enlace, sin auth, rompe el build |
| `/listVideos` | `app/listVideos/page.tsx` | Lista todos los vídeos (`GET /api/listVideos`) en una cuadrícula; cada tarjeta enlaza a `/videos/[id]`. | 🟡 sin enlace desde la UI |
| `/videos/[videoId]` | `app/videos/[videoId]/page.tsx` | Muestra un vídeo (`POST /api/returnVideo`). | 🟡 texto gris oscuro sobre fondo oscuro |

### 4.1 Endpoints de RAWG que se usan

| Endpoint | Dónde | Uso |
|---|---|---|
| `GET /api/games?key=` | `app/page.tsx:19` | Listado paginado |
| `GET /api/games/{id}?key=` | `games/[gameId]/page.tsx:87` | Detalle |
| `GET /api/games/{id}/additions?key=` | `games/[gameId]/page.tsx:111` | DLC/ediciones (en la UI se etiquetan como "EDITIONS") |
| `GET /api/games/{id}/achievements?key=&page=` | `games/[gameId]/page.tsx:131` | Logros paginados (10 por página) |

### 4.2 API actual del backend Laravel (`routes/api.php`)

| Método | Ruta | Controlador | Entrada | Salida | Problemas |
|---|---|---|---|---|---|
| POST | `/api/signupAdmin` | `AdminController@signupAdmin` | name, surname, secondSurname, username, email, password(+confirmation) | `{message,status,isRegistered}` | Protegida por middleware `admin`, que **no está registrado**: la ruta da 500. |
| POST | `/api/loginAdmin` | `AdminController@loginAdmin` | email, password | `{message, token, isLoggedIn}` | Sin pantalla en el front. |
| POST | `/api/uploadVideo` | `VideoController@uploadVideo` | multipart: video_data, creator, game, title, description, date | `{message,status,isUploaded,data}` | Sin auth; el cliente decide `creator` y `date`; filtra `$e->getMessage()`. |
| GET | `/api/listVideos` | `listVideos` | — | `Video[]` | Sin paginación. |
| POST | `/api/listVideosGame` | `listVideosGame` | `{gameId}` | `Video[]` **o** `{message}` si está vacío | Lectura por POST; respuesta con dos formas distintas. |
| POST | `/api/returnVideo` | `returnVideo` | `{videoId}` | `Video` o 404 | Lectura por POST. |

### 4.3 Modelo de datos (migraciones)

| Tabla | Campos relevantes | Observaciones |
|---|---|---|
| `users` | name, surname, secondSurname, username, email, **profileImage (binary, NOT NULL)**, **followers (int, NOT NULL)**, password | Pensada como "creador de contenido". Ni el seeder ni la factory rellenan los campos obligatorios, así que `db:seed` falla. |
| `admins` | name, surname, secondSurname, username, email (unique), password | Guard `admin` con driver `session`, y tokens Sanctum. |
| `content_creators` | — | Migración **comentada**: el concepto se movió a `users`. |
| `videos` | video_data (**binary**, guarda una ruta), creator (FK → users), title, description, game (id RAWG), date, video_path (URL), likes/dislikes (**string**) | **No hay `achievement_id`**: el vídeo cuelga del juego, no del logro. |
| `comments` | video_id (FK), author (string), comment, softDeletes | Sin uso. |
| `personal_access_tokens` | Sanctum | |

---

## 5. Roles: qué hay realmente

Respondiendo a la duda de si "solo puede subir vídeos un Admin o un Creador de contenido":

- **Lo que se diseñó:** dos actores. `Admin` (tabla propia, registro y login con token Sanctum) y **Creador de contenido** (primero una tabla `content_creators` y luego fusionado en `users` con `profileImage` y `followers`). `videos.creator` es una FK a `users`: **la intención era que los vídeos los subieran creadores de contenido**.
- **Lo que existe hoy:** **nadie está autenticado y cualquiera puede subir vídeos.** El frontend manda `creator = 1` fijo (`app/uploadVideo/page.tsx:16,48`), y si no existe el usuario 1 la FK hace fallar la subida.
- **Propuesta (pendiente de que la confirmes, ver §12):**

| Rol | Puede |
|---|---|
| Visitante (anónimo) | Navegar juegos, logros y ver vídeos |
| Usuario registrado | Lo anterior + valorar y comentar vídeos, marcar logros como conseguidos/favoritos |
| Creador de contenido | Lo anterior + subir/editar/borrar **sus** vídeos de logros |
| Administrador | Moderar (ocultar/borrar vídeos y comentarios), gestionar roles |

---

## 6. Lo que hace bien

1. **La idea y el dominio están claros**: RAWG da juegos y logros, y la app añade el contenido de la comunidad, que es el valor real.
2. **TypeScript en modo `strict`** y el proyecto compila sin errores de tipos (`tsc --noEmit` limpio).
3. **App Router con rutas dinámicas** bien planteadas (`/games/[gameId]`, `/videos/[videoId]`).
4. **Paginación incremental** en el listado de juegos y en los logros, usando el `next` que devuelve RAWG, con deduplicación por `id` (`app/page.tsx:45-51`).
5. **Lógica de carga de logros pensada**: si hay hasta 20 los trae todos, y si hay más muestra "cargar más" (`games/[gameId]/page.tsx:139-158`).
6. **Sanitizado de HTML** de la descripción con DOMPurify antes de renderizarla (sin `dangerouslySetInnerHTML`).
7. **Primer componente extraído** (`GameCard`) y diseño oscuro con gradientes en la ficha de juego.
8. En el backend, **la subida de vídeo es transaccional** y borra el fichero si falla el guardado en BD; **las contraseñas se hashean**; se validan tipo y tamaño de fichero.
9. **Commits en pequeño y por funcionalidad**, con mensajes descriptivos.

---

## 7. Lo que hay que arreglar

Prioridad: **P0** = bloqueante o de seguridad, **P1** = importante para la funcionalidad central, **P2** = calidad/mantenibilidad, **P3** = pulido.

### 7.1 Seguridad (P0)

| # | Problema | Dónde | Acción |
|---|---|---|---|
| S1 | **API key de RAWG en claro** y versionada en git | `app/page copy.tsx:14` | Borrar el archivo y **rotar la key** en RAWG (está en el historial). |
| S2 | **Contraseña de MySQL, host y usuario de un servidor externo** en texto plano | `docker-compose.yml` (raíz), l. 27-44 | Moverlos a `.env` (fuera de git) y **cambiar la contraseña** si sigue en uso. |
| S3 | La API key de RAWG llega al navegador (`NEXT_PUBLIC_RAWG_API_KEY`) | `app/page.tsx`, `games/[gameId]/page.tsx` | Llamar a RAWG **solo desde el servidor** (Server Components / Route Handlers o el nuevo backend Node). |
| S4 | Subida de vídeos **sin autenticación**; el cliente decide `creator` y `date` | `app/uploadVideo/page.tsx:48-56`, `VideoController.php:23-30` | El backend debe tomar el autor del token y la fecha del servidor. |
| S5 | La API devuelve el mensaje interno de la excepción | `VideoController.php:81` | Errores genéricos al cliente y detalle solo en el log. |
| S6 | Next.js 14.2.4 con vulnerabilidades publicadas | `package.json` | Actualizar como mínimo al último 14.2.x y planificar el salto a la versión mayor estable. |

### 7.2 Frontend

| # | Prio | Problema | Dónde |
|---|---|---|---|
| F1 | **P0** | **`next build` falla por dos motivos:** (a) `next lint` da 1 error (comilla `'` sin escapar en "There's no available achievements"); (b) `useSearchParams()` no está envuelto en `<Suspense>`, así que falla el prerender de `/uploadVideo`. | `games/[gameId]/page.tsx:380`, `app/uploadVideo/page.tsx:11` |
| F2 | **P0** | **Un solo estado `error` tumba toda la ficha**: `if (error) return <p>…</p>`. Si Laravel no está levantado, falla `listVideosGame` y desaparecen también el juego y los logros, aunque RAWG haya respondido bien. | `games/[gameId]/page.tsx:194` |
| F3 | P1 | **Los vídeos no están ligados a logros**: cada logro es solo nombre, imagen y descripción, sin vídeos ni opción de subirlos. Es justo el punto fuerte de la app. | `games/[gameId]/page.tsx:340-366` |
| F4 | P1 | **No hay forma de llegar a la subida de vídeos** desde la UI (`/uploadVideo?gameId=X` hay que escribirlo a mano). `Link` se importa en la ficha, pero no se usa. | `games/[gameId]/page.tsx` |
| F5 | P1 | No hay **variables de entorno documentadas** (`.env.example`) ni `.env.local`: sin ellas RAWG responde 401 y la URL del backend es `undefined`. | raíz del front |
| F6 | P1 | **Crash con datos nulos de RAWG**: `platforms.sort` (`platforms` puede ser `null`); `background_image` nulo deja la imagen rota; `released` nulo se muestra vacío. | `gameCard.component.tsx:72`, `games/[gameId]/page.tsx:226-238` |
| F7 | P1 | `listVideosGame` devuelve un objeto `{message}` cuando no hay vídeos y el front lo guarda como si fuera un array (funciona de casualidad porque `.length` es `undefined`). | `games/[gameId]/page.tsx:182-183` |
| F8 | P1 | **Todo es `"use client"`**: no hay SSR de datos, ni SEO, ni caché. Hay peticiones en cascada (detalle → vídeos → logros). | todas las páginas |
| F9 | P1 | No hay **autenticación** en el front (ni login, ni sesión, ni rutas protegidas). | — |
| F10 | P2 | **Tipos duplicados e inconsistentes**: `Video` está definido 3 veces con campos distintos (`creator` frente a `content_creator_id`, `video_data: File`…); `params: { [key: string]: string }` es demasiado laxo. | `games/[gameId]/page.tsx`, `listVideos/page.tsx`, `videos/[videoId]/page.tsx` |
| F11 | P2 | `fetch` directo en los componentes con URLs de RAWG y del backend construidas a mano y repetidas. No hay una capa de servicios. | varias |
| F12 | P2 | **Ficha de juego monolítica** (386 líneas): logros, ediciones y vídeos están en línea, sin componentes. El spinner SVG está copiado en la home y en la ficha. | `games/[gameId]/page.tsx`, `app/page.tsx` |
| F13 | P2 | **Código muerto**: `page copy.tsx`, Redux (`store.tsx`, `hooks.tsx`) sin Provider, estados que no se usan (`showModal`, `selectedGame` en la home; `videoTitle`, `uploadStatus`… en `listVideos`), imports sin uso, `console.log` por todas partes. | varias |
| F14 | P2 | **Layout de la home**: cada `GameCard` va envuelta en su propio `flex` con `w-1/5`, así que sale **una tarjeta por fila** en vez de una cuadrícula. | `app/page.tsx:80-91`, `gameCard.component.tsx` |
| F15 | P2 | La ordenación de plataformas no hace nada: RAWG devuelve "PlayStation 5" y no "PlayStation", así que `indexOf` vale -1. Además `.sort()` muta las props. Conviene usar `parent_platforms`. | `gameCard.component.tsx:33-84` |
| F16 | P2 | Se usa `<img>` en lugar de `next/image`; `images.domains` está obsoleto (hay que usar `remotePatterns`). Los iconos de logro se pintan a `w-full max-w-md` (enormes). | varios, `next.config.mjs`, `games/[gameId]/page.tsx:352-356` |
| F17 | P2 | `type="video/mp4"` fijo aunque se acepten `.mkv/.avi/.mov/.flv` (muchos navegadores no reproducen MKV/AVI/FLV). | `games/[gameId]/page.tsx:313`, `videos/...:66`, `listVideos/...:96` |
| F18 | P2 | Sin `loading.tsx`, `error.tsx` ni `not-found.tsx`. | `app/` |
| F19 | P2 | **Sin tests**, sin Prettier, sin script de `typecheck`, sin CI. | — |
| F20 | P2 | **No hay sistema de diseño**: solo Tailwind con clases repetidas, sin componentes de UI comunes (botón, tarjeta, aviso, estado vacío). | — |
| F21 | P3 | Formulario de subida: `id` duplicados, `label` sin `htmlFor`, sin estilos, sin barra de progreso, sin validación de tamaño en cliente y sin redirección al terminar. | `app/uploadVideo/page.tsx` |
| F22 | P3 | Metadata por defecto ("Create Next App"), `lang="en"` e idioma de la UI mezclado (inglés y "No hay videos"). | `layout.tsx`, varias |
| F23 | P3 | `globals.css` aplica el degradado claro/oscuro de la plantilla y choca con las páginas oscuras. Texto `text-gray-700` sobre fondo oscuro (descripciones de vídeo). Fondo `bg-red-500` de depuración en la portada. | `globals.css`, `games/[gameId]/page.tsx:225,318`, `videos/...:71` |
| F24 | P3 | La sección "EDITIONS" muestra realmente `/additions` (DLC y expansiones). | `games/[gameId]/page.tsx:261-298` |
| F25 | P3 | No se aprovecha `description_raw` de RAWG (texto plano), que evitaría tener que sanitizar. No se muestra el `percent` de rareza de los logros, ni los desarrolladores ni el rating en la ficha, ni el rating en la tarjeta. | `games/[gameId]/page.tsx`, `gameCard.component.tsx` |
| F26 | P3 | No hay navegación (header/menú) ni atribución a RAWG (la exigen sus términos de uso). | `layout.tsx` |

### 7.3 Backend Laravel (inventario para la migración)

> No merece la pena arreglarlo a fondo si se va a migrar, pero sirve como lista de errores **que no hay que repetir** en Node.

| # | Problema |
|---|---|
| B1 | El middleware `admin` no está registrado en `bootstrap/app.php`, así que `POST /api/signupAdmin` da 500 ("Target class [admin] does not exist"). Además, el registro de admins no debería ser un endpoint público. |
| B2 | Lecturas por `POST` (`listVideosGame`, `returnVideo`) en lugar de `GET /games/{id}/videos` y `GET /videos/{id}`. |
| B3 | Respuestas con formas distintas según el caso (array u objeto) y campos `status` duplicados dentro del cuerpo. |
| B4 | `videos.video_data` es `binary` pero guarda una ruta; `likes/dislikes` son `string`; no hay `achievement_id`. |
| B5 | `users` exige `profileImage` y `followers` NOT NULL, así que el seeder y la factory fallan y no se puede crear el usuario 1 del que depende la subida. |
| B6 | El modelo `Video` no tiene `$fillable`, `$casts` ni relaciones. |
| B7 | `creator` se valida como `string` pero es una FK `bigint`. |
| B8 | Los límites de PHP por defecto (`upload_max_filesize`, `post_max_size`) son menores que los 100 MB que permite la validación. |
| B9 | No se ejecuta `storage:link`, así que las URLs `asset('storage/videos/...')` dan 404 si no se hace a mano. |
| B10 | Sin tests reales y sin paginación en `listVideos`. |

### 7.4 Prototipo `Backend/node` (P2)

Es un Express mínimo con Multer (`POST /uploadVideo`, límite de 10 MB, guarda en `videos/`). **No sirve como base** de la migración: no tiene BD, ni auth, ni validación real, y su manejador de errores llama a una función `send` que no existe. Además versiona **690 archivos de `node_modules`** y 2 vídeos `.mkv`. **Se recomienda borrarlo** (en un commit propio) cuando se cree el nuevo backend.

### 7.5 Repositorio y proceso (P2)

- `main` está 11 commits por detrás de `develop`: no hay una rama estable fiable.
- Hay binarios versionados (`.mkv`, `node_modules`). Hay que añadirlos al `.gitignore` y no volver a versionarlos.
- Los `README.md` son los de las plantillas (o uno de una línea).
- No hay `.env.example` en el frontend.
- Hay una rama (`materialUI_installation`) con trabajo sin integrar que diverge de `develop` (§3.3).

---

## 8. Docker: diagnóstico

Hay **dos** `docker-compose.yml` que compiten entre sí: el de la raíz (hecho a mano) y el de Sail en `Backend/gaming-hub-laravel/`.

### 8.1 `docker-compose.yml` (raíz)

| # | Problema | Efecto |
|---|---|---|
| D1 | `volumes: ./frontend:/var/www/html`: la carpeta real es `./Frontend/gaming-hub` y el `WORKDIR` del contenedor es `/app` | El volumen no sirve: no hay hot-reload y se monta una carpeta vacía en una ruta que no se usa. |
| D2 | `volumes: ./backend:/var/www/html` (la carpeta real es `./Backend/gaming-hub-laravel`) | **Sobreescribe con una carpeta vacía** el código copiado en la imagen, así que el backend no arranca. |
| D3 | `DB_HOST` apunta a un servidor externo (el de la escuela) y no al servicio `db` | El contenedor `db` se levanta pero nadie lo usa. |
| D4 | Credenciales en claro (ver S2) y `DB_PASSWORD` vacío en el backend frente a una contraseña en `db` | Inconsistente e inseguro. |
| D5 | Sin `depends_on` ni healthcheck; `version: '3.8'` está obsoleto | Problemas de orden de arranque y avisos. |
| D6 | No se pasan `NEXT_PUBLIC_*` al front | El front no conoce la URL del backend ni la key. |
| D7 | No hay red ni nombres de servicio coherentes (y el navegador necesita `localhost:8000`, no el nombre interno del servicio) | Confusión entre URLs internas y públicas. |

### 8.2 `Frontend/gaming-hub/Dockerfile`

- `FROM node:18`: Node 18 ya no tiene soporte (EOL desde abril de 2025). Hay que usar la LTS actual.
- Ejecuta `npm run dev` dentro de la imagen y no tiene `.dockerignore`, así que copia `node_modules` y `.next` del host.
- No separa las etapas de desarrollo y producción (`next build` + `output: "standalone"`).

### 8.3 `Backend/gaming-hub-laravel/Dockerfile`

- **El DocumentRoot de Apache es `/var/www/html` y no `/var/www/html/public`**: Laravel no se sirve bien.
- `COPY . .` antes de `composer install` impide aprovechar la caché de capas; no hay `.env` ni `APP_KEY`, ni migraciones, ni `storage:link`.
- No ajusta los límites de subida de PHP.

### 8.4 Configuración objetivo (cuando se haga la spec de Docker)

Un único `docker-compose.yml` en la raíz con:

- `web` (Next.js): perfil de desarrollo con bind-mount de `./Frontend/gaming-hub`, `node_modules` en un volumen anónimo y `env_file`.
- `api` (Node.js): bind-mount, `env_file`, `depends_on: db (service_healthy)` y un volumen para los vídeos subidos.
- `db` (MySQL o PostgreSQL) con healthcheck y volumen nombrado.
- Un `.env.example` en la raíz y `.env` fuera de git.
- Opcionalmente un `compose.prod.yml` con builds multi-stage.

---

## 9. Migración del backend a Node.js

### 9.1 Qué hay que portar

1. Autenticación (sustituir Sanctum) y modelo de roles (§5).
2. Gestión de vídeos: subida, almacenamiento, listado, detalle, borrado, **ahora asociados a `(gameId, achievementId)`**.
3. Comentarios y valoraciones (las tablas ya existían).
4. Opcional, pero **recomendado**: hacer de **proxy/caché de RAWG**, para ocultar la key, cachear y respetar los límites de uso.

### 9.2 Recomendaciones (para debatir en su propia spec)

| Tema | Recomendación | Motivo |
|---|---|---|
| Lenguaje | TypeScript | Tipos compartibles con el front |
| Framework | Fastify o NestJS | Validación por esquemas y estructura clara |
| Validación | Zod (esquemas compartidos front/back) | Un único contrato |
| ORM | Prisma o Drizzle | Migraciones versionadas y tipado |
| BD | MySQL 8 (la que ya hay) o PostgreSQL | Continuidad frente a mejores features |
| Ficheros | Disco local en un volumen Docker en desarrollo; almacenamiento compatible con S3 a futuro | Separar el almacenamiento del servidor |
| Auth | JWT de vida corta en **cookie httpOnly** + refresh | Nada de tokens en `localStorage` |
| Contrato | OpenAPI generado desde los esquemas | El front no depende de la implementación |
| Vídeo | Validar MIME real; a futuro, transcodificar a MP4/H.264 (o HLS) | Compatibilidad entre navegadores |

### 9.3 Contrato REST propuesto (borrador)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/api/v1/auth/register` · `/login` · `/logout` · `GET /me` | — / sesión | Autenticación |
| GET | `/api/v1/games?search=&page=` | — | Proxy de RAWG (opcional) |
| GET | `/api/v1/games/:gameId` · `/achievements?page=` | — | Proxy de RAWG (opcional) |
| GET | `/api/v1/games/:gameId/achievements/:achievementId/videos` | — | Vídeos de un logro |
| GET | `/api/v1/games/:gameId/videos/summary` | — | Nº de vídeos por logro (para pintar indicadores) |
| POST | `/api/v1/games/:gameId/achievements/:achievementId/videos` | Creador | Subir vídeo (multipart) |
| GET / PATCH / DELETE | `/api/v1/videos/:videoId` | — / propietario o admin | Detalle / editar / borrar |
| POST / DELETE | `/api/v1/videos/:videoId/reactions` | Usuario | Like/dislike |
| GET / POST | `/api/v1/videos/:videoId/comments` | — / usuario | Comentarios |

Formato de error único: `{ "error": { "code": "VIDEO_NOT_FOUND", "message": "…", "details": {} } }` con el código HTTP correcto.

---

## 10. Qué se podría implementar en el futuro

### Corto plazo (dejarlo funcional)
- Búsqueda de juegos y filtros (plataforma, género, año, orden), con los parámetros `search`, `platforms`, `genres` y `ordering` de RAWG.
- **Vídeos por logro** (la funcionalidad central): subir desde el propio logro, contador de vídeos por logro y reproductor en un modal o en una página propia.
- Login/registro y roles.
- Header con navegación y atribución a RAWG.

### Medio plazo (comunidad)
- Likes/dislikes y ordenar vídeos por utilidad.
- Comentarios en vídeos.
- Perfil de creador de contenido (avatar, vídeos subidos, seguidores).
- Moderación: denunciar vídeos y panel de administración.
- Indicador de **rareza** del logro (`percent` de RAWG) y filtro "logros sin guía".
- Admitir también vídeos de YouTube/Twitch por URL, como alternativa a subir el fichero (más ligero de almacenar).

### Largo plazo
- Seguimiento personal: marcar logros conseguidos, % de completado por juego y "guía hacia el platino".
- Sincronizar logros reales del usuario con Steam (Steam Web API), PSN o Xbox.
- Transcodificación de vídeo (HLS), miniaturas automáticas y CDN.
- Marcas de tiempo dentro del vídeo y guías por pasos con texto e imágenes.
- Notificaciones ("hay una guía nueva para un logro que sigues").
- i18n (es/en/ca), PWA y modo offline para las guías guardadas.
- Gamificación para creadores (insignias, ranking).

---

## 11. Backlog de specs sugerido (orden recomendado)

| # | Spec | Ámbito | Por qué en este orden |
|---|---|---|---|
| 1 | `specHotfixBuild.md` | Front | Que `next build` vuelva a pasar y que la ficha no se caiga entera por un error parcial (F1, F2) |
| 2 | `specSecretsAndEnv.md` | Front, Docker | Rotar claves y crear `.env.example` (S1, S2, F5) |
| 3 | `specProjectCleanup.md` | Front, repo | Código muerto, Redux, `Backend/node`, binarios en git, ramas viejas, tooling (lint, Prettier, typecheck, tests) |
| 4 | `specRawgServerSide.md` | Front | Capa RAWG solo en servidor, tipada y robusta ante nulos (S3, F6, F8, F10, F11) |
| 5 | `specDesignSystem.md` | Front | Instalar e integrar MUI (recuperando ideas de `materialUI_installation`), tema, layout, header, componentes (`AchievementCard`…), estados de carga/vacío/error, atribución a RAWG |
| 6 | `specDockerSetup.md` | Infra | Compose unificado (§8) |
| 7 | `specNodeBackendBootstrap.md` | Back | API Node con el contrato de §9.3 |
| 8 | `specApiClient.md` | Front | Cliente tipado del backend, independiente de la implementación |
| 9 | `specAuthRoles.md` | Front + back | Login, sesión y roles |
| 10 | `specAchievementVideos.md` | Front + back | **La funcionalidad central** (incluye el acceso a la subida desde cada logro, F3 y F4) |
| 11 | `specGameSearch.md` | Front | Búsqueda y filtros |
| 12 | `specVideoReactionsComments.md` | Front + back | Comunidad |

---

## 12. Decisiones pendientes (para ti)

1. **Roles:** ¿te vale la propuesta de §5 (visitante / usuario / creador / admin)? ¿Cualquier usuario puede pedir ser creador o lo asigna un admin?
2. **Fichero o enlace:** ¿los vídeos se suben como fichero, como enlace de YouTube/Twitch, o se aceptan ambos?
3. **RAWG vía backend o vía Next.js:** ¿el nuevo backend Node hace de proxy/caché de RAWG, o lo resuelve Next.js en el servidor? Mientras no exista el backend Node, la constitución fija Next.js en el servidor.
4. **Base de datos:** ¿se mantiene MySQL o se pasa a PostgreSQL?
5. **Rama `materialUI_installation`:** ¿se descarta tal cual (recomendado, recuperando ideas a través de las specs) o quieres integrar algo concreto?
6. **Idioma de la UI:** la constitución fija el español por defecto, con los textos centralizados para poder añadir i18n.
7. **Ubicación del backend Node:** `Backend/gaming-hub-node/`, junto a Laravel hasta completar la migración, y después se archiva Laravel.
