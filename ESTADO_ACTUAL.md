# Estado actual del sistema — MDZ Muebles

> Este documento se actualiza cada vez que se implementa o modifica algo relevante en el backend o el frontend. Sirve como fuente de verdad del estado del proyecto para retomar trabajo sin tener que releer todo el código.

Última actualización: 2026-11-05

---

## 1. Arquitectura general

- **Backend**: Java 17, Spring Boot 3.2.3, Spring Data JPA/Hibernate (`ddl-auto=validate`, el esquema lo maneja Flyway), Spring Security con JWT, Spring Mail.
  Ruta: `c:\Users\Pablo\Desktop\Desarrollo\MDZMuebles\BackEnd\MDZBackEnd`
- **Frontend**: React + TypeScript + Vite, React Router, React Bootstrap, Formik + Yup, react-toastify.
  Ruta: `c:\Users\Pablo\Desktop\Desarrollo\MDZMuebles\FrontEnd\MDZFrontEnd`
- **Base de datos**: PostgreSQL 16 (Docker, `compose.dev.yaml`, `localhost:5436`, base/usuario/clave `mdzmueblesbd`/`mdz`/`mdz`). Migraciones con Flyway en `src/main/resources/db/migration/`.
- **Mail de desarrollo**: Mailpit (SMTP fake) vía Docker. UI web: `http://localhost:8125`. SMTP en puerto `1125` (remapeado por conflicto con otro proyecto en la misma máquina).
- **Orquestación local**: `npm run dev` (script `scripts/dev.js`) levanta Docker (PostgreSQL + Mailpit) y después `mvnw spring-boot:run -Dspring-boot.run.profiles=local`.
- **Ramas** (desde 2026-11-07, en los dos repos): `master` = producción (protegida: solo por PR con el check `build` en verde; Render y Cloudflare Pages despliegan desde acá) y `develop` = rama de trabajo. Flujo: commitear en `develop`, PR `develop → master` con "Create a merge commit", y después `git pull origin master` en `develop`. La vieja `develop` se borró y `deploy` se renombró a `develop`.

---

## 2. Entidades principales (backend)

### Mueble
- Campos: `nombreMueble`, `colorMueble`, `descripcion`, `fechaAltaMueble`, `fechaModificacionMueble`, `fechaBajaMueble`.
- `linkInstagram` (opcional), `linkFacebook` (opcional) — **NUEVO** (2026-10-03): links directos a publicaciones en redes sociales. No requeridos al crear, editables después.
- Relación `ManyToOne` con `Categoria`.
- Relación `OneToMany` con `MuebleImagenes` (galería de imágenes, una marcada como portada vía `esPortada`).
- Ya NO tiene: `dimension`, `precio`, `tipoMadera` (eliminados en el refactor de Consulta).

### Categoria
- ABM simple con alta/baja/modificación.

### Cliente
- Campos: `nombreCliente`, `apellidoCliente`, `telefonoCliente`, `mailCliente`, fechas de alta/modificación/baja.
- Ya NO tiene `estadoCliente` (eliminado en el refactor de Consulta).

### Consulta (reemplaza a la vieja `SolicitarVisita`)
- Campos: `mensajeConsulta`, `fechaHoraAltaConsulta`, `fechaHoraModificacionConsulta`.
- `respuesta` (TEXT, opcional): texto de respuesta del admin a la consulta.
- Relación `ManyToOne` con `Cliente` (obligatoria: se crea un cliente al llenar el formulario).
- Relación `ManyToOne` con `Mueble` (**opcional**, `nullable = true`): si es `null` es una consulta general (ej. formulario de contacto de la Home); si tiene mueble, es una consulta puntual sobre ese producto.

### Usuario
- Login admin con JWT (access + refresh token).

---

## 3. Funcionalidades implementadas

### 3.1 Catálogo público
- Listado paginado de muebles por categoría o completo.
- Filtro/búsqueda por nombre o color.
- Vista de detalle de mueble (`ViewMueble`) con galería de imágenes y categorías relacionadas (links a `/catalogo` con el estado de la categoría preseleccionada).
- Formulario de consulta sobre un mueble puntual (crea `Cliente` + `Consulta` asociada a ese mueble).

### 3.2 Home
- Hero con carrusel de imágenes rotativo (bug de "la imagen deja de verse después de mucho tiempo" **resuelto**: se cambió el remount vía `key` por reinicio de animación vía `ref` + reflow, evitando el memory/DOM churn).
- Formulario de contacto general (crea `Cliente` + `Consulta` **sin** mueble asociado).

### 3.3 Panel de administración — Categorías y Muebles (`AbmCategoriaTabla`)
- ABM de categorías (alta, edición, baja lógica, listado con filtro de dadas de baja).
- ABM de muebles por categoría: alta (con carga de imágenes y selección de portada), edición, baja lógica, gestión de imágenes (agregar/eliminar/cambiar portada), búsqueda por nombre.
- Columna **"Redes"** (**NUEVO**, 2026-10-03): íconos de Instagram/Facebook que aparecen solo si el mueble tiene el link cargado. Al hacer clic se copia el link al portapapeles (no se abre la red social), con feedback visual (check verde momentáneo).
- Formulario de alta/edición de mueble: incluye ahora dos campos opcionales "Link de Instagram" y "Link de Facebook" (con validación de formato URL solo si se completan).

### 3.4 Panel de administración — Consultas (`AdministrarSolicitud`)
- Reemplaza al viejo módulo "Solicitar Visita".
- Dos pestañas: "Consultas de Muebles" (con `mueble` asociado) y "Consultas Generales" (sin mueble).
- Columna "Respuesta" con badge: `Pendiente` (ámbar) / `Respondida` (verde).
- Acciones por fila:
  - "Ver mueble" (solo si la consulta tiene mueble asociado): modal con datos e imagen del mueble consultado.
  - "Responder" / "Ver respuesta": modal para escribir y enviar una respuesta por mail (SMTP de prueba vía Mailpit) y guardarla en la consulta. Si el envío de mail falla, no se persiste la respuesta (el mail se manda antes de guardar).
- Búsqueda por nombre de cliente, paginado.

### 3.5 Autenticación
- Login con JWT (access + refresh token), perfil de usuario, rutas protegidas para el panel admin.

---

## 4. Decisiones de diseño relevantes

- **Consulta.mueble es opcional**: permite soportar tanto consultas puntuales sobre un producto del catálogo como consultas generales de contacto, sin duplicar entidades.
- **Respuesta a consulta**: se envía por mail ANTES de persistir en la base — si el SMTP falla, no queda una respuesta "fantasma" guardada sin haber llegado al cliente.
- **SMTP de desarrollo**: Mailpit (no Gmail), para no mandar mails reales mientras se prueba. Cambiar a un proveedor real es solo cuestión de reemplazar las 4 propiedades `spring.mail.*` en `application-local.properties` (ya documentado ahí mismo con comentario).
- **Links de redes sociales del mueble**: se decidió que el ícono en la tabla admin copie el link al portapapeles en vez de abrir la red social directamente (pedido explícito del usuario).

---

## 5. Problemas conocidos resueltos recientemente

- Bug de imágenes del hero que dejaban de renderizar tras mucho tiempo → resuelto (ver 3.2 Home).
- Catálogo mobile quedando tapado detrás del header fijo → resuelto ajustando `body { padding-top }` en los breakpoints `≤767.98px` y `≤991.98px` de `Header.css` para que coincida con la altura real del stack topbar+navbar.
- Botón "Mi Perfil" pegado a la izquierda en mobile (en vez de alineado a la derecha) → resuelto con `.topbar-social { margin-left: auto; }` dentro del media query mobile.
- Badge "Pendiente" con estilo gris apagado → cambiado a estilo ámbar (`bg-warning`) ya existente en el CSS.
- Bug preexistente en `obtenerImagenesMueble` que devolvía forma de respuesta inconsistente (objeto en vez de array cuando no había imágenes) → corregido.

