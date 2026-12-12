# Plan: módulo de Clases Asincrónicas

> **⚠️ La página publicada no se toca.** Este es el encargo para Fabricio y Leonardo, que construyen la nueva plataforma. Se trabaja en paralelo, en un repositorio privado aparte (`backbone-plataforma`), y la web actual sigue igual hasta que ellos den la plataforma por lista. Antes de empezar, lee [`EMPIEZA_AQUI.md`](EMPIEZA_AQUI.md).

## Para qué

BackBone Academy está grabando clases asincrónicas (empezando por **Microeconomía I · Sección 1**: 5 clases base + 2 videos extra de demostración, cada una con sus PDFs). La web tiene que pasar de ser un sitio estático en GitHub Pages a una plataforma con login, matrículas, pagos y videos protegidos, para Microeconomía, Macroeconomía, Matemática, Econometría y los cursos que vengan. Además, tiene que permitir **sumar más simuladores y calculadoras** a los que ya existen (sección 4).

## 1. GitHub, seguridad y videos "sin descarga"

- **GitHub Pages solo no sirve para cursos de pago:** es estático y público; cualquiera abre el inspector del navegador y baja los videos y los PDFs.
- **Solución sin dejar GitHub:** el código sigue en GitHub (idealmente en un repositorio privado) y se conecta a **Cloudflare Pages** o **Vercel** (web y API), con **Supabase** (login, base de datos PostgreSQL y PDFs privados) y **Bunny Stream** (video HD 1080p protegido).
- **Seguridad prevista:**
  1. **Video HD sin descarga directa:** streaming por segmentos **HLS** (nunca un `.mp4` público), **URLs firmadas (Token Auth)** que caducan en 10–15 min, **bloqueo por dominio/referer** (solo se reproduce en la web), clic derecho y `nodownload` bloqueados, y **marca de agua dinámica** con el correo del alumno sobre el video (desanima grabar la pantalla).
  2. **PDFs protegidos:** en un bucket privado, descargables solo con una **URL firmada de 60 segundos** que el servidor genera después de verificar la matrícula.
  3. **Contra cuentas compartidas:** máximo **1–2 sesiones a la vez** por alumno (si entra un tercer dispositivo, se cierra la sesión más antigua), **Row Level Security (RLS)** en toda la base de datos y el rol `admin` validado siempre en el servidor.

## 2. Costos estimados (2026)

| Componente | Servicio recomendado | Inicio (0–200 alumnos) | Crecimiento (200–1 000 alumnos) |
| :--- | :--- | :--- | :--- |
| Código fuente | GitHub (privado) | $0 / mes | $0 / mes |
| Web y API | Cloudflare Pages (o Vercel) | $0 / mes | $0 / mes (CF) o $20 / mes (Vercel Pro) |
| Base de datos, login y PDFs privados | Supabase | $0 / mes (Free) | $25 / mes (Pro) |
| Video HD 1080p protegido | Bunny Stream (HLS + Token + Lock) | $1 – $10 / mes | $15 – $40 / mes |
| Correos automáticos | Resend | $0 / mes (3 000 correos) | $0 – $20 / mes |
| Pagos por transferencia / Yape / Plin | Flujo propio con comprobante | $0 / mes (0 % comisión) | $0 / mes (0 % comisión) |
| Dominio propio | `.com` / `.pe` | ~$1 / mes | ~$1 / mes |
| **Total** | | **$2 – $12 USD / mes** | **$41 – $86 USD / mes** |

Si más adelante se agregan tarjetas con Culqi, Mercado Pago o Izipay, no cobran mensualidad pero sí alrededor de 3,5 %–4,2 % + ~S/ 1,00 + IGV por venta. Empezar con transferencia, Yape y Plin evita esa comisión. *(Estimaciones del plan original; confirmar precios vigentes antes de contratar.)*

## 3. Qué archivos van a la plataforma (y cuáles NO)

- **Sí, cuando la plataforma esté lista:**
  - Videos de cada clase (`08_video_final.mp4` y `08_video_final_4k.mp4` de `V01`–`V05` y `E01`–`E02`) → **a Bunny Stream**, nunca a este repositorio.
  - Materiales por clase (`01_informe_apa.pdf`, `02_practica_5_preguntas.pdf`, `03_practica_extendida.pdf`, `04_slides_beamer.pdf`) → **al almacenamiento privado** desde el panel `/admin`.
- **Nunca a GitHub:** `.env` ni ningún archivo con claves de API, `.venv/`, carpetas de compilación (`_build_4k/`), audios (`07_audio/`) ni ningún `.mp4`. El `.gitignore` de este repositorio ya bloquea varios de ellos.

## 4. Simuladores y herramientas: tienen que poder crecer

La web no es solo cursos. Hoy la sección **"Herramientas gratis para practicar"** (`#practica` en `index.html`) tiene:

