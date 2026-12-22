# Constitución de GamingHub (Frontend)

> **Versión:** 1.0.0 · **Ratificada:** 2026-12-22 · **Última enmienda:** 2026-12-22
>
> Este documento recoge los **principios no negociables** del proyecto. Toda spec, plan, tarea, PR o cambio generado por una persona o por un agente de IA **DEBE** cumplirlos. Si una spec o un fragmento de código contradice esta constitución, manda la constitución, salvo que la excepción esté justificada y registrada (ver §6.3).

---

## 0. Cómo leer este documento

- **DEBE / NO DEBE**: obligatorio. Incumplirlo bloquea el merge.
- **DEBERÍA / NO DEBERÍA**: recomendado. Desviarse exige una justificación escrita en la spec.
- **PUEDE**: opcional.

**Jerarquía documental** (de mayor a menor autoridad):

1. `constitution.md`: principios, el *qué nunca* y el *cómo siempre*.
2. `specs/spec<Nombre>.md`: qué se construye y por qué, plan y tareas de cada funcionalidad.
3. `AGENTS.md`: manual operativo (comandos, convenciones, rutas, trampas conocidas).
4. El código.

Documento de contexto (no normativo): `../../ANALISIS_PROYECTO.md`.

---

## 1. Misión

> **GamingHub ayuda a los jugadores a conseguir los logros y trofeos de sus juegos con guías en vídeo creadas por la comunidad, asociadas a cada logro.**

Los datos de juegos y logros vienen de RAWG. El valor propio de GamingHub es el **contenido de la comunidad ligado a cada logro**. Toda decisión de producto se evalúa con una pregunta: *¿ayuda a que un jugador encuentre más rápido cómo conseguir un logro concreto?*

---

## 2. Principios fundamentales

### Artículo I: Spec antes que código (Spec-Driven Development)

- Ninguna funcionalidad, refactor relevante o cambio de comportamiento visible **DEBE** implementarse sin una spec en estado **Aprobada** (`specs/spec<Nombre>.md`).
- La spec describe primero el **qué y el porqué** (historias, requisitos, criterios de aceptación) y después el **cómo** (plan técnico y tareas).
- Si durante la implementación cambia el comportamiento esperado, **se actualiza la spec antes que el código**.
- Las ambigüedades se marcan como `[NECESITA ACLARACIÓN: …]` y **NO DEBEN** resolverse inventando: se preguntan.
- **Excepción:** los *hotfix* triviales (una errata, una dependencia de seguridad) pueden ir sin spec si el PR explica el motivo.

*Razón:* el proyecto estuvo parado mucho tiempo y su intención se había perdido. Las specs son la memoria del proyecto y el contrato con los agentes de IA.

### Artículo II: El logro es la unidad central del dominio

- Las guías en vídeo **DEBEN** asociarse a un par `(gameId, achievementId)`, con los IDs de RAWG.
- La UI de un juego **DEBE** girar en torno a su lista de logros: desde cada logro se ven sus guías y, si el rol lo permite, se sube una.
- Los vídeos asociados solo al juego son **legado** y no se crean funcionalidades nuevas sobre ese modelo.

*Razón:* es el punto fuerte del producto y lo que lo diferencia de un simple catálogo de RAWG.

### Artículo III: Frontend independiente del backend, mediante un contrato

- El frontend **DEBE** hablar con el backend propio **solo** a través de un cliente tipado en `lib/api/`. Los componentes y las páginas **NO DEBEN** llamar a `fetch` contra el backend directamente.
- La URL base del backend **DEBE** salir de variables de entorno, nunca de literales.
- El contrato (endpoints, cuerpos, respuestas, códigos de error) **DEBE** estar documentado en la spec correspondiente y, cuando exista, en un OpenAPI versionado (`/api/v1`).
- La migración de Laravel a Node.js **NO DEBE** obligar a tocar componentes: solo el cliente de `lib/api/` y, si hace falta, sus esquemas.
- Todas las respuestas de error del backend se normalizan a un único tipo (`ApiError`) antes de llegar a la UI.

*Razón:* el backend se va a reescribir. Si el acoplamiento se queda en una sola capa, la migración no rompe la interfaz.

### Artículo IV: Primero el servidor, y ningún secreto en el cliente

