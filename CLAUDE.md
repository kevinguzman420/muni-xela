# CONTEXTO DEL PROYECTO

Estoy puliendo un demo funcional de una plataforma web municipal para la 
**Municipalidad de Quetzaltenango (Xela), Guatemala**. El proyecto ya existe 
en este repositorio, construido con **Astro** y datos de prueba en un JSON.

Este demo es para presentárselo al alcalde y validar UI/UX antes de cotizar 
el desarrollo real. NO tiene backend — todo es estático con datos mock. Es la 
"Fase 1" de una propuesta más grande (la Fase 2 sería pagos en línea, que NO 
va en este demo).

# ESTRUCTURA ACTUAL DEL PROYECTO

src/
├── data/mockData.json # Todos los datos centralizados
├── layouts/BaseLayout.astro # Header, footer, WhatsApp float, chatbot, estilos base
└── pages/
├── index.astro # Home: hero, accesos rápidos, mensaje alcalde, noticias
├── tramites.astro # Catálogo con buscador en tiempo real
├── noticias.astro # Grid de noticias
├── transparencia.astro # Presupuesto, compras (REEMPLAZAR - ver abajo)
├── directorio.astro # Dependencias municipales
├── tickets.astro # Formulario quejas/sugerencias con # de ticket
└── contacto.astro # Contacto + placeholder de mapa


Tipografía actual: Inter (Google Fonts).

# OBJETIVO DE ESTA ITERACIÓN

Pulir el demo en 4 frentes SIN romper lo que ya funciona. Mantené la 
arquitectura de Astro, los datos en mockData.json, y el enfoque estático.

Principio rector de diseño: **debe verse como una institución de gobierno 
seria y confiable, NO como una startup.** Sobrio, ordenado, accesible, con 
autoridad visual. Evitá gradientes llamativos, colores neón, animaciones 
exageradas o estética "tech". Pensá en portales gubernamentales modernos 
bien hechos (gov.uk, portales municipales de referencia): limpios, con mucho 
espacio en blanco, jerarquía clara, foco en la utilidad para el ciudadano.

# IDENTIDAD VISUAL OFICIAL (IMPORTANTE)

Usá la identidad institucional REAL de la Municipalidad de Quetzaltenango. 
En la carpeta de assets del proyecto voy a colocar dos imágenes que subiré 
manualmente (escudo oficial y bandera). Preparalo para usarlas:

- **Escudo oficial:** logo circular con el lema "Municipalidad de 
  Quetzaltenango — Bajo la luz de la luna / Uxe' saqil ri ik'". Debe ir en el 
  header (reemplazando el logo placeholder "MX" actual) y en el footer. Dejá 
  la referencia al archivo como `/public/images/escudo-xela.png` (yo pongo el 
  archivo).
- **Paleta oficial** (tomada de la bandera y el escudo de Xela):
  - Azul institucional: `#1a4bad` (color primario, para header, títulos, 
    elementos principales)
  - Rojo institucional: `#d81e26` (acento secundario, usar con moderación para 
    detalles/alertas/CTAs puntuales)
  - Blanco: `#ffffff` (fondos, espacio negativo)
  - Dorado sutil: `#c9a227` (solo para detalles finos tipo bordes o líneas 
    divisorias elegantes, opcional y muy moderado — es parte del escudo)
  - Grises neutros para texto y fondos secundarios.
  
  El esquema debe sentirse azul-blanco predominante con toques de rojo, 
  coherente con la bandera de la ciudad. Sobrio y con autoridad. El rojo NO 
  debe saturar el diseño — es acento, no protagonista.