| Herramienta | Tipo | Dónde vive |
|---|---|---|
| Simulador de admisión PEU SUNASS · Economía | Simulador de examen | Fuera de este repositorio: `https://leonardovelasquez14-detg.github.io/peu-sunass-economia/` |
| Monopolio y discriminación de precios | Calculadora | `herramientas/monopolio/` |
| Monopolio de tercer grado con plantas | Calculadora | `herramientas/monopolio-tercer-grado/` |
| Duopolio y teoría de juegos | Calculadora | `herramientas/duopolio/` |
| Oligopolio: Cournot, Bertrand y Stackelberg | Calculadora | `herramientas/oligopolios/` |

**Se van a seguir agregando simuladores** (de otros exámenes, cursos y temas). Hoy, para sumar uno, hay que copiar a mano una tarjeta en `#practica`, otra entrada en el menú Explorar y otra en el pie de página. La plataforma nueva tiene que resolverlo así:

- **Catálogo de herramientas administrable desde `/admin`**, igual que los cursos: crear, editar, ocultar, destacar y reordenar simuladores y calculadoras sin tocar código. La portada, el menú Explorar, el buscador y el pie se arman solos a partir de ese catálogo.
- **Datos de cada herramienta:** título, slug, tipo (`simulador_examen`, `calculadora`, `otro`), área (Microeconomía, Macroeconomía, Matemática, Econometría…), examen o curso relacionado, descripción corta, imagen o ícono, si es **externa** (URL a otro sitio, como el PEU SUNASS) o **interna** (ruta dentro del sitio), acceso (`gratis`, `requiere_cuenta` o `incluido_en_curso`), destacada sí/no, orden y estado (borrador/publicado).
- **Gratis por defecto y sin cuenta**, como hoy. Debe quedar listo para que algunos simuladores sean solo para alumnos con cuenta o con matrícula en un curso, sin rehacer nada.
- **Opcional, para alumnos con cuenta:** guardar intentos y puntajes de los simuladores de examen, para que vean su avance.
- **No romper lo que ya existe:** las rutas `herramientas/...` y el enlace al PEU SUNASS deben seguir funcionando. Los simuladores nuevos pueden vivir en este repositorio, en uno propio enlazado o, más adelante, integrados en la plataforma.
- **Pensar igual para todo lo que vaya a crecer:** nuevas áreas, cursos, profesores, simuladores y métodos de pago se agregan desde `/admin`, nunca editando HTML a mano.

## 5. Prompt técnico para quien lo implemente

Cuando toque construirlo, este es el encargo completo (pensado para pegarlo en un asistente de código dentro de este repositorio):