- Las llamadas a RAWG **DEBEN** hacerse **en el servidor** (Server Components, Route Handlers o Server Actions, o a través del backend propio). La clave se llama `RAWG_API_KEY`, **sin** el prefijo `NEXT_PUBLIC_`.
- Los módulos que usen secretos **DEBEN** importar `server-only`.
- Ninguna clave, contraseña, token ni host privado **DEBE** escribirse en el código ni versionarse. Los `.env*` reales están en `.gitignore`; solo se versiona `.env.example`.
- Las páginas **DEBERÍAN** ser Server Components por defecto. `"use client"` se reserva para componentes interactivos pequeños (hojas del árbol).
- Los datos de RAWG **DEBEN** cachearse (`revalidate`) para reducir latencia y consumo de cuota.

*Razón:* hoy la key de RAWG se expone en el navegador y está en el historial de git. Además, renderizar en el servidor mejora el SEO y la primera carga.

### Artículo V: Tipado estricto y validación en los bordes

- TypeScript en modo `strict`. **NO** se permiten `any`, `@ts-ignore` ni `@ts-expect-error` sin un comentario que lo justifique y una referencia a la spec.
- Cada entidad tiene **un único tipo canónico** (`types/`). Está prohibido redefinir `Video`, `Game`, `Achievement`, etc. en cada página.
- Los datos que entran desde fuera (respuestas de RAWG, respuestas del backend, formularios, parámetros de URL) **DEBEN** validarse en tiempo de ejecución con esquemas (Zod), y los tipos **DEBERÍAN** derivarse de esos esquemas.

*Razón:* el código actual tiene tres definiciones distintas de `Video` y confía ciegamente en RAWG, que devuelve campos nulos.

### Artículo VI: Robustez y estados explícitos

- Toda vista que dependa de datos remotos **DEBE** contemplar los estados **cargando, vacío, error y éxito**, con UI específica para cada uno.
- Los campos opcionales o nulos de RAWG (`released`, `background_image`, `rating`, `platforms`, `description`…) **NUNCA DEBEN** provocar una excepción en el render.
- Cada segmento de ruta relevante **DEBE** tener `loading.tsx`, `error.tsx` y, cuando aplique, `not-found.tsx`.
- Los errores se muestran con mensajes comprensibles para el usuario. Los detalles técnicos van a la consola o al logger, nunca a la UI.

### Artículo VII: Un único sistema de diseño, accesible

- **MUI es la librería de componentes** (botones, inputs, diálogos, tarjetas, avisos, spinners), con **un único tema** (oscuro por defecto) definido en `theme/`. Se instala e integra en `specDesignSystem`. Hasta entonces **no se añade** ninguna otra librería de componentes.
- **Tailwind se usa solo para el layout** (espaciado, grid, flex, responsive). **NO** se recrean con Tailwind componentes que ya existen en MUI, ni se pegan SVGs a mano para spinners o iconos (se usa `@mui/icons-material`).
- Los componentes reutilizables viven en `components/` y no repiten markup que ya existe en otro sitio.
- Accesibilidad: objetivo **WCAG 2.1 AA**. Esto implica `label` asociados a sus inputs, `alt` descriptivos, foco visible, contraste suficiente, navegación con teclado y `lang` correcto en `<html>`.
- Las imágenes van con `next/image` y se configuran los dominios en `remotePatterns`.
- Todas las páginas que muestran datos de RAWG **DEBEN** incluir la atribución a RAWG con un enlace activo, como exigen sus términos de uso.

### Artículo VIII: Seguridad y control de acceso

- **El backend es la autoridad.** El frontend solo oculta o muestra UI según el rol; nunca es la barrera de seguridad.
- El autor de un vídeo, su fecha y cualquier dato de autoría **DEBEN** venir de la sesión en el servidor, nunca del formulario.
- Los tokens de sesión **DEBEN** guardarse en **cookies httpOnly**. Está prohibido guardar tokens en `localStorage` o `sessionStorage`.
- Las subidas se validan en el cliente (tipo y tamaño) solo como ayuda al usuario; la validación real la hace el servidor.
- Nunca se renderiza HTML externo sin sanitizar. Se prefiere texto plano (`description_raw` de RAWG).
- Las dependencias con vulnerabilidades conocidas de severidad alta o crítica **DEBEN** actualizarse antes de cualquier release.

