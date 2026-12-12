# Empieza aquí

Guía para quienes construyen la nueva plataforma de BackBone Academy (cursos asincrónicos, pagos, simuladores).

**Equipo:** Fabricio ([@Fabrizzio10](https://github.com/Fabrizzio10)) y Leonardo ([@leonardovelasquez14-DETG](https://github.com/leonardovelasquez14-DETG)). Nadie más participa ni tiene que confirmar nada: ellos dos deciden y se revisan entre sí.

## 1. Lee esto primero

1. [`PLAN_CLASES_ASINCRONICAS.md`](PLAN_CLASES_ASINCRONICAS.md): qué se construye, con qué servicios, cuánto cuesta y el encargo técnico completo (sección 5).
2. [`../recursos/README.md`](../recursos/README.md): logos, colores, textos institucionales y tono de la marca.
3. [`../README.md`](../README.md) y [`../README-web.md`](../README-web.md): cómo está armada la web actual.

## 2. Reglas

- **La plataforma se construye en un repositorio nuevo y privado** (`backbone-plataforma`, en la cuenta `eduquisperodriguez-ship-it`), no en este. Este repositorio (`backbone-academy`) es público y es la web que hoy ve la gente en GitHub Pages: **no se toca** hasta que la plataforma esté lista. Aquí solo consultas el material.
- Entrega cada avance como *pull request* en el repositorio privado, para que el otro lo revise antes de unirlo.
- **Cero claves en el repositorio.** Las claves de Supabase, Bunny, Resend, etc. van en un `.env` local (ya está en `.gitignore`) y en las variables de entorno del hosting. Si una clave llega a subirse por error, avisa y se cambia de inmediato.
- **Nada de videos ni PDFs de cursos en GitHub.** Los videos van a Bunny Stream y los PDFs al almacenamiento privado de Supabase.
- **No romper lo que ya existe:** las calculadoras de `herramientas/` y el enlace al simulador PEU SUNASS tienen que seguir funcionando.

## 3. Cuentas a crear

Créalas con el correo de BackBone Academy (no con uno personal) y asegúrate de que Fabricio y Leonardo tengan acceso de administrador en cada una, para que la academia nunca pierda el acceso:

| Servicio | Para qué | Plan para empezar |
|---|---|---|
| Supabase | Base de datos, login de alumnos, PDFs y comprobantes privados | Free |
| Bunny Stream | Videos de las clases (HLS, token, bloqueo por dominio) | Pago por uso |
| Cloudflare Pages o Vercel | Alojamiento de la web y la API | Free |
| Resend | Correos automáticos (pago aprobado, acceso al aula) | Free |
| Dominio `.com` o `.pe` | Dirección propia de la academia | Fabricio y Leonardo deciden |

## 4. Orden de trabajo

1. **Auditoría y propuesta** (punto 1 del encargo): revisa este repositorio y entrega por escrito cómo vas a integrar la plataforma sin romper lo actual. Fabricio y Leonardo la acuerdan antes de seguir.
2. **Base de datos:** migración SQL de Supabase con tablas, políticas RLS y el catálogo de simuladores (`tools`).
3. **Páginas:** `/cursos`, `/cursos/[slug]`, `/aula/[curso]`, `/herramientas`, checkout por transferencia/Yape/Plin y panel `/admin`.
4. **Carga inicial:** Microeconomía I · Sección 1 (5 clases + 2 videos extra con sus PDFs) y las 5 herramientas actuales.
5. **Pruebas** en un enlace de prueba. Solo después se cambia la web publicada.

## 5. Lo que falta definir o conseguir (no está en el repositorio)

- Qué logo y qué paleta quedan como oficiales (ver "Puntos a decidir" al final del plan).
- Los datos para cobrar (cuentas, CCI, QR de Yape/Plin): se cargan desde `/admin`, nunca en el código.
- Los videos y PDFs de la Sección 1, y sus títulos y duraciones.
- Precios de cada curso.
