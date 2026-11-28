# Luxora — instrucciones para Claude

Sitio de Luxora, agencia de marketing digital de Raúl en Guasave, Sinaloa. Raúl no programa: explícale en español, claro y corto, y haz el trabajo tú.

## Qué hay aquí
- `index.html` — landing pública (marketing), un solo archivo. Los logos van incrustados como `data:` PNG; las fotos del feed y la imagen para compartir están en `img/` (`feed-1..9.webp`, `og.jpg`). Contacto **solo por DM de Instagram** (`https://ig.me/m/luxoramarketingmx`): nunca pongas teléfono ni WhatsApp. Funciones (JS al final del archivo): menú del celular, aparición al hacer scroll, barra fija en celular, demo interactiva del portal, paquetes (sin precios) con cuestionario «¿Cuál te conviene?», feed propio, próximas fechas para vender (se calculan con la fecha de hoy), preguntas frecuentes y formulario «Diagnóstico gratis». El formulario hace POST con la clave publicable a la tabla `prospectos` (`app_planner/luxora/supabase/19-prospectos-web.sql`: el visitante solo puede insertar, no leer); si falla, copia el mensaje y abre el DM. El admin ve y marca los prospectos en el portal («Prospectos de la página», `seccionProspectos`).
- `portal/index.html` — portal de clientes y panel de administrador, todo en un solo archivo (HTML + CSS + JS, sin build).
- `vendor/supabase.js` y `vendor/591.supabase.js` — `@supabase/supabase-js` 2.45.4 (UMD) incluido localmente para no depender de un CDN. No lo edites; para actualizarlo, baja la versión nueva de npm (`npm pack @supabase/supabase-js@<versión>`) y copia `dist/umd/*`.
- `.nojekyll` — GitHub Pages sirve los archivos tal cual.

## Cómo se publica
**Cloudflare Pages** (proyecto `luxora`, conectado a este repo) publica la rama `main` (carpeta raíz) en **https://luxora-3c8.pages.dev** (portal: `/portal/`). Cada push a `main` se publica solo en 1–2 minutos. `_headers` evita que el celular guarde versiones viejas. GitHub Pages sigue activo solo para redirigir el link viejo (`racg-cpu.github.io/luxora`) al nuevo: el `<script>` del principio de cada página. Para regresar a una versión anterior: `git revert` del commit y push.

## Backend: Supabase
- Proyecto: `https://jhzmopnzwfpicbvnuxcz.supabase.co`. La clave en el portal es la **publicable** (`sb_publishable_…`): es pública por diseño. **Nunca** pongas en el repo la `service_role`/`secret key` ni contraseñas, y nunca se las pidas a Raúl.
- La seguridad la dan las políticas RLS del servidor, no la página. El esquema y las políticas están en el repo `Racg-cpu/app_planner`, carpeta `luxora/supabase/` (`1-esquema.sql`, `2-datos.sql`, `3-hacerme-admin.sql`, `4-ajustes-app.sql`).
- Tablas: `perfiles` (rol admin/cliente), `negocios`, `accesos` (qué negocios ve cada cliente), `imagenes`, `notas_internas` (solo admin), `comentarios`, `solicitudes`, `reportes`, `tareas` (solo admin), `ajustes` (`marca` se lee sin sesión).
- Storage: bucket privado `archivos` con ruta `<negocio_id>/<archivo>` (el cliente solo ve carpetas de sus negocios; se usan enlaces firmados de 1 h) y bucket público `marca` para el logo.
- Cambios de esquema: escribe un archivo SQL nuevo e idempotente (`if not exists`, sin borrar datos) y pídele a Raúl que lo corra en Supabase → SQL Editor. Tú no puedes correrlo con la clave publicable.
- Sin sesión, la API solo debe devolver `ajustes`; el resto responde 42501. Puedes comprobarlo con `curl "$URL/rest/v1/<tabla>?select=*" -H "apikey: <publicable>"`.