Ajustá el lema institucional donde tenga sentido (footer, hero) usando el 
oficial: **"Bajo la luz de la luna"** (traducción del K'iche' "Uxe' saqil 
ri ik'"). Le da autenticidad local.

# 1. REALISMO — Datos reales de Xela

En mockData.json y donde aplique, actualizá con estos datos verificados:

- **Alcalde:** Juan Fernando López (Partido Humanista)
- **Teléfono:** 7888-5200
- **Dirección:** 10 y 11 avenidas, entre 4a. y 6a. calle, zona 1, 
  Quetzaltenango (código postal 09001)
- **Facebook oficial:** https://www.facebook.com/MunicipalidadXela
- **Población de referencia:** ~180,000 habitantes (6ª ciudad de Guatemala)
- **Lema oficial:** "Bajo la luz de la luna" (Uxe' saqil ri ik')

**IMPORTANTE sobre Transparencia — decisión estratégica de diseño:** Xela YA 
tiene un portal de transparencia oficial y gratuito en 
https://munixela.laip.gt/ que cumple con la Ley de Acceso a la Información 
Pública (Decreto 57-2008, Art. 10) y es evaluado por la PDH. NO lo recreamos: 
lo integramos. La página de transparencia debe:
  - Explicar brevemente qué es la información pública de oficio y por qué 
    existe.
  - Enlazar de forma clara y destacada al portal oficial 
    (https://munixela.laip.gt/) como "Portal Oficial de Transparencia".
  - Comunicar visualmente que entendemos y respetamos el ecosistema existente 
    (no duplicamos lo que ya funciona).
  
  El framing debe ser "integramos con su portal oficial", NO "les falta 
  transparencia". Es una decisión de arquitectura deliberada, no una omisión.

**Trámites reales de Xela** (reemplazar los genéricos). Los pagos se hacen vía 
BANRURAL en el palacio municipal:
- Traspaso de bienes inmuebles (aviso notarial, DPI, escritura; orden de pago 
  Q50 en BANRURAL)
- Inscripción catastral
- IUSI (Impuesto Único Sobre Inmuebles)
- Boleto de ornato
- Solvencia municipal
- Licencia de construcción
Investigá/inventá requisitos plausibles y coherentes para cada uno siguiendo 
el estilo de los existentes.

# 2. WOW VISUAL — Moderno pero institucional

- Aplicá la paleta oficial de arriba de forma consistente en todas las páginas.
- Hero de la home sólido: imagen real representativa de Xela (Parque Central, 
  Teatro Municipal, Templo de Minerva son íconos). Usá imágenes libres de 
  Unsplash/Wikimedia; si no hay una buena, usá tratamiento de color 
  institucional sobrio con el escudo y el lema.
- Mejorá jerarquía tipográfica, espaciados y consistencia entre páginas.
- Animaciones sutiles y elegantes (fade-in suave al hacer scroll), nada 
  exagerado.
- Barra de accesibilidad: control de tamaño de letra (A- / A / A+) y modo alto 
  contraste. Refuerza el carácter de servicio público inclusivo y estaba en 
  los requisitos originales de la muni.
- TODO perfectamente responsivo (móvil, tablet, desktop).

# 3. FUNCIONALIDADES INTERACTIVAS

- **Chatbot funcional real** (reemplazar el alert actual): widget flotante que 
  abre/cierra, con respuestas predefinidas a FAQs (horarios, cómo sacar boleto 
  de ornato, requisitos de trámites, ubicación, teléfono). Navegable por 
  botones de FAQ + campo de texto que matchee palabras clave contra respuestas 
  predefinidas. Sin backend, todo client-side.
- **Página de detalle individual por trámite:** al hacer clic en un trámite, 
  abrir su vista propia con toda la info (requisitos, costo, tiempo, 
  dependencia, botón "iniciar trámite" con mensaje de demo). Usá rutas 
  dinámicas de Astro ([id].astro o [slug].astro).
- **Sección de indicadores/estadísticas** en la home: tarjetas con números 
  (trámites disponibles, tiempo promedio de respuesta, canales de atención). 
  Datos desde el JSON.
- **Buscador** accesible desde el header.

# 4. ELEMENTOS NO DISPONIBLES

Cualquier botón/acción que correspondería a backend real (pagos, descargas de 
PDF, iniciar trámite, enviar formulario) debe mostrar un mensaje claro y 
elegante tipo "Funcionalidad disponible en la versión final" — NO un alert() 
feo. Usá un modal o toast con estilo consistente con la paleta.

# REQUISITOS TÉCNICOS / RESTRICCIONES

- Mantené Astro y la estructura de carpetas actual.
- Todos los datos siguen en mockData.json (ampliar según haga falta).
- Sin backend, sin base de datos, sin localStorage/sessionStorage.
- Código limpio, comentado, mantenible.
- Mantené el botón flotante de WhatsApp (teléfono real 7888-5200 → formato 
  wa.me).
- Verificá que `npm run dev` y `npm run build` funcionen sin errores al 
  terminar.
- astro.config.mjs SIN `base` configurado para desarrollo local (eso rompía 
  las rutas antes); dejá comentadas las líneas de GitHub Pages.
- Para las imágenes del escudo/bandera que aún no están: referencialas en las 
  rutas que definas y dejámelo anotado en el resumen final para yo colocar los 
  archivos.

# CÓMO QUIERO QUE TRABAJES

1. Primero explorá el proyecto actual y hacé un plan de los cambios antes de 
   tocar código.
2. Trabajá página por página / feature por feature, no todo de golpe.
3. Después de cambios grandes, verificá que el build siga funcionando.
4. Al final, dame un resumen de qué cambiaste, qué archivos de imagen debo 
   colocar y en qué ruta, y cómo probar cada cosa.

Empezá explorando el repo y proponiendo tu plan.