### Artículo IX: Calidad verificable

- Un PR solo se integra si **pasan** `lint`, `typecheck`, `test` y `build`.
- Cada criterio de aceptación de una spec **DEBE** tener al menos un test que lo verifique:
  - unitarios y de componentes con **Vitest + React Testing Library**,
  - flujos críticos (ver juego → ver logro → ver vídeo; subir vídeo) con **Playwright**,
  - RAWG y el backend se simulan con **MSW**. Los tests **NO DEBEN** llamar a servicios reales.
- Un bug corregido **DEBERÍA** venir con un test que lo habría detectado.

### Artículo X: Simplicidad e incrementalidad

- **YAGNI:** no se añade nada que no pida una spec aprobada.
- Toda **dependencia nueva** se justifica en el plan técnico de la spec (qué resuelve y qué alternativas se descartaron).
- El código muerto, los archivos duplicados (`page copy.tsx`), los bloques comentados y las dependencias sin uso **se eliminan**, no se acumulan.
- **Una spec = una rama = uno o varios PR pequeños.** Un PR no mezcla funcionalidades de specs distintas.

---

## 3. Restricciones técnicas

| Ámbito | Decisión vigente |
|---|---|
| Framework | Next.js con **App Router** (la versión mayor la fija cada spec de actualización; nunca una versión con CVE de severidad alta conocida) |
| Lenguaje | TypeScript `strict` |
| Runtime | Node.js **LTS activa** (la misma en local, Docker y CI) |
| Gestor de paquetes | `npm` (se versiona `package-lock.json`) |
| UI | MUI (componentes y tema; se instala en `specDesignSystem`) + Tailwind (layout) |
| Estado del servidor | Server Components y `fetch` con caché de Next. En el cliente, TanStack Query si una spec lo justifica |
| Estado global del cliente | Solo si una spec lo justifica (p. ej. la sesión). Redux Toolkit se retira mientras no haya un caso de uso |
| Validación | Zod |
| Tests | Vitest, React Testing Library, MSW y Playwright |
| Datos externos | RAWG (`https://api.rawg.io/api`), siempre desde el servidor y con atribución |
| Backend propio | REST `/api/v1`. Implementación actual: Laravel (**congelado**, sin funcionalidades nuevas). Implementación objetivo: Node.js |
| Idiomas | Identificadores y código en **inglés**. Comentarios, specs y docs en **español**. UI en **español** por defecto, con los textos centralizados para poder añadir i18n |
| Contenedores | Docker Compose para el entorno local completo (front, API y BD) |

### Variables de entorno (contrato)

| Variable | Ámbito | Descripción |
|---|---|---|
| `RAWG_API_KEY` | Servidor | Clave de RAWG. **Nunca** con el prefijo `NEXT_PUBLIC_` |
| `API_BASE_URL` | Servidor | URL del backend vista desde el servidor de Next (en Docker: nombre del servicio) |
| `NEXT_PUBLIC_API_BASE_URL` | Cliente | URL del backend vista desde el navegador (solo si hay llamadas desde el cliente) |

Toda variable nueva **DEBE** añadirse a `.env.example` y a esta tabla, mediante una enmienda PATCH.

---

## 4. Flujo de desarrollo (SDD)

```
 1. Especificar ─► 2. Aclarar ─► 3. Planificar ─► 4. Desglosar tareas ─► 5. Implementar ─► 6. Verificar ─► 7. Cerrar
   (qué/porqué)    (dudas)       (cómo + check     (T001…, [P]            (test primero    (criterios      (estado
                                  constitucional)   paralelizables)        cuando aplique)  de aceptación)  Implementada)
```

1. **Especificar:** se crea `specs/spec<Nombre>.md` con la plantilla de `AGENTS.md` (estado `Borrador`).
2. **Aclarar:** se resuelven todos los `[NECESITA ACLARACIÓN]` con el responsable del producto.
3. **Planificar:** plan técnico y **comprobación constitucional** (una casilla por artículo). Las desviaciones van al "Registro de complejidad" de la spec. La spec pasa a **Aprobada**.
4. **Tareas:** lista numerada (`T001`, `T002`…), marcando con `[P]` las que pueden hacerse en paralelo. Cada tarea apunta a archivos concretos.
5. **Implementar:** en la rama `feature/<nombre-spec>`. La spec pasa a **En implementación**.
6. **Verificar:** cada criterio de aceptación tiene su test y todo el pipeline de calidad pasa (Artículo IX).
7. **Cerrar:** la spec pasa a **Implementada** y se anota el PR en su historial.