```text
Actúa como un arquitecto de software senior Full-Stack especialista en plataformas EdTech. Vamos a actualizar el sitio web actual de BackBone Academy (en este repositorio de GitHub) para añadir un módulo completo, seguro y fácil de administrar de Clases Asincrónicas para múltiples áreas (Microeconomía, Macroeconomía, Matemática, Econometría y futuros cursos).

1. ARQUITECTURA (MANTENIENDO EL CÓDIGO EN GITHUB):
- NO alojar videos MP4 ni PDFs privados dentro del repo de GitHub ni en carpetas públicas.
- Stack: Next.js (App Router, TypeScript, Tailwind) desplegado en Cloudflare Pages o Vercel + Supabase (PostgreSQL con RLS estricto, Auth y Storage privado para PDFs y comprobantes) + Bunny Stream (o Cloudflare Stream) para streaming HD 1080p con HLS, Token Authentication y Domain Lock + Resend para correos transaccionales.
- Mantener la estética oscura sobria de BackBone Academy (#080A0F fondo, #10141D paneles, #EAEFF5 texto, acentos #5D9CD4 azul, #D8B35B oro, #5BB58E verde).

2. MODELO DE DATOS MULTI-CURSO (100 % EDITABLE DESDE PANEL ADMIN):
- categories: áreas (Microeconomía, Macroeconomía, Matemática, etc.) con orden y estado.
- instructors: perfil de profesores (nombre, foto, universidad/especialidad, bio, experiencia CEU/PEU), asignables a cursos o clases.
- courses: título, slug, categoría, descripción, precio (PEN/USD), portada, tráiler opcional, instructores, estado draft/published.
- sections: secciones ordenadas por curso.
- lessons: tipo ('core' para clase base o 'extra_proof' para Video Extra de Demostración), título humano limpio, duración, orden, is_free_preview, y video_provider_id (ID de Bunny/Cloudflare Stream).
- lesson_resources: PDFs privados por clase (Informe Técnico APA, Práctica Corta 5 preguntas, Práctica Extendida 10 preguntas, Diapositivas 16:9).
- enrollments y lesson_progress: matrículas activas/revocadas y progreso por clase.
- reviews: reseñas verificadas (1–5 estrellas + comentario, solo alumnos con matrícula activa y al menos 1 clase vista, 1 reseña por curso, con moderación admin antes de publicar).
- payment_orders: pagos por transferencia bancaria / Yape / Plin (código de pedido, usuario, curso, monto, método BCP/Interbank/BBVA/Yape/Plin, n.° operación, ruta privada del voucher, estado pending_review/approved/rejected).

3. REPRODUCTOR HD 1080P SIN DESCARGA Y MATERIALES PROTEGIDOS:
- El backend verifica matrícula activa (o is_free_preview) antes de emitir un token firmado temporal (10–15 min) para el stream HLS.
- En el reproductor: calidad hasta 1080p, velocidades 0.75x–2x, guardado automático de progreso, controlsList="nodownload", bloqueo de clic derecho y marca de agua dinámica sutil con el email/ID del alumno moviéndose periódicamente para disuadir grabación de pantalla.
- Los PDFs solo se descargan mediante Signed URLs de 60 segundos generadas en servidor tras verificar matrícula activa.

4. FLUJO DE PAGOS POR TRANSFERENCIA / YAPE / PLIN (0 % COMISIÓN):
- Checkout con código único de pedido y cuentas/CCI/QR configurables desde /admin (preparado para sumar pasarela con tarjeta como Culqi/Mercado Pago después).
- El alumno sube su comprobante (JPG/PNG/WebP/PDF, máx. 5 MB) e ingresa el n.° de operación -> estado pending_review -> notificación al admin.
- En /admin -> Pagos pendientes: el admin ve el voucher en visor privado y hace clic en "Aprobar y activar acceso" (o "Rechazar" con motivo). Al aprobar, en transacción atómica activa enrollment y envía correo automático con acceso al aula.

5. PANEL ADMIN SENCILLO (/admin):
- Crear/editar/ocultar/reordenar áreas, cursos, secciones y clases sin tocar código.
- Subida directa de videos a Bunny Stream desde el formulario con barra de progreso y subida de PDFs por clase.
- Gestión de instructores, bandeja de pagos con voucher, moderación de reseñas y edición de cuentas bancarias/QR.

6. SEGURIDAD OBLIGATORIA:
- Row Level Security (RLS) en TODAS las tablas; nadie puede consultar video_provider_id ni rutas de PDFs sin matrícula activa.
- Verificación de rol admin siempre en backend/API.
- Límite de 1–2 sesiones activas simultáneas por cuenta (anti-compartición).
- Validación MIME y tamaño de archivos, rate limiting en auth/checkout/signed-urls, cabeceras HTTPS/HSTS/CSP y cero API keys en código cliente o GitHub.

7. CATÁLOGO DE SIMULADORES Y HERRAMIENTAS (DEBE CRECER SIN TOCAR CÓDIGO):
- Hoy la portada tiene el Simulador de admisión PEU SUNASS (externo: https://leonardovelasquez14-detg.github.io/peu-sunass-economia/) y 4 calculadoras internas en herramientas/ (monopolio, monopolio-tercer-grado, duopolio, oligopolios). Se agregarán más simuladores con el tiempo.
- Tabla tools: título, slug, tipo (simulador_examen / calculadora / otro), categoría, curso o examen relacionado, descripción, ícono/imagen, is_external + external_url o internal_path, acceso (gratis / requiere_cuenta / incluido_en_curso), destacado, orden y estado draft/published.
- Gestión desde /admin (crear, editar, ocultar, destacar, reordenar). La sección de herramientas de la portada, el menú Explorar, el buscador y el pie se generan desde esta tabla.
- Gratis y sin cuenta por defecto; preparado para restringir algunos a usuarios con cuenta o matrícula.
- Opcional: tool_attempts para guardar intentos y puntajes de simuladores de examen de usuarios con cuenta.
- No romper las rutas actuales de herramientas/ ni el enlace externo del PEU SUNASS.

ENTREGABLE PASO A PASO:
1) Primero audita la estructura actual de este repo y propón el plan de integración sin romper páginas existentes.
2) Genera la migración SQL completa de Supabase (tablas, índices, triggers y políticas RLS).
3) Implementa /cursos, /cursos/[slug], /aula/[curso], /herramientas (catálogo de simuladores y calculadoras), checkout por transferencia/Yape/Plin y el panel /admin.
4) Incluye una guía o seed inicial para cargar Microeconomía I · Sección 1 (5 clases base + 2 Videos Extra de Demostración + sus PDFs) y las 5 herramientas actuales (PEU SUNASS + 4 calculadoras).
```

## Puntos a decidir antes de empezar

1. **Paleta:** el prompt usa `#080A0F` / `#5D9CD4` / oro; el manual de marca y los logos usan azul noche `#18233A` y pizarra `#5A7BB0` (ver `recursos/README.md`). Hay que elegir una.
2. **Logo oficial:** `recursos/01-logo-nuevo/` (azul noche) o `recursos/01-logo-nuevo/01-logo-v2/` (con índigo).
3. ~~Repositorio público o privado~~ **Decidido (12/12/2026):** la plataforma se construye en un repositorio nuevo y privado (`backbone-plataforma`). Este repositorio público sigue siendo la web actual y la fuente de los recursos de marca.
4. **Datos de la Sección 1:** títulos, duraciones y nombres de los 7 videos y sus PDFs están en la carpeta de trabajo del proyecto (`MICROECONOMIA_ASINCRONICO`), fuera de GitHub; se puede preparar un `seed_seccion1.json` cuando toque.