---

## 5.1 Datos de prueba (seed)

`src/main/java/com/Capinteria/carpinteria/Seed/DataSeeder.java` — carga 98 muebles con fotos reales en 8 categorías (Cama, Lavatorios, Cocinas, Placares, Escritorios, Estantes, Bibliotecas, Racks), leyendo `src/main/resources/seed/muebles/` (`catalogo.csv` más un JPG por mueble).

- Solo se activa con el perfil `seed`: `mvnw spring-boot:run "-Dspring-boot.run.profiles=local,seed"`.
- Es idempotente: saltea los muebles que ya existen con el mismo nombre en su categoría. Correrlo de nuevo no duplica datos.
- Reutiliza categorías existentes por nombre si ya estaban creadas (no crea duplicados).
- Las fotos son de Wikimedia Commons, con autor y licencia en `seed/muebles/CREDITOS.md`. Son datos de prueba: algunas licencias exigen atribución, así que hay que revisarlas antes de usarlas en producción. Las fotos no son productos de MDZ; nombre, color y descripción son inventados a partir de cada foto.
- Las 104 placeholders del seeder anterior siguen en la base local: esta versión ya no las genera, pero tampoco las borra.
- Verificado (2026-11-01): 98 muebles creados con imagen en la base local.

---

## 6. Convenciones de trabajo con el usuario

- Commitear al terminar cada tarea/feature (no amontonar cambios sin commitear).
- Este archivo (`ESTADO_ACTUAL.md`) se debe mantener actualizado a medida que se implementan cosas nuevas — agregar una entrada o actualizar la sección correspondiente en vez de reescribir todo el documento.
- Verificación de cambios de UI/CSS: usar Playwright de forma efímera (instalar, probar con capturas y medición de `getBoundingClientRect`, desinstalar y limpiar al terminar) en vez de confiar solo en lectura de código.

---

## 7. Rediseño visual (en curso, iniciado 2026-10-03)

El usuario trajo un diseño de referencia hecho con otra IA (Lovable, stack TanStack Start + Tailwind + shadcn, repo `github.com/PabloChaparroo/luminous-living-spaces`) y pidió aplicar esa misma estética (fondo oscuro, tipografía Space Grotesk/DM Sans, acentos dorados) a este proyecto, agregando además modo claro, mientras se conservan los módulos de Catálogo, Admin y Perfil.

**Decisión de alcance** (confirmada con el usuario): el tema nuevo se aplica a **todo el sitio**, no solo a la Home. El formulario de contacto sigue usando el backend propio (`ConsultaService`), no el `mailto:` del diseño de referencia.

**Estrategia técnica**: como el repo de referencia usa Tailwind/shadcn (stack distinto al de este frontend, que es React + React-Bootstrap), no se portaron las dependencias — se extrajo la paleta de colores (variables CSS en `oklch`, con un set para oscuro y un set `.mdz-light` para claro) y se reescribió el CSS a mano con clases propias, todas prefijadas `mdz-` para no chocar con el CSS legado de Catálogo/Admin/Perfil.

**Hecho (fase 1 — fundación + Home)**:
- `src/styles/mdz-theme.css`: variables de color/tipografía + fuentes (DM Sans, Space Grotesk). Aplica `background`/`color` globalmente en `body`, por eso todo el sitio ya hereda el tema aunque sus propios componentes no estén rediseñados todavía.
- `src/styles/mdz-site.css`: todas las clases `mdz-*` del header, footer y home (botones, hero, grilla de productos, sección "nosotros", proceso, contacto).
- `src/hooks/useMdzTheme.ts`: toggle claro/oscuro, clase `mdz-light` en `<html>`, persistido en `localStorage` (`mdz-theme`).
- `Header.tsx`/`Footer.tsx`: reescritos con el nuevo diseño. El header dejó de ser `position: fixed` (ahora `sticky`), lo que de raíz elimina la clase de bugs de "header tapa el contenido en mobile" que se venía parcheando antes.
- `HomePage.tsx`: reescrita siguiendo la estructura del diseño de referencia (hero con carrusel real de fotos del taller, franja de beneficios, destacados del catálogo con datos reales de la API en vez de productos de ejemplo hardcodeados, sección "la madera es el comienzo", pasos del proceso de trabajo, formulario de contacto que sigue creando Cliente+Consulta vía la API).
- Imágenes del diseño de referencia copiadas a `src/assets/mdz-design/` (se usan como fallback/demo si hiciera falta, pero la Home usa principalmente fotos reales del taller).
- Verificado con Playwright en desktop y mobile, modo claro y oscuro: Home, Catálogo, "El taller" — nada roto, el resto de las páginas hereda el fondo/tipografía nuevos pero conserva su estilo propio (gold/negro) encima.

**Hecho (fase 2 — Catálogo, 2026-10-05)**:
- `CatalogoMueble.tsx` reescrito reutilizando los componentes `mdz-*` ya creados en la fase 1 (`mdz-product-grid`, `mdz-badge`, `mdz-filters`/`mdz-btn-filter`, `mdz-product-arrow`). Se agregaron a `mdz-site.css` las piezas nuevas que faltaban: `mdz-page-header` (encabezado de página interna), `mdz-search` (buscador tipo pill), `mdz-select` (dropdown de categoría en mobile), `mdz-empty-state`/`mdz-loading-state`.
- Se mantiene toda la lógica existente intacta (búsqueda con debounce, filtro por categoría, paginación con el componente `Pagination` ya existente, deep-link de categoría desde `ViewMueble`).
- `CatalogoMueble.css` (el archivo viejo) NO se tocó ni se borró porque `AbmCategoriaTabla.tsx` (Admin) todavía lo usa para su propio banner — se deja para la fase 3.
- De paso se corrigió un import de imágenes roto en `HomePage.tsx` (`racks`/`fotoAbout` apuntaban a archivos inexistentes por una edición externa al archivo).
- Verificado con Playwright: desktop claro/oscuro, búsqueda en vivo, mobile con el select de categorías — todo funcionando.

**Hecho (fase 3 — El taller, Admin y Perfil, 2026-10-05)**:
- `QuienesSomos.tsx`: reescrita con el sistema `mdz-*`. Se agregaron componentes nuevos reutilizables a `mdz-site.css`: `mdz-card`/`mdz-card-grid` (servicios), `mdz-value-grid` (valores), `mdz-timeline` (historia), `mdz-stat-row` (estadísticas), `mdz-map`, `mdz-social-row`, `mdz-cta` (banda final).
- `AdministrarSolicitud.tsx` (consultas) y `AbmCategoriaTabla.tsx` (categorías y muebles): reescritas reutilizando `mdz-page-header`, `mdz-filters`/`mdz-btn-filter` (tabs/chips), `mdz-search`. Se agregó un sistema de tabla propio (`mdz-table-wrap`, `mdz-table`, `mdz-pill` para estados, `mdz-icon-btn` para acciones, `mdz-empty-table`) que reemplaza las tablas Bootstrap `professional-table` viejas. Toda la lógica de datos (paginación, filtros, búsqueda, copiar links de redes) quedó intacta, solo cambió el markup/CSS.
- `PerfilUsuario.tsx`: tarjeta de perfil nueva (`mdz-profile-card`, avatar con iniciales, grilla de datos) y modal de confirmación de logout propio (`mdz-confirm-overlay`/`mdz-confirm-card`) en vez del modal custom viejo.
- Modales compartidos (`CategoriaModal`, `CatalogoModalMueble`, `ModalGestionImagenes`, `ImagenesModal`, `ResponderConsultaModal`, `VerMuebleModal`): se les agregó el tema `mdz-modal-content` (fondo/texto/inputs oscuros o claros según el tema activo) vía la prop `contentClassName` de React-Bootstrap `Modal`, sin reescribir toda su lógica interna.
- CSS legado eliminado por quedar sin uso: `AbmCategoriaTabla.css`, `AdministrarSolicitud.css`, `CatalogoMueble.css`, `QuienesSomos.css`, `PerfilUsuario_new.css`.
- Verificado con Playwright (con un token simulado en localStorage para ver el shell de las páginas admin sin backend autenticado real): desktop y mobile, claro y oscuro, en El taller, Admin Categorías (incluida la tabla de muebles de una categoría), Admin Consultas y Perfil.

