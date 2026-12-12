# BackBone Academy

Portafolio de **BackBone Academy**, antes Quantum Economics & Analytics: tutorías de economía y matemática en Trujillo, Perú.

**Sitio:** https://eduquisperodriguez-ship-it.github.io/backbone-academy/

| Página | Ruta |
|---|---|
| Portafolio | [`/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/) |
| Web de la academia | [`/academia/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/academia/) |
| Monopolio y discriminación de precios | [`/herramientas/monopolio/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/herramientas/monopolio/) |
| Monopolio de tercer grado con plantas | [`/herramientas/monopolio-tercer-grado/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/herramientas/monopolio-tercer-grado/) |
| Duopolio y teoría de juegos | [`/herramientas/duopolio/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/herramientas/duopolio/) |
| Oligopolio: Cournot, Bertrand y Stackelberg | [`/herramientas/oligopolios/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/herramientas/oligopolios/) |
| Web de Quantum, primera versión (archivo) | [`/archivo/quantum-v1/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/archivo/quantum-v1/) |
| Web de Quantum, segunda versión (archivo) | [`/archivo/quantum-v2/`](https://eduquisperodriguez-ship-it.github.io/backbone-academy/archivo/quantum-v2/) |

## Recursos para la nueva versión de la web

- [`recursos/`](recursos/README.md): logos (el de octubre y el nuevo de diciembre), piezas de redes, las publicaciones de noviembre con sus textos y los documentos institucionales (misión, visión, valores). La guía de qué usar está en `recursos/README.md`.
- [`docs/EMPIEZA_AQUI.md`](docs/EMPIEZA_AQUI.md): **para el compañero que construye la nueva plataforma**. Reglas, cuentas a crear y orden de trabajo.
- [`docs/PLAN_CLASES_ASINCRONICAS.md`](docs/PLAN_CLASES_ASINCRONICAS.md): plan y encargo técnico de la plataforma (cursos asincrónicos, pagos, hosting y catálogo de simuladores). La página publicada no cambia hasta que la plataforma esté lista.

## Cómo está armado

Es un sitio estático: HTML, CSS y JavaScript sin compilar. Se puede abrir en Visual Studio Code y ver con la extensión *Live Server*, o con `python3 -m http.server` desde esta carpeta.

```
index.html                 portafolio
academia/                  web de tutorías con la marca BackBone
herramientas/              las cuatro calculadoras
archivo/                   las dos webs de Quantum, sin cambios de diseño
assets/css/backbone.css    colores, tipografía y piezas comunes
assets/css/herramientas.css  capa de marca para las calculadoras
assets/css/fuentes.css     Schibsted Grotesk, Instrument Sans e Instrument Serif (servidas desde el sitio)
assets/img/                logo, favicon y capturas
assets/vendor/             Chart.js 4.4.1, qrcode 1.4.4 y Three.js 0.170 (gráficos 3D)
academia/js/escenas3d.js   logo vertebral en 3D y los gráficos 3D de cada curso
```

## Marca

Tomada del manual de marca del 7 de octubre de 2026.

| Color | HEX | Uso |
|---|---|---|
| Medianoche | `#0D1220` | fondo principal |
| Azul profundo | `#16213A` | fondo alterno |
| Azul pizarra | `#18233A` | texto sobre claro |
| Azul acero | `#5A7BB0` | acento, arcos de la B |
| Azul niebla | `#AEBFDB` | cursiva sobre oscuro |
| Piedra clara | `#E7E3DA` | fondo claro |
| Marfil | `#F3F1EB` | texto sobre oscuro |
| Gris pizarra | `#6B7385` | texto secundario |

El logo es una B hecha con tres vértebras de 30 × 36 (radio 9) y dos arcos, sobre una retícula de 100 × 120 con separación de 6: `assets/img/backbone-b.svg`.

## Cambios en las calculadoras

- **Monopolio:** el primer grado llamaba a `generateUniversalChart`, que no existía; el gráfico nunca aparecía y las fórmulas quedaban sin formato. Ahora la función está escrita y dibuja demanda, IMg, CMg y el óptimo.
- **Tercer grado:** si una planta tenía costo marginal inicial de 0, la tabla de tramos la trataba como si no existiera. Además, ahora avisa cuando una casilla no tiene un número.
- **Duopolio:** los pagos del árbol salían con todos los decimales; ahora se redondean a dos. Mensaje de error más claro si no carga Python.
- **Todas:** se quitó `polyfill.io` (dominio comprometido en 2024), Chart.js quedó fijado en la versión 4.4.1 y se agregó la barra de BackBone con regreso al portafolio.

## Gráficos 3D de la web de la academia

| Curso | Gráfico | Control |
|---|---|---|
| Matemática para Económicas | superficie f(x, y) = (x² − y²)/2 con plano tangente y derivadas parciales | mueve el punto en x |
| Microeconomía | utilidad U = x^0,6 · y^0,4, curvas de indiferencia y presupuesto x + y = I | sube el ingreso I |
| Macroeconomía | planos IS y LM con el gasto público G como tercer eje | aumenta G |

Cada gráfico gira con el mouse o el dedo, solo se dibuja cuando está en pantalla y respeta la opción de reducir movimiento del sistema. Si el navegador no tiene WebGL, se muestra el logo plano y un aviso.

## Redes

- Instagram: [@backbone.academy](https://www.instagram.com/backbone.academy/) (contacto principal; mensajes en [ig.me/m/backbone.academy](https://ig.me/m/backbone.academy))
- TikTok: [@quantum.cls](https://www.tiktok.com/@quantum.cls)