**Estados de una spec:** `Borrador` → `Aprobada` → `En implementación` → `Implementada` · (`Obsoleta` si otra la sustituye, indicando cuál).

### Definition of Ready (una spec puede implementarse si…)
- [ ] No quedan `[NECESITA ACLARACIÓN]`.
- [ ] Todas las historias tienen criterios de aceptación en formato Dado/Cuando/Entonces.
- [ ] El contrato de API (si lo hay) está definido.
- [ ] La comprobación constitucional está completa.
- [ ] Las tareas están desglosadas.

### Definition of Done (una spec está terminada si…)
- [ ] Todos los criterios de aceptación pasan con tests automáticos.
- [ ] `lint`, `typecheck`, `test` y `build` están en verde.
- [ ] Los estados cargando/vacío/error están implementados (Artículo VI).
- [ ] No se ha introducido ningún secreto ni ningún `any` sin justificar.
- [ ] La documentación afectada (`AGENTS.md`, `.env.example`, contrato de API) está actualizada.
- [ ] La spec está en estado `Implementada` con un enlace al PR.

---

## 5. Decisiones fundacionales

| ID | Decisión | Estado |
|---|---|---|
| DF-01 | Se adopta Spec-Driven Development con specs en `specs/spec<Nombre>.md` | Vigente |
| DF-02 | Los vídeos se asocian a `(gameId, achievementId)` | Vigente |
| DF-03 | RAWG se consume solo desde el servidor. Mientras no exista el backend Node, desde Next.js (Route Handlers / Server Components). Si el backend Node pasa a hacer de proxy, se enmienda esta decisión | Vigente |
| DF-04 | Laravel queda congelado: solo se corrigen bloqueos hasta que la API Node lo sustituya con el mismo contrato `/api/v1` | Vigente |
| DF-05 | MUI para componentes y tema; Tailwind solo para layout. La rama `materialUI_installation` no se mergea: sus ideas se recuperan a través de `specDesignSystem` | Vigente |
| DF-08 | `develop` es la rama de integración; `main` solo recibe versiones estables de `develop` | Vigente |
| DF-06 | Roles: Visitante, Usuario, Creador de contenido, Administrador (ver `ANALISIS_PROYECTO.md` §5) | **Propuesta: pendiente de confirmar** |
| DF-07 | Formato de los vídeos: subida de fichero y/o enlace externo (YouTube/Twitch) | **Pendiente** |

---

## 6. Gobernanza

### 6.1 Supremacía
Esta constitución prevalece sobre cualquier otra práctica, guía o costumbre del proyecto. `AGENTS.md` y las specs **NO DEBEN** contradecirla.

### 6.2 Enmiendas
- Una enmienda se propone en un PR que modifica solo este archivo (y, si hace falta, los documentos que dependen de él), explicando el **motivo** y el **impacto** en las specs existentes.
- Se versiona con **SemVer**:
  - **MAJOR:** se elimina o redefine un principio de forma incompatible.
  - **MINOR:** se añade un principio o sección, o se amplía de forma material.
  - **PATCH:** aclaraciones, redacción, erratas o variables de entorno nuevas.
- Al aprobarla se actualizan la cabecera (versión y fecha de enmienda) y el **historial** (§7).

### 6.3 Excepciones
Si una spec necesita saltarse un principio, **DEBE** registrarlo en su sección "Registro de complejidad" indicando el artículo afectado, el motivo, la alternativa más simple que se descartó y por qué, y el plan para volver a cumplirlo (si aplica). Una excepción sin registrar es un defecto.

### 6.4 Cumplimiento
- Cada spec incluye una **comprobación constitucional** antes de pasar a `Aprobada`.
- Cada revisión de PR (humana o de IA) verifica explícitamente los Artículos III, IV, V, VI y VIII.
- Los agentes de IA **DEBEN** negarse a implementar un cambio que viole la constitución y deben señalar el conflicto en vez de rodearlo.

---

## 7. Historial de enmiendas

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-12-22 | Ratificación inicial tras el análisis del proyecto |