**Hecho (fase 4 — Ficha de producto / ViewMueble, 2026-10-05)**:
- `ViewMueble.tsx` reescrita con el sistema `mdz-*`: galería principal + miniaturas (`mdz-gallery-main`/`mdz-gallery-thumbs`), specs (`mdz-spec-row`), formulario de consulta reutilizando `mdz-contact-form` (misma lógica: crea Cliente+Consulta asociada a ese mueble puntual vía `ConsultaService.crearConsulta`), sidebar con rating/features/redes/categorías/pasos (`mdz-sidebar-card`), modal de imagen a pantalla completa (`mdz-fullscreen-overlay`) y modal de "consulta enviada" (`mdz-confirm-overlay`).
- Se simplificó el efecto de zoom-al-pasar-el-mouse sobre la imagen principal (tenía console.logs de debug y manipulaba el DOM directamente de forma poco confiable) a favor de click-para-pantalla-completa, que ya existía y es más predecible. Si en algún momento se quiere un zoom hover de vuelta, hay que reimplementarlo sobre `.mdz-gallery-main img`.
- Se eliminó `ViewMueble.css` por quedar sin uso.
- Verificado con Playwright: navegando real desde el catálogo (con el `state` de React Router que esta página necesita), desktop/mobile, claro/oscuro, miniaturas, pantalla completa.

**Hecho (fase 5 — pulido final de modales, 2026-10-05)**:
- `CatalogoModalMueble.tsx`, `ModalGestionImagenes.tsx`, `ImagenesModal.tsx`: los `<Button>`/`<span class="badge">` de Bootstrap que quedaban con estilo por defecto (blanco/gris) dentro de los modales se reemplazaron por `mdz-btn`/`mdz-pill`/`mdz-icon-btn`.
- `ModalGestionImagenes.css` tenía colores hardcodeados pensados solo para fondo claro (blancos, grises de Bootstrap) que no se adaptaban al modal oscuro; se agregó un bloque de overrides scoped a `.mdz-modal-content` que los reemplaza por las variables del tema sin tocar el resto del archivo (layout, animaciones, responsive).
- Verificado con Playwright: modal "Crear nuevo mueble" (con los campos de Instagram/Facebook), modal de selección de imágenes y modal de gestión de imágenes de un mueble existente, en claro y oscuro.

**Con esto el rediseño visual está completo en todo el sitio** (Home, Header, Footer, Catálogo, ficha de producto, El taller, Admin, Perfil, y todos los modales) con una única paleta, tipografía (DM Sans/Space Grotesk) y toggle claro/oscuro compartidos, consistente de punta a punta.

**Hecho (fase 6 — Paginación, El taller con imagen, 2026-10-05)**:
- `Pagination.tsx`: rediseñado con el sistema `mdz-*` (`mdz-pagination`, `mdz-pagination-btn`, estado `is-active`). Antes tenía estilo propio viejo (tarjeta gris oscura, pill amarilla) que desentonaba; se usa en Catálogo y en las tablas de Admin. Se eliminó `Pagination.css`.
- `QuienesSomos.tsx`: la sección "Nuestra historia" (texto + estadísticas 15+/500+/100%) dejaba un hueco vacío a la derecha; se agregó la foto del taller (`fotoAbout.jpg`, ya usada en Home) al lado, con layout `mdz-about-text-stats` (texto+stats apilados a la izquierda, imagen a la derecha).

**Hecho (fase 7 — Menú mobile como drawer + animación entre páginas, 2026-10-05)**:
- `Header.tsx`: el menú mobile pasó de ser un dropdown que empujaba el contenido hacia abajo a un **drawer lateral que se desliza desde la izquierda** (`mdz-mobile-nav` + `mdz-mobile-backdrop`), con fondo oscuro detrás, bloqueo de scroll del body (`body.mdz-no-scroll`) y cierre al tocar el fondo, la X, o al navegar. Queda siempre montado en el DOM y se anima por `transform` + clase `is-open` (permite animar tanto apertura como cierre).
- `App.tsx`: se agregó `PageTransition` (wrapper con `key={location.pathname}` + clase `mdz-page-transition`) alrededor de `<AppRoutes/>`, que dispara una animación sutil de fade/slide (`mdz-page-enter`) cada vez que cambia de ruta. Respeta `prefers-reduced-motion`.

**Hecho (fase 8 — Detalle visual "diagonal", 2026-10-07)**:
- Al usuario le gustó el degradé del banner de Mi Perfil y pidió reutilizar ese detalle en los títulos de los modales. Se creó la clase reutilizable `.mdz-diagonal-detail` (degradé `--mdz-secondary` → `--mdz-accent` + textura de rayas diagonales sutiles vía `repeating-linear-gradient`), aplicada a:
  - El banner de Mi Perfil (de donde salió el detalle original).
  - Los `mdz-page-header` de Catálogo, Admin Categorías, Admin Consultas y El taller.
  - El `.modal-header` de **todos** los modales (vía `.mdz-modal-content .modal-header`, sin tocar cada modal individualmente ya que todos comparten esa clase).

### Backend — limpieza de warnings (2026-10-05/07)
- Se agregaron campos `linkInstagram`/`linkFacebook` opcionales a `Mueble` (ver sección 2), con su endpoint y formulario ya cubiertos en el admin.
- `DataSeeder` (ver 5.1) agregado y verificado con 104 muebles; reemplazado el 2026-11-01 por la versión con 98 muebles y fotos reales.
- Se resolvieron los 25 warnings de nulabilidad que aparecían en el panel "Problems" de VS Code:
  - 19 eran "unchecked conversion" (falsos positivos) causados por `java.compile.nullAnalysis.mode: "automatic"` en `.vscode/settings.json` (no versionado, en `.gitignore`) — se cambió a `"disabled"` localmente, y además se agregó `@SuppressWarnings("null")` a nivel de clase en `BaseSeriviceImpl`, `CategoriaServiceImpl`, `ConsultaServiceImpl`, `MuebleServiceImpl` y `JwtService` para que la corrección no dependa de que cada quien reinicie el Language Server.
  - 6 eran reales: `CorsConfig.addCorsMappings` y `JwtAuthenticationFilter.doFilterInternal` sobreescriben métodos de `WebMvcConfigurer`/`OncePerRequestFilter` cuyos parámetros están declarados `@NonNull` en la clase padre; se agregó la anotación correspondiente.
  - Importante: un primer intento de agregar `@NonNull` también a `BaseSeriviceImpl.findAll(Pageable)` generó un error nuevo ("Illegal redefinition of parameter") porque la interfaz `BaseService` no lo declara así — se revirtió ese cambio puntual.

