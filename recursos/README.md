# Recursos de marca e institucionales

Material para actualizar la web de BackBone Academy: logos, piezas de redes, publicaciones con sus textos y los documentos institucionales. Todo viene de la carpeta de trabajo del proyecto (`Documentos/backbone`), copiado tal cual.

> **Este repositorio es público** y GitHub Pages sirve todo lo que hay aquí. Por eso solo se subió material que ya es público o que va a ir en la web. Lee "Lo que NO está aquí" al final.

## Qué hay en cada carpeta

```
recursos/
├── 01-logo/                     Logo de octubre (la "B" de vértebras con arcos). Es el que usa hoy la web.
│   ├── horizontal/ vertical/ isotipo/ wordmark/ sello/ perfil/
│   └── evaluacion-simbolo.*     Lámina con la evaluación del símbolo
├── 01-logo-nuevo/               Logo nuevo de diciembre (B maciza, "BackBone / ACADEMY")
│   ├── _vista-general.png       Vista de todas las versiones de un vistazo
│   ├── horizontal/ vertical/ isotipo/ perfil/    versiones azul, blanco y negativo
│   └── 01-logo-v2/              Variante con la columna de vértebras en índigo (#2B35AF)
│       └── _vista-general.png
├── 02-redes/
│   ├── destacados-nuevos/       Íconos de historias destacadas (Cursos, Micro, Macro, Mate, Simuladores) en 4 colores
│   ├── educativos-1080x1350/    Carruseles educativos: tasa real, derivada, elasticidad
│   ├── feed-1080x1350/          Teasers, revelación y carrusel "Manifiesto"
│   ├── vertical-1080x1920/      Historias y portada de TikTok
│   └── perfil/                  Destacadas antiguas y vista previa del perfil de Instagram
├── 03-publicaciones-noviembre/  14 publicaciones de noviembre en 4 semanas
│   └── semana-0X/COPIES_SEMANA_0X.md   Textos (captions), fechas, pilar y formato de cada publicación
└── 04-institucional/
    ├── Documento_Institucional_Ecosistema_Backbone.pdf   Misión, visión, valores y unidades de negocio
    ├── Presentacion_Ecosistema_Backbone.pdf              La misma información en diapositivas
    ├── Presentacion_Ecosistema_Backbone.tex              Fuente LaTeX (Beamer) de la presentación
    └── assets/                                           Logos que usa la presentación
```

Cada imagen viene en `.svg` (editable, para la web) y `.png` (lista para usar). Los logos también en `.pdf` y, los de octubre, en `.eps` para imprenta.

## Qué usar en la web

- **Logo:** el de `01-logo-nuevo/`. Hay dos variantes, la de un solo color (azul noche) y la `01-logo-v2/` con vértebras índigo. **Fabricio y Leonardo deciden cuál queda como oficial** antes de reemplazar `assets/img/backbone-b.svg` y los favicons.
- **Íconos de secciones o áreas:** los de `02-redes/destacados-nuevos/` sirven para tarjetas de Microeconomía, Macroeconomía, Matemáticas, Cursos y Simuladores.
- **Textos de "Quiénes somos", misión y visión:** de `04-institucional/Documento_Institucional_Ecosistema_Backbone.pdf`.
- **Publicaciones o blog:** las láminas de `03-publicaciones-noviembre/` y sus captions en los `COPIES_SEMANA_0X.md`.

## Colores

Tomados de los SVG de los logos y de la presentación institucional (diciembre 2026):

| Nombre | HEX | Dónde aparece |
|---|---|---|
| Azul noche (primario) | `#18233A` | Logo nuevo, fondo de piezas oscuras |
| Azul profundo | `#101829` | Paneles oscuros |
| Azul noche elevado | `#223250` | Etiquetas sobre oscuro |
| Azul pizarra (acento) | `#5A7BB0` | Logo de octubre, acentos |
| Azul pizarra oscuro | `#335182` | Acento sobre claro |
| Índigo | `#2B35AF` | Solo en la variante `01-logo-v2` |
| Crema / piedra | `#F3F1EB` | Fondo claro |
| Arena | `#DDD8CC` | Bordes y divisores |
| Tinta | `#1E293B` | Texto principal sobre claro |

Ojo: el plan de clases asincrónicas (`docs/PLAN_CLASES_ASINCRONICAS.md`) propone otra paleta (`#080A0F`, `#5D9CD4`, oro `#D8B35B`…). Antes de usarla hay que decidir cuál manda.

## Voz de la marca

- Lema: **#AprendeDesdeLaBase**. "No vinimos a darte atajos. Vinimos a darte la base."
- Prioriza la intuición económica y matemática por encima de memorizar fórmulas.
- Público: estudiantes de economía, finanzas e ingeniería en Perú y Latinoamérica. Precios en `S/`, horario de Lima.
- Pilares de contenido: MICROECONOMÍA, MACROECONOMÍA, ECONOMETRÍA, ERROR COMÚN, PERÚ EXPLICADO, EN UNA LÍNEA.
- Instagram: [@backbone.academy](https://www.instagram.com/backbone.academy/)

## Lo que NO está aquí (y por qué)

- **Videos (`.mp4`) y audios:** pesan mucho y, según el plan, los videos de las clases van en Bunny Stream, nunca en GitHub. Los reels están en la carpeta de trabajo del proyecto, fuera de GitHub.
- **Material de cursos de pago** (por ejemplo, el PDF de Microeconometría del PEU Sunass): si se sube aquí, cualquiera lo descarga gratis.
- **Scripts de generación de publicaciones, `.venv/` y `.env`:** son herramientas internas, no hacen falta para la web, y `.env` lleva claves privadas.