## Cómo funciona el portal (`portal/index.html`)
- Inicio de sesión con correo y contraseña (Supabase Auth). Los clientes se registran solos ("Soy cliente nuevo"); no ven nada hasta que el admin les asigna negocios en **Accesos**.
- El código de la app viene del antiguo artefacto de claude.ai: usa un adaptador (`crearDb`, `MAPAS`) que imita la API `collection().onSnapshot/add/doc().update` y la traduce a tablas de Supabase (camelCase ↔ snake_case). Si agregas un campo, agrégalo en `MAPAS` y en la tabla.
- No hay tiempo real: relee todo cada 20 s mientras la pestaña está visible.
- **Inicio** (`vistaInicio`): contadores que se pueden tocar (`statLista` abre la lista), «+ Nueva imagen» / «Pedir una imagen» (`pedirImagenRapido`), «Actualizado hace…» con botón Actualizar, buscador (tecla `/`, `buscadorInicio`), para el admin «Para hoy» (`itemsParaHoy`, la misma lógica de la vista «Hoy» `#mesa`, que ahora tiene enlace en la barra para el dueño) y «Actividad de clientes» (`actividadReciente`); para el cliente «Necesita tu atención»; «Esta semana» (`semanaInicio`), negocios ordenados por urgencia (`urgenciaNeg`), prospectos y «Publicaciones por semana» (`productividad`, usa `publicada_ts`).
- **Vista de negocio** (`vistaNegocio`): contadores que abren lista, avance del mes y próxima publicación (`resumenMes`), «Copiar resumen para el cliente» (`resumenParaCliente`, admin), barra de secciones fija (`subnav`, ids `n-aprobar`, `n-cal`, `n-imagenes`, `n-desc`, `n-act`, `n-sol`, `n-anuncios`, `n-reportes`), calendario navegable por semanas (`calendario(imgs, off)`, `S.calOff`), galería con buscador, orden y tres vistas: cuadrícula, lista y «Vista Instagram» (`S.buscaNeg`, `S.ordenNeg`, `S.modoNeg`), «Descripciones para Instagram» con copiar (`seccionDescripciones`) y «Actividad» del negocio (`actividadReciente(imgs, negId, max)`).
- **Importar lote** (botón en Inicio del admin, función `importarLote`): sube muchos archivos de una vez. Nombres: `<idDeImagen>__borrador-1.png`, `__borrador-2.png`… o `<idDeImagen>__final.png`. Los borradores importados reemplazan a los anteriores; opcionalmente pasa a "Por aprobar" las pendientes o en creación. Úsalo para cargar exportaciones de Canva: tú preparas y nombras los archivos y Raúl los selecciona con su sesión de admin.
- **Campos opcionales al pedir una imagen** (`camposDetalles`): tipo, producto, qué incluye, precios confirmados, vigencia, fecha del primer borrador, dónde se publica, número de opciones, texto obligatorio y referencia. Se guardan en `detalles` (jsonb) y `fecha_borrador` de `solicitudes` e `imagenes` (`app_planner/luxora/supabase/5-campos-extra.sql`). El portal detecta si esas columnas existen (`S.v5`); si no, mete esos datos como texto en `detalle`.
- **Mi marca** (`vistaMarcaNegocio`, ruta `#marca-<negocio_id>`): kit por negocio en la tabla `marcas` (logos en `archivos/<negocio_id>/`, colores, tipografías, datos de contacto y notas). El cliente la ve y descarga; solo el admin edita. El botón aparece solo si la tabla existe (`app_planner/luxora/supabase/10-mi-marca.sql`).
- **Descripción para Instagram** (`bloqueCaption`): `imagenes.caption` = {texto, corto, aprobada}. Se escribe sola cuando el cliente aprueba la imagen (trigger en `app_planner/luxora/supabase/11-descripciones.sql`) y Raúl la aprueba en la Mesa. El cliente la copia o pide un cambio (comentario tipo `cambios_caption`, que genera otra versión sin tocar las imágenes); el admin la edita a mano.
- **Falta descripción** (`faltaDescripcion`): una imagen `aceptada` cuya descripción no está aprobada se muestra «Aprobada · falta descripción», no cuenta como «lista» ni «por publicar» y no tiene botón «Marcar publicada». En negocios propios (`PROPIOS`, hoy `luxora`) Raúl aprueba la descripción con su sesión de admin. Las **historias** (`esHistoria`: formato o `detalles.tipo` «Historia») no llevan descripción: nunca salen como «falta descripción» (y el SQL 17 de `app_planner` no les crea trabajo de descripción).
- **Aprobar descripción**: el cliente la aprueba con un comentario tipo `aprobado_caption` (`captionFirmada`); el admin ve "Esperando al cliente" y copia un recordatorio para WhatsApp (`recordatorioCaption`, también en Inicio).
- **Historial y adjuntos** (`app_planner/luxora/supabase/18-historial-de-borradores.sql`, `S.v18`): cuando se reemplazan borradores, un trigger guarda los anteriores en `imagenes.historial` como «Versión N» (los archivos ya no se borran de Storage). En el detalle se ven en «Versiones anteriores». En la conversación cualquiera puede «Adjuntar un borrador» actual o anterior (`comentarios.adjunto` = {id, tipo, nombre, etiqueta}); el agente lo recibe en sus instrucciones con la ruta del archivo.
- **Anuncios** (`formAnuncio`, `seccionAnuncios`, tabla `anuncios`, `app_planner/luxora/supabase/12-anuncios-y-aprobar-descripcion.sql`): el cliente elige una publicación ya publicada, objetivo, presupuesto diario, fechas, plataformas, zona, edades y cómo paga (`meta` o `luxora`; **nunca se guardan tarjetas**). El admin cambia el estado (nueva → activa → terminada / rechazada) y deja una respuesta que el cliente ve.
- Todo el texto de usuario se pinta con `textContent` mediante el helper `h()`. No uses `innerHTML` con datos.
- Diseño: marino `#001F3F`, oro `#E2C27A`/`#9D791C`, cristal con filo dorado; títulos en Cormorant Garamond y texto en Hanken Grotesk. Mantén ese estilo.

## Reglas de contenido
- Ejemplos y placeholders (`Ej. …`) siempre ficticios: nunca nombres de clientes reales (Farmacias Campero, Laboratorios Económicos), sus productos, precios ni teléfonos reales.
- Sin precios, resultados, testimonios ni afirmaciones médicas inventadas. Publicidad sanitaria responsable.

## Antes de subir un cambio
1. Revisa la sintaxis del script: extrae el último `<script>` y corre `node --check`.
2. Sirve la carpeta (`python3 -m http.server`) y ábrela con Playwright (Chromium ya está instalado) en 1440×900 y 390×844: sin errores en consola y sin desplazamiento horizontal.
3. Commit con mensaje claro en español y push a `main`.
4. Si cambiaste algo que Raúl debe hacer en Supabase, dale el SQL listo y dile exactamente dónde pegarlo.

## Relacionado
- Mesa de Mando (dashboard privado de Raúl) y el agente viven fuera de este repo: artefacto de claude.ai `https://claude.ai/artifact/JynmQTT3ff6389LvRz9NZV` y la sesión "Agente Luxora". Hoy siguen leyendo la base vieja del artefacto, no Supabase.