**Hecho (pulido de la Home, 2026-11-01)**:
- `HomePage.tsx`: hero a pantalla completa con segundo botón e indicadores, destacados en mosaico con un mueble por categoría (antes eran solo los primeros 6 del catálogo), enlace al catálogo y aparición al hacer scroll con `IntersectionObserver` (`mdz-reveal`). Se quitó el filtro de categorías de la Home.
- `mdz-site.css`: estilos nuevos acotados a `.mdz-home`, sin cambios en otras páginas.
- Verificado con Playwright en desktop oscuro/claro y mobile.

**Hecho (Novedades, 2026-11-01)**:
- `Mueble.publicar` (boolean, por defecto false): se define solo al crear el mueble. La columna es `updatable = false`, así que una edición no puede cambiarlo.
- Backend: `GET /api/v1/mueble/novedades/{pageNumber}` es público, devuelve 9 por página, solo publicados y activos, del más nuevo al más viejo.
- Frontend: check "Publicar en Novedades" en el modal de alta, página `/novedades` (`Novedades.tsx`, clases `mdz-feed`/`mdz-post`) y enlace en el menú. Cada publicación muestra categoría, fecha de alta, foto, nombre y color.
- Los muebles existentes y los del seed quedan sin publicar.

**Hecho (aviso por mail de consultas, 2026-11-01)**:
- `EmailService.notificarNuevaConsulta`: cada consulta creada (general o de un mueble) avisa a `mdz.mail.admin`, con el cliente como Reply-To. Se envía en segundo plano; si falla, solo queda en el log.
- `application.properties` y `docker-compose.yml` toman el SMTP de `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` y `MAIL_ADMIN`. En local sigue yendo a Mailpit (http://localhost:8125).
- Verificado con Mailpit para ambos tipos de consulta. Falta configurar un SMTP real.

**Teléfono como texto (2026-11-01)**: `Cliente.telefonoCliente` pasó a `String` (columna `VARCHAR(30)`), porque 10 dígitos no entraban en `int` y fallaba la consulta. (Ese script manual V4 se eliminó al pasar a PostgreSQL + Flyway, ver abajo.)

**Optimización previa a producción (2026-11-01)**:
- Frontend: imágenes en WebP, rutas con carga diferida, `/perfil` y pantallas admin detrás de `PrivateRoute`, gzip y caché en nginx, sin archivos ni dependencias sin uso.
- Backend: `GET /api/v1/mueble/destacados` para la Home; `catalogo-completo` devuelve solo la portada; `GET /api/v1/mueble` pasó a ser solo ADMIN.
- El admin inicial usa `ADMIN_PASSWORD` (sin definir, no se crea). En local queda en `application-local.properties`.

**Mobile (2026-11-01)**: auditoría de todas las pantallas en 360 y 390px. Hasta 640px `.mdz-filters` queda oculto salvo con `.mdz-filters-scroll` (admin). Hasta 760px las tablas se muestran como tarjetas (`mdz-cards-categoria`, `mdz-cards-mueble`, `mdz-cards-consulta`, con etiquetas por posición de columna en CSS: si cambian las columnas hay que actualizarlas) y los campos usan 16px para evitar el zoom de iOS.

**Fotos (2026-11-01)**: `src/utils/comprimirImagen.ts` comprime en el navegador las fotos de más de 1 MB (lado mayor hasta 2000 px, JPEG 85%; PNG sigue en PNG). Mantiene la proporción y, si no puede achicarla, sube la original. El límite por archivo es 10 MB, igual que el backend. La galería de la ficha usa `object-fit: contain` (no recorta); portadas, Novedades y miniaturas siguen con `cover`.

**PostgreSQL + Flyway (2026-11-05)**: la base pasó de MySQL a PostgreSQL 16 y el esquema ahora lo maneja Flyway.
- `pom.xml`: `org.postgresql:postgresql` en lugar de `mysql-connector-j`, más `flyway-core` y `flyway-database-postgresql`. Flyway fijado en **10.22.0** (propiedad `flyway.version`; ver abajo).
- `ddl-auto=validate` en los dos perfiles: Hibernate ya no crea ni modifica tablas, solo verifica que coincidan con las entidades. **Cualquier cambio de entidad necesita una migración nueva** (`V2__....sql`); si falta, la app no arranca.
- `db/migration/V1__esquema_inicial.sql`: las 6 tablas, armadas a partir del DDL que genera Hibernate para Postgres. Se borraron los scripts manuales V1–V4 de MySQL (siguen en el historial de git). No se migraron datos.
- Puerto del host 5436, porque 5432 lo usa un Postgres nativo y 5434/5435 otros proyectos.
- `MuebleImagenes.imagenes`: columna `bytea` sin `@Lob`. Con `@Lob`, Hibernate usa `oid` en Postgres y la consulta nativa del catálogo devolvería un número en vez de la imagen.
- SQL nativo: el `LIKE` del buscador pasó a `ILIKE` (consulta nativa) y a `LOWER(...)` (JPQL), porque Postgres distingue mayúsculas y MySQL no. Además se corrigieron 3 consultas nativas que ya estaban rotas: `ClienteRepository.searchById` y `UsuarioRepository.findUserByUsername` (comparaban `= %:x%`) y `findClienteByUsername` (usaba la columna eliminada `estado_cliente`).
- ~~`docker-compose.yml` sigue con MySQL~~ → **resuelto** (ver sección 14).
- **Verificación completa (2026-11-05)**, contra Postgres y revisando la base después de cada operación:
  - Modificar categoría y mueble, agregar imagen, cambiar portada, borrar imagen, responder consulta (guarda la respuesta y el mail llega a Mailpit) y dar de baja un mueble (sale del catálogo y aparece en dados de baja): todo OK.
  - Baja de categoría: OK sobre una categoría vacía. Una categoría cuyos muebles ya están todos dados de baja **no se puede dar de baja**, porque `CategoriaRepository.countMuebles...` cuenta también los muebles dados de baja. Viene de antes, no lo causó Postgres. Pendiente decidir si se corrige.
  - Perfil por defecto (`application.properties` con `DB_HOST=localhost DB_PORT=5436 DB_NAME/DB_USER/DB_PASSWORD`): arranca y conecta. Flyway valida V1 y no aplica nada nuevo, y Hibernate valida el esquema.
  - Aviso de Flyway: 9.22.3 soporta oficialmente hasta PostgreSQL 15 y el contenedor usa 16. **Resuelto** con la subida a Flyway 10 (ver abajo).
  - Detalle aparte: `GET /api/v1/categoria/dadas-de-baja` devuelve el `ResponseEntity` serializado dentro del cuerpo (`{"headers":..,"body":[..]}`). Viene de antes.

**Flyway 10 (2026-11-05)**: se pasó de 9.22.3 (la que trae Spring Boot 3.2.3) a **10.22.0**, la última 10.x, porque 9.x no soporta PostgreSQL 16.
- `pom.xml`: propiedad `<flyway.version>10.22.0</flyway.version>`, que pisa la versión que gestiona Spring Boot, y la dependencia `flyway-database-postgresql` con `<version>${flyway.version}</version>`. Spring Boot 3.2 no gestiona ese módulo, así que la versión tiene que ir explícita.
- Verificado con `npm run dev` sobre la base con V1 ya aplicada: "Successfully validated 1 migration", "Schema public is up to date", Hibernate valida y la app arranca. Ya no aparece el warning "Flyway upgrade recommended". Ojo: en el perfil `local` el log de Flyway está en ERROR, así que para ver sus mensajes hay que correr con `LOGGING_LEVEL_ORG_FLYWAYDB=INFO`.
- Verificación completa con Flyway 10 (2026-11-05):
  - Base nueva: con `docker compose -f compose.dev.yaml down -v` y `npm run dev`, Flyway creó `flyway_schema_history` y aplicó V1 desde cero ("Successfully applied 1 migration ... now at version v1"). Hibernate validó el esquema y se creó el admin.
  - Perfil por defecto (`DB_HOST=localhost DB_PORT=5436` y demás `DB_*`): Hikari conecta, Flyway valida V1 ("Schema public is up to date") y la app arranca.
  - En ninguno de los dos arranques aparece el warning de versión no soportada.
- Cuando se actualice Spring Boot a 3.3 o más (que ya trae Flyway 10), se pueden sacar la propiedad y la versión explícita.

---

## 8. CI (GitHub Actions, 2026-11-05)

- Archivo: `.github/workflows/ci.yml`. Corre en `pull_request` hacia `master` y en `push` a `master`. La rama principal es `master` (no `main`).
- Un solo job, `build` (es el nombre que se exige en la protección de la rama): `ubuntu-latest`, Temurin JDK 21 con caché de Maven, `./mvnw -B test` y después `./mvnw -B -DskipTests package`.
- **Usa Postgres en CI**: el único test (`CarpinteriaApplicationTests.contextLoads`, `@SpringBootTest`) levanta el contexto completo con el perfil por defecto. Por eso el job tiene un service container `postgres:16` con healthcheck y las variables `DB_*` con valores de prueba (`mdzmueblesbd_test` / `mdz_ci` / `mdz_ci`). Flyway aplica V1 sobre esa base vacía en cada corrida.
- `mvnw` pasó a modo `100755` en git (`git update-index --chmod=+x`). El workflow no hace chmod.
- `target/` no está trackeado en `deploy` (está en `.gitignore`).
- Verificado en local contra una base vacía (`mdz_ci_test` en el Postgres de `compose.dev.yaml`): el test pasa, el package arma el jar y Flyway dejó V1 aplicada.
- `master` y `develop` se igualaron a `deploy` con un force-push. Antes se dejaron los tags de respaldo `backup/master-efcc740` y `backup/develop-bdedd10`.
- `master` protegida (2026-11-05): exige PR (sin aprobaciones obligatorias, porque el autor no puede aprobar su propio PR) y el check `build` en verde con la rama al día. Ya no se puede hacer force-push a `master`.

---

## 9. Endpoint /ping (2026-11-05)

- `GET /ping` devuelve `200` con el texto `pong`, es público y no requiere JWT (`permitAll` en `SecurityConfig`, solo para GET; un POST da 403). Está en `Controller/PingController.java`.
- No toca la base a propósito: lo van a usar el health check de Render y el keep-alive externo (cron-job.org), y así Neon puede suspenderse sin gastar horas de cómputo. Por eso no se usa el health de Actuator, que por defecto consulta la base.
- Test: `PingControllerTest` (`@SpringBootTest` + MockMvc, pasa por la cadena de seguridad real).
- Verificado: con la app levantada y el log de SQL activo, `curl /ping` devolvió `pong 200` sin generar ninguna consulta.

---

## 10. Tests del backend (2026-11-06)

`./mvnw -B test` corre **315 tests** (4 deshabilitados por bugs confirmados) en ~1 minuto. Son de integración: `@SpringBootTest` + MockMvc contra el Postgres real (el mismo del CI), con Flyway, seguridad, servicios y JPA de verdad. No se usa H2.

- **Base común** `src/test/.../support/IntegrationTestBase.java`: vacía las tablas antes de cada test (`TRUNCATE ... RESTART IDENTITY`), crea admin/cliente y sus JWT, y reemplaza `EmailService` por un mock (ningún test manda mails). Todas las clases la extienden y comparten un solo contexto de Spring.
- **Matriz de seguridad** `security/SecurityMatrixTest.java`: cada endpoint (80) sin token, con token de CLIENTE y con token de ADMIN. Si alguien abre o cierra una ruta sin querer en `SecurityConfig`, falla.
- **Flujos** `flows/`: Auth (login, refresh, perfil, registro), Categoría (ABM y baja lógica), Mueble (alta con imágenes, catálogos, búsqueda, destacados, novedades, edición, baja), Imágenes (agregar, eliminar, portada única), Consulta (formularios públicos, panel, responder por mail y "si el mail falla no se guarda") y Cliente/Usuario.
- Para correrlos en local hacen falta las variables `DB_*` apuntando a una base Postgres (por ejemplo una base vacía en el Postgres de `compose.dev.yaml`).
- Política: un test que destapa un bug se marca `@Disabled("BUG: ...")` y no se toca `src/main` en la misma tarea. Para comprobar que siguen fallando: `./mvnw test -Dtest=... -Djunit.jupiter.conditions.deactivate=org.junit.*DisabledCondition`.

### Bugs confirmados por los tests (deshabilitados, pendientes de arreglo)
1. **Usuario dado de baja puede loguearse**: `Usuario.isEnabled()` siempre devuelve `true`. (`AuthFlowTest.usuarioDadoDeBajaNoPuedeLoguearse`)
2. **Baja de categoría con muebles ya dados de baja falla** (deuda conocida): el conteo no ignora el soft delete. (`CategoriaFlowTest.sePuedeDarDeBajaUnaCategoriaSiSusMueblesYaEstanDeBaja`)
3. **`GET /api/v1/categoria/dadas-de-baja` devuelve el ResponseEntity crudo** (deuda conocida). (`CategoriaFlowTest.listadoDeDadasDeBajaDevuelveUnaLista`)
4. **Baja de un cliente sin usuario falla**: `deleteCliente` asume que todo cliente tiene `Usuario`; los clientes creados desde los formularios de consulta no lo tienen. (`ClienteUsuarioFlowTest.darDeBajaUnClienteSinUsuarioFunciona`)

### Hallazgos de seguridad (no son tests rojos, revisar antes de producción)
- ~~El secreto del JWT está hardcodeado~~ → **resuelto** (ver sección 11).
- **Registro público**: `/auth/register` (rol CLIENTE) y `/auth/registerEmployee` (rol EMPLEADO) los puede usar cualquiera. No dan acceso al panel, pero permiten crear cuentas sin límite.
- **Endpoints de diagnóstico públicos**: `/auth/test`, `/auth/test-post`, `/auth/login-test`. Candidatos a borrar.
- **Listados que hoy son públicos** por la regla `GET /api/v1/mueble/**` y `GET /api/v1/muebleImagenes/**`: `mueble/dados-de-baja/{n}`, `mueble/page/{n}` (incluye dados de baja) y `muebleImagenes` (devuelve todas las fotos de la base en una sola respuesta, pesado).
- **`PUT /api/v1/mueble/imagenes`** (solo admin) reemplaza las fotos de **todos** los muebles por las enviadas. Candidato a borrar.
- Login con clave incorrecta responde 400 (no 401) y el body incluye el mensaje de la excepción.

---

## 11. Clave de firma de JWT por variable de entorno (2026-11-06)

- **Problema**: la clave estaba fija en `JwtService` (y quedó en el historial de git). Con ella cualquiera podía fabricar un token "de admin" válido sin saber ninguna contraseña.
- **Ahora**: `JwtService` recibe la clave por la propiedad `jwt.secret`:
  - Perfil por defecto (producción): `jwt.secret=${JWT_SECRET:}`. **Si falta, no es Base64 o tiene menos de 32 bytes, la app no arranca** y lo dice en el log.
  - Perfil `local`: una clave nueva solo de desarrollo en `application-local.properties`.
  - Tests: clave de prueba en `src/test/resources/config/application.properties` (no hace falta tocar el CI).
- **Para producción**: generar una clave con `openssl rand -base64 32` y cargarla como `JWT_SECRET` en Render. No commitearla nunca. Al cambiarla, todos los tokens anteriores dejan de valer (hay que volver a loguearse).
- La clave vieja sigue en el historial de git, pero ya no sirve: ningún entorno la usa.
- Verificado: sin `JWT_SECRET` la app no arranca ("Falta la clave de firma de JWT..."), con una clave de 8 bytes tampoco, con el perfil local el login funciona y el perfil responde 200, y un token forjado con la clave vieja recibe 403 ("JWT signature does not match"). Tests: `JwtServiceTest` (6), suite completa 321 en verde.

---

## 12. CORS unificado y por variable de entorno (2026-11-06)

- **Antes** había 4 capas que se pisaban: la lista fija de `SecurityConfig` (la única que se aplicaba, con `localhost` y un dominio viejo de Railway y credenciales activadas), un `WebMvcConfigurer` con `*`, `@CrossOrigin("*")` en los 7 controladores y un bean comentado en `ApplicationConfig`.
- **Ahora** hay una sola definición, en `SecurityConfig.corsConfigurationSource`:
  - Orígenes desde `cors.allowed-origins`: en producción la variable **`CORS_ALLOWED_ORIGINS`** (separada por comas, sin barra final). **Vacía = ningún origen permitido.**
  - Perfil `local`: `http://localhost:5173` (Vite). Tests: `https://front.mdz.test`.
  - Métodos GET, POST, PUT, DELETE, OPTIONS; headers `Authorization` y `Content-Type` (los únicos que usa el front); **sin credenciales** (el JWT va en el header, no en cookies).
- Se borraron los `@CrossOrigin`, el bean comentado y el `addCorsMappings`; `CorsConfig` pasó a llamarse `MultipartConfig` (solo tiene el `multipartResolver`).
- Tests: `security/CorsTest` (7): preflight permitido y rechazado, GET real con y sin header, método no permitido, lista vacía cierra todo, varios orígenes con espacios. Suite completa: 328 en verde.
- Verificado en real: back con perfil local + front con Vite en `localhost:5173` + Chromium headless: login y perfil desde el origen del front responden 200, todas las llamadas a la API 2xx, ningún error de CORS en consola. (La base local de desarrollo está vacía desde la verificación de Flyway del 2026-11-05: el catálogo no muestra muebles porque no hay datos, no por CORS.)
- **Pendiente**: cuando exista el dominio del front en producción, cargar `CORS_ALLOWED_ORIGINS` en Render y cambiar `VITE_BACKEND_URL` en `.env.production` del front (hoy apunta a un Railway viejo).

---

## 13. Variables de entorno y Dockerfile para producción (2026-11-06)

- **Puerto**: `server.port=${PORT:9091}` (Render inyecta `PORT`).
- **Base**: `jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME}?sslmode=${DB_SSLMODE:prefer}`. En Neon: `DB_SSLMODE=require`. Pool Hikari en `${DB_POOL_SIZE:5}` (uso bajo, Neon gratis limita conexiones).
- **`.env.example`**: lista todas las variables de producción sin valores (DB_*, JWT_SECRET, CORS_ALLOWED_ORIGINS, ADMIN_PASSWORD, MAIL_*). Es la referencia para cargar Render.
- **Dockerfile en dos etapas**: compila con `eclipse-temurin:21-jdk-jammy` y corre con `eclipse-temurin:21-jre-jammy`, usuario sin privilegios (`mdz`), `JAVA_OPTS` por defecto pensados para 512 MB (`MaxRAMPercentage=70`, SerialGC, `TieredStopAtLevel=1`), pisables por variable.
- **`.gitattributes`**: `mvnw` siempre en LF (con `core.autocrlf=true` un clon en Windows lo dejaba en CRLF y `./mvnw` fallaba dentro de Docker).
- **Admin inicial**: se crea al arrancar (`esteban@gmail.com`) solo si `ADMIN_PASSWORD` está definida y el admin no existe todavía.
- Verificado con la imagen real, `-m 512m`, `PORT=8080`, contra una base Postgres nueva y vacía:
  - Sin `JWT_SECRET` no arranca (mensaje claro).
  - Con todo: arranca en ~7 s, Flyway aplicó V1 desde cero, `/ping` 200, login del admin y perfil 200, CORS 200 para el origen configurado y 403 para otro, proceso corriendo como `mdz`.
  - Carga: 12 altas de muebles con 2 fotos cada una + 60 lecturas de catálogo e imágenes: **~231 MB de 512**, sin OutOfMemory.
  - Imagen: 527 MB en disco. Suite de tests: 328 en verde.

---

## 14. docker-compose.yml: stack completo como en producción (2026-11-06)

- `docker compose up --build` levanta la **imagen del Dockerfile** con el **perfil por defecto** (variables de entorno, como Render) + `postgres:16-alpine` + Mailpit. API en `http://localhost:9091`, mails en `http://localhost:8126`. `docker compose down -v` borra todo, base incluida.
- Proyecto `mdz-stack`, contenedores y volumen propios: no choca con `compose.dev.yaml` (Postgres sin puerto publicado, Mailpit UI en 8126). El desarrollo diario sigue con `compose.dev.yaml` + `npm run dev`.
- **Ningún valor sale de `${...}`**: docker compose lee solo el `.env` de la carpeta, que tiene el SMTP real. Así el stack nunca manda mails de verdad. La `JWT_SECRET` y la clave del admin (`admin-stack`) son solo de este stack.
- `mem_limit: 512m`, igual que Render.
- Verificado desde cero: API lista en ~7 s, Flyway V1 aplicada, login del admin, alta de categoría y mueble con foto, catálogo, consulta pública, respuesta del admin con mail recibido en Mailpit. Memoria de la app: ~267 MB de 512.

### Bug encontrado (solo en la imagen/jar, no en `npm run dev`) → **resuelto** (ver sección 15)
- **El aviso al admin de "consulta nueva" no se envía**: log `Error al avisar la nueva consulta: Not provider of jakarta.mail.util.StreamProvider was found`. `EmailServiceImpl.notificarNuevaConsulta` manda el mail en `CompletableFuture.runAsync` (ForkJoinPool común), cuyo hilo no tiene el classloader de Spring Boot cuando la app corre como jar, y Jakarta Mail no encuentra su proveedor. El error queda en un `catch` que solo loguea: en producción el admin no recibiría ningún aviso. La respuesta a la consulta (síncrona) sí funciona.
- Arreglo propuesto: mandar el aviso con `@Async` de Spring (`@EnableAsync` + executor propio) en lugar de `CompletableFuture.runAsync`, y verificarlo con el stack de este compose (el error no se reproduce fuera del jar).

---

## 15. Aviso de consulta nueva con @Async (2026-11-06)

- **Arreglo** del bug de la sección 14: `EmailServiceImpl.notificarNuevaConsulta` ya no usa `CompletableFuture.runAsync` (ForkJoinPool común, sin el classloader de la app dentro del jar). Ahora es `@Async` con el executor de Spring Boot; `@EnableAsync` está en `Config/AsyncConfig.java`. Sigue sin demorar la respuesta del formulario y, si el SMTP falla, solo se loguea.
- Test: `Service/EmailServiceAsyncTest` (el aviso se manda, en otro hilo que no es del ForkJoinPool y con el classloader de la app; un SMTP caído no propaga el error). Suite: 330 en verde.
- Verificado en el jar real con `docker compose up --build`: dos consultas (una por mueble y una general) generaron los dos avisos en Mailpit y el log dice "Aviso de nueva consulta enviado".

---

## 16. Casillas de avisos administrables desde Mi Perfil (2026-11-06)

**Para qué**: que el admin (el hermano) elija a qué mails llega el aviso de "consulta nueva", y los cambie solo, sin tocar Render.

- **Cómo funciona el mail** (aclarado con el usuario): `MAIL_USERNAME`/`MAIL_PASSWORD` son la cuenta que **envía** (se configura una sola vez en Render). Las casillas que **reciben** son solo direcciones: no necesitan contraseña.
- **Backend**:
  - Tabla `destinatario_notificacion` (migración **V2**), mail único sin importar mayúsculas.
  - `NotificacionService` + `NotificacionController` en `/api/v1/notificaciones` (solo ADMIN): `GET` (lista + `usaRespaldo`), `POST {mail}` (valida formato, guarda en minúsculas, 409 si ya está), `DELETE /{id}`, `POST /{id}/prueba` (manda un mail de prueba en el momento; 502 si el SMTP falla).
  - El aviso de consulta nueva va a **todas** las casillas cargadas. Si no hay ninguna, va a `MAIL_ADMIN` (respaldo): nunca se queda sin destino.
- **Frontend** (`MDZFrontEnd`): sección "Avisos de consultas nuevas" en Mi Perfil, **solo para ADMIN** (`NotificacionesPerfil.tsx`, `services/NotificacionService.ts`): lista, agregar, "Probar" y quitar con confirmación. Avisa cuando se está usando la casilla de respaldo.
- **Entrega al hermano**: entra a Mi Perfil, agrega su mail, toca "Probar", y quita los mails de prueba. Conviene además poner su mail en `MAIL_ADMIN` en Render como respaldo.

### Bug encontrado y arreglado: los errores llegaban como 403
- En el servidor real, cuando un controller respondía con error vía excepción (409, 404, 400 por JSON mal formado...), Spring reenvía internamente a `/error`, que no era público: la seguridad lo bloqueaba y el cliente recibía **403**. MockMvc no hace ese reenvío, por eso los tests no lo veían.
- Arreglo: `/error` público en `SecurityConfig` (no expone mensajes ni trazas). Test nuevo con servidor HTTP real: `security/ErroresServidorRealTest` (falla sin el arreglo, pasa con él).

### Verificación
- Suite: **360 tests** en verde (11 de flujo de notificaciones, 12 casos más en la matriz, 2 más del servicio de mail, 5 con servidor real).
- Real, con back local + front Vite + Chromium headless: la sección aparece solo para el admin; agregar dos casillas, duplicado ("Ese mail ya está en la lista"), mail inválido bloqueado, "Probar" (llega a Mailpit), una consulta pública manda el aviso a las dos casillas, quitar con confirmación. En 375 px no hay scroll horizontal. Los datos de prueba se borraron de la base de desarrollo.

### Encontrado de paso (preexistente, no se tocó)
- `GET /api/v1/usuarios/showProfile` es solo ADMIN: un usuario con rol CLIENTE recibe 403 en Mi Perfil (la página igual muestra datos guardados en el navegador).
- El sitio hoy no tiene modo claro activo en el código (la sección 7 lo menciona, pero no se encontró el toggle `mdz-theme`/`mdz-light`).

---

## 17. CI del frontend y test intermitente del CI del backend (2026-11-07)

- **Frontend**: `MDZFrontEnd/.github/workflows/ci.yml`, job `build` (mismo nombre que el backend). En PR a `master` y push a `master`: Node 22, `npm ci` y `npm run build` (incluye `tsc`, así que un error de tipos frena el merge). Simulado en Linux con Node 22 desde cero: compila. **Pendiente**: proteger `master` del frontend exigiendo el check `build`, igual que en el backend.
- **Backend, falla del primer PR**: `EmailServiceAsyncTest.sinNingunaCasillaNoSeIntentaMandarNada` fallaba en Linux. El test "si el SMTP falla" disparaba un envío en segundo plano y terminaba sin esperarlo; ese envío caía dentro del test siguiente. En Windows el orden de ejecución lo escondía. Reproducido en un contenedor Linux: 6/6 fallas con el test viejo, 6/6 bien con el arreglo (el test ahora espera su propio envío). Suite completa en Linux: 360 en verde.
- Actions actualizadas a `checkout@v5` y `setup-java@v5` (las v4 corren sobre Node 20, deprecado en los runners).

---

## 18. Mails por la API de Gmail en producción (2026-11-07)

- **Por qué**: el plan gratis de Render bloquea la salida a los puertos SMTP (25, 465, 587) desde septiembre de 2025. Brevo/Resend gratis no sirven sin dominio propio (Resend solo manda a tu propia casilla; Brevo reescribe un remitente @gmail.com). Decisión del usuario: $0, remitente = Gmail nuevo del negocio **mdzmuebles.web@gmail.com**, enviando por la **API HTTP de Gmail** (HTTPS, no bloqueada).
- **Código**: interfaz `Service/correo/CorreoSender` con dos transportes elegidos por `MAIL_PROVIDER` (`mdz.mail.proveedor`):
  - `smtp` (por defecto): `SmtpCorreoSender` con JavaMailSender. Local (Mailpit), tests y docker-compose.
  - `gmail-api`: `GmailApiCorreoSender`. Con `GMAIL_CLIENT_ID/SECRET/REFRESH_TOKEN` pide un access token (se reutiliza ~1 h) y manda el MIME en base64url a `users/me/messages/send`. Sin credenciales la app no arranca. Si Google rechaza, lanza excepción (la respuesta a una consulta no se guarda).
- **Token**: `node scripts/obtener-token-gmail.js` (una vez): pide Client ID/Secret, abre el navegador para autorizar la cuenta remitente, imprime el refresh token y manda un mail de prueba.
- **Google Cloud**: proyecto con Gmail API habilitada, pantalla de consentimiento **External** en estado **In production** (en "Testing" el refresh token vence a los 7 días). Sin verificar: muestra advertencia "app no verificada" al autorizar (una sola vez; límite de 100 usuarios, usa 1). El token se invalida si se revoca el acceso o se cambia la contraseña de la cuenta → volver a correr el script.
- Tests: `Service/correo/GmailApiCorreoSenderTest` (5, con Google simulado: MIME con tildes, reutiliza token, errores claros). Suite: 365 en verde. Arranque verificado: sin credenciales no levanta; con credenciales levanta normal.

## 15b. Descripción opcional y borrado definitivo de muebles (2026-11-08)

- La descripción del mueble es opcional (el backend y la columna ya lo permitían; se quitó el `required` del formulario del frontend). La ficha pública no muestra el párrafo si está vacía.
- `DELETE /api/v1/mueble/eliminar/{id}` (y el `DELETE /api/v1/mueble/{id}` heredado, que ahora hace lo mismo) borra **definitivamente** un mueble que ya está dado de baja, junto con sus imágenes (`mueble_imagenes`) y sus consultas. Si el mueble sigue activo responde 400. Los clientes que consultaron no se borran. En el panel aparece un botón de papelera en la lista «Mostrar solo muebles dados de baja».
- Categorías: la baja lógica se rechaza si la categoría tiene **cualquier** mueble asociado (activo o dado de baja). Una categoría **ya dada de baja** se puede eliminar definitivamente con `DELETE /api/v1/categoria/eliminar/{id}` (el `DELETE /{id}` heredado hace lo mismo): rechaza si sigue activa o si aún tiene muebles. En el panel, botón de papelera en «Mostrar solo categorías dadas de baja». Para liberar una categoría con muebles: eliminar definitivamente primero sus muebles dados de baja.

---

## 19. Driver de Postgres 42.7.14 para conectar con Neon (2026-11-09)

- **Falla en el primer deploy de Render**: Flyway no pudo conectar a Neon: `IllegalArgumentException: Argument 'iteration must be >= 4096' is not valid` dentro de la autenticación SCRAM.
- **Causa**: Spring Boot 3.2.3 trae pgjdbc **42.6.1**, que incluye scram 2.x con un chequeo que exige al menos 4096 iteraciones; Neon usa menos. Verificado con código: el `ServerFirstMessage` de 42.6.1 rechaza `i=1` con ese mismo error y el de **42.7.14** (scram-client 3.2) lo acepta.
- **Arreglo**: `<postgresql.version>42.7.14</postgresql.version>` en el `pom.xml`. Suite: 365 en verde.

---

## 20. Producción en marcha y ajustes del primer uso (2026-11-09)

- **URLs**: frontend `https://mdzmuebles.pages.dev` (Cloudflare Pages, rama `master`, build `npm run build`, salida `dist`, `NODE_VERSION=22`); backend `https://mdzbackend-kdh3.onrender.com` (Render free, cuenta propia de MDZ desde 2026-12-02, Docker, región Virginia, health check `/ping`); base en Neon (us-east-1, conexión directa con `sslmode=require`).
- **Keep-alive**: GitHub Actions `despertar-render.yml` a las 07:30 ART (espera hasta que Render responda) + cron-job.org `50 7 * * *` y `*/10 8-23 * * *` sobre `/ping`. Render duerme de 00:00 a 07:30.
- **CORS con comodín**: Cloudflare Pages da a cada deploy una dirección propia (`https://<hash>.mdzmuebles.pages.dev`); el login desde esa dirección fallaba por CORS. Ahora se usan `allowedOriginPatterns`, así que `CORS_ALLOWED_ORIGINS` acepta `https://*.mdzmuebles.pages.dev` además del origen exacto. Test nuevo en `CorsTest` (acepta los deploys, rechaza dominios parecidos y otros proyectos de pages.dev). Valor en Render: `https://mdzmuebles.pages.dev,https://*.mdzmuebles.pages.dev`.
- **Frontend**: página `/privacidad` (link en el footer) y botón para mostrar/ocultar la contraseña en el login.
- **Pendiente**: publicar la app OAuth de Google (Branding con `https://mdzmuebles.pages.dev` y `/privacidad`) y generar un `GMAIL_REFRESH_TOKEN` definitivo: el actual es de modo Prueba y vence a los 7 días.

---

## 21. Miniaturas de portada: catálogo, inicio y novedades mucho más rápidos (2026-11-12)

- **Síntoma**: tras dar de alta un mueble real, su foto tardaba ~5 s en aparecer en Catálogo, Por categoría e Inicio.
- **Causas** (las dos en `MuebleServiceImpl`):
  1. Para elegir la portada se recorría `mueble.getImagenes()`, lo que hace que Hibernate traiga de Neon **todas las fotos originales** de cada mueble (una consulta por mueble) solo para descartar las que no son portada.
  2. Después la portada viajaba en Base64 **a tamaño original** (hasta ~2000 px, cientos de KB cada una, +33 % por Base64) dentro del JSON, para pintarla en una tarjeta de unos 300 px. Una página de 12 muebles eran varios MB.
- **Arreglo**:
  - Migración `V3__miniatura_imagenes.sql`: columna `miniatura_imagenes BYTEA` en `mueble_imagenes`. En la entidad es `miniatura` con `@JsonIgnore` (no sale en la API).
  - `Util/Miniaturas.generar(bytes)`: JPEG de hasta 640 px de lado, calidad 0,8, fondo blanco para PNG con transparencia. Devuelve `null` si no puede leer el formato o no queda más liviana (entonces se usa el original).
  - Se genera al subir (`createMueble`, `updateMuebleImages`, `agregarImagenesMueble`, `MuebleImagenesServiceImpl.uploadImages`, `DataSeeder`).
  - `Seed/MiniaturaBackfill`: al arrancar, en un hilo aparte y de a una foto, rellena la miniatura de las imágenes existentes (`miniatura_imagenes IS NULL`).
  - `MuebleImagenesRepository.findPortadas(ids)`: una sola consulta por página que devuelve la portada de cada mueble (si no hay marcada, la primera) como `COALESCE(miniatura, original)`; la subconsulta elige el id sin tocar los bytea. `MuebleServiceImpl.portadasDe(...)` la usa en catálogo completo, por categoría, destacados, novedades y dados de baja. Las 3 consultas nativas de `MuebleRepository` (obtener-todos y filtro de búsqueda) también usan `COALESCE(miniatura, original)`.
  - La ficha del mueble (`/{id}/imagenes`) sigue devolviendo las fotos originales.
- **Frontend**: sin cambios (sigue recibiendo `imagenPortada` en Base64; ahora es la miniatura).
- **Tests**: `MiniaturasFlowTest` (miniatura chica y con la misma proporción, archivo no imagen → sin miniatura, catálogo y por categoría devuelven la miniatura, ficha devuelve el original, la miniatura no se expone). Suite completa en verde.
- **Al desplegar**: Flyway aplica V3 solo; las fotos ya cargadas usan el original hasta que el backfill termine (segundos) y la app puede usarse mientras tanto.

---

## 22. Ficha del mueble: fotos como imágenes cacheables (2026-11-12)

- **Síntoma**: al abrir un mueble la foto tardaba mucho (spinner varios segundos).
- **Causa**: la ficha pedía `GET /mueble/{id}/imagenes`, que devuelve **todas las fotos originales en Base64 dentro de un JSON** (N fotos × varios MB, +33 %), y hasta que llegaba todo no se mostraba nada. Desde un link compartido era peor: `GET /mueble/{id}` traía además la entidad con todas las imágenes.
- **Arreglo (backend, `MuebleController` / `MuebleServiceImpl`, todos GET públicos)**:
  - `GET /mueble/{id}/ficha`: nombre, color, descripción y `fechaBajaMueble`, sin fotos.
  - `GET /mueble/{id}/galeria`: `[{id, esPortada}]` (portada primero), por SQL sin leer los bytea.
  - `GET /mueble/imagen/{imagenId}/archivo[?miniatura=true]`: la foto como imagen binaria (tipo detectado por los primeros bytes) con `Cache-Control: public, max-age=1 año, immutable` (una foto no cambia bajo el mismo id: al reemplazarla se crea otro id). 404 si no existe.
  - `/{id}/imagenes` y `/{id}` se mantienen igual (los usa el panel de administración).
- **Frontend (`ViewMueble.tsx`, `MuebleService.ts`)**: pide ficha + galería y usa `<img src=…/archivo>`: la foto principal es la portada, las miniaturas de la tira usan `?miniatura=true` con `loading="lazy"`, el pantalla completa usa el original. Mientras baja la foto principal se ve el spinner. El navegador baja las fotos en paralelo y no las vuelve a pedir en visitas siguientes.
- **Tests**: `MiniaturasFlowTest` cubre ficha, galería (orden y sin bytes), archivo original/miniatura, cabeceras de caché y 404. Suite: 370 en verde.

---

## 23. Backend en otra cuenta de Render (2026-12-02)

- **Por qué**: las 750 horas gratis de Render son **por cuenta**, no por servicio; con dos sistemas en la misma cuenta se agotaron y el servicio quedó suspendido (el catálogo se veía vacío porque el front trata el error de conexión como "sin productos").
- **Qué se hizo**: MDZ pasó a una cuenta de Render propia (mismo repo, rama `master`, Docker, mismas variables). La base sigue siendo la misma de Neon, sin migrar nada.
- **Nueva URL**: `https://mdzbackend-kdh3.onrender.com` (el nombre `mdzbackend` seguía ocupado por el servicio viejo suspendido). Actualizada en `.env.production` del front y en `despertar-render.yml`. Verificado: `/ping` = pong, catálogo con los 5 muebles, CORS acepta `https://mdzmuebles.pages.dev`.
- **Pendiente del usuario**: cambiar las dos URLs de cron-job.org a la nueva (`/ping`) y borrar el servicio viejo de la cuenta principal, para que no gaste horas de ahí.
