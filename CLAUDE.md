# Power House Biotech · Funnel VSL

Cliente: Power House Biotech (PHB). Quien habla: Juan Román Garza (fundador). Estrategia (ficha Bakano):
ticket alto (~5,000 USD), objetivo **citas agendadas**.

Flujo: `/` → registro → `/ver-video` → cualificación → `/agendar` (calendario GHL) → `/cita-confirmada`.
Sin pago. Oferta: Consulta Informativa de Evaluación de Viabilidad Regenerativa (videollamada).

## Diseño
Corta y con poco texto (pedido de David): hero con video → qué te llevas de la consulta (3 puntos +
cómo se agenda) → quién soy (foto de Juan + frases del VSL) → cierre "Primero entender. Después decidir.".
Recurso propio: el degradado del logo PHB (navy → aqua) como trazo bajo el hero y en los números.
Títulos Helvetica, textos Poppins (ficha). Colores en `src/styles/tokens.scss`.
`.reveal` solo en elementos sin `:class` dinámico (Vue borra `is-in` al reescribir la clase).

## Envíos
Cada lead va por `/api/lead` (plantilla c8b7935): GHL primero con reintentos y Meta (CAPI) solo si GHL respondió OK, mismo `event_id` que el Pixel. ViewContent sigue por `/api/capi`. `pixelUserData` (coincidencias avanzadas) se llama antes del envío del registro.
Pruebas locales en el puerto 5175 (el 5174 lo usa otra landing).

## GHL (subcuenta P62nq2IVqxaQbOrD3P1R)
Snapshot de Bakano: workflows `OBTENER CONTACTO | funnel Bakano` y `OBTENER CUALIFICACIÓN | funnel Bakano` (el nombre se deja así a propósito), pipeline `Funnel VSL`, campo FB clid. Fuente `Funnel VSL Power House`.
Create contact **sin mapeo de País**: la landing manda "México" y GHL no crea el contacto (30-nov-2026). La API de workflows está bloqueada (403).
Probado 30-nov-2026 con `--mode ghl`: un contacto, 3 notas, etiquetas de cada etapa, FB clid y oportunidad en Agendó llamada.
GHL muestra la hora de México (1 h menos que Ecuador).

## Cualificación (`src/utils/qualification.ts`)
edad · condicion · conocimiento (no descalifica) · medico · inversion + abierta (caso, tratamientos probados, qué espera lograr).
No califica: `edad=menos_40`, `condicion=solo_info`, `medico=dejar_medico`, `inversion=no_puede`
(sale del "no es para ti" del VSL). **Confirmar con el cliente.**

## Pendientes
- Meta: Pixel 4506500926256505 + CAPI puestos (8-dic-2026). El dataset está en categoría restringida "Salud y bienestar": en Probar eventos solo se procesa ViewContent; CompleteRegistration, Lead y Schedule los suprime Meta (no es error de código). Código de prueba ya quitado. Falta agregar powerhouse-biotech-lng.vercel.app a dominios autorizados.
- Logo en PNG/SVG con fondo transparente (el actual es recorte del JPG)
- Legales: razón social, RUC/RFC, ciudad, correo (`LEGAL`)
- Confirmar la regla de cualificación

## Calendario
`iPxyK7qdDdc5ymP33DIR` (30-nov-2026, reemplaza a `Pt4IJuFRDFG2EsbVaZsR`, que no tenía usuarios). Con horarios disponibles.
