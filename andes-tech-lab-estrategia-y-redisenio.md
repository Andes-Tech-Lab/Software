# Andes Tech Lab — Estrategia de marca, marketing y rediseño web

**Documento maestro para implementar la nueva landing page**\
**Versión:** 1.0\
**Fecha:** noviembre de 2026\
**Uso:** contexto e instrucciones para una IA de desarrollo, diseño o
marketing.

------------------------------------------------------------------------

## 1. Objetivo del proyecto

Rediseñar y optimizar la landing page actual de Andes Tech Lab para
convertirla en un activo comercial que genere confianza, contactos
calificados, reuniones, solicitudes de cotización y ventas de productos
digitales propios.

No se busca únicamente una web visualmente atractiva. La página debe
comunicar con claridad qué problemas empresariales resuelve Andes Tech
Lab, demostrar capacidad técnica y facilitar el inicio de una
conversación comercial.

### Restricciones y contexto técnico actual

-   La web actual es una página estática construida principalmente con
    HTML.
-   Actualmente está publicada en GitHub Pages.
-   Todavía no cuenta con dominio propio conectado.
-   Se debe priorizar la mejora y reutilización del HTML, CSS,
    JavaScript y recursos existentes.
-   No migrar a React, Next.js ni incorporar un backend por defecto.
    Evaluar esa necesidad solo si aparece un requerimiento concreto.
-   No eliminar funcionalidades, enlaces o contenido útil sin revisar
    primero su uso.
-   El código fuente actual (`index.html`, CSS, JavaScript y recursos)
    deberá revisarse antes de implementar cambios.

------------------------------------------------------------------------

## 2. Decisiones estratégicas acordadas

| Dimensión | Decisión |
|---|---|
| Posicionamiento | Socio tecnológico para la transformación digital de empresas. |
| Mercado | Pequeñas, medianas y grandes empresas. |
| Objetivos comerciales | Captar proyectos, conseguir reuniones y vender productos propios mediante suscripciones. |
| Cobertura | Perú, con sede en Lima y presencia operativa en Ayacucho y el VRAEM. |
| Modelo | Servicios tecnológicos a medida + productos digitales propios. |
| Personalidad | Profesional, cercana, competente, moderna y orientada a resultados. |

### Principio central de posicionamiento

> No vendemos solamente software. Ayudamos a las empresas a mejorar su
> operación, conectar con sus clientes y crecer mediante tecnología.

Andes Tech Lab no debe parecer únicamente una agencia que desarrolla
páginas web, ni una empresa que vende chatbots. Debe proyectar la
capacidad de comprender un negocio, diseñar una solución tecnológica e
implementarla.

------------------------------------------------------------------------

## 3. Identidad verbal y propuesta de valor

### Marca

**ANDES TECH LAB**

### Mensaje principal recomendado

**Tu socio tecnológico para crecer.**

### Descriptor / tagline

**Digitalizamos. Automatizamos. Transformamos.**

### Frase de apoyo

**Tecnología que entiende tu negocio.**

### Propuesta de valor

Desarrollamos software empresarial, plataformas digitales e inteligencia
artificial para transformar procesos, optimizar operaciones y crear
nuevas oportunidades de negocio.

### Los tres pilares de marca

1.  **Digitalizamos:** software a medida, ERP, CRM, POS, e-commerce y
    aplicaciones.
2.  **Automatizamos:** inteligencia artificial, agentes inteligentes,
    automatización de procesos e integraciones.
3.  **Transformamos:** consultoría tecnológica, diagnóstico y
    transformación digital.

### Tono de comunicación

-   Profesional y claro, sin lenguaje excesivamente técnico.
-   Cercano y consultivo, no agresivo ni insistente.
-   Orientado a problemas y resultados empresariales.
-   Seguro, pero sin prometer resultados que no estén demostrados.
-   Adaptado al mercado peruano.
-   Evitar frases vacías como "somos líderes", "revolucionamos el
    mercado" o "la mejor tecnología" si no existe evidencia.

### Cómo comunicar

Preferir:

-   "Controla tus operaciones desde un solo sistema".
-   "Automatiza tareas repetitivas y libera tiempo para tu equipo".
-   "Diseñamos un sistema adaptado a los procesos de tu empresa".
-   "Solicita una evaluación de tu proyecto".

Evitar:

-   Listas extensas de lenguajes de programación en los mensajes
    principales.
-   Descripciones centradas únicamente en funcionalidades técnicas.
-   Afirmaciones no verificadas sobre ahorros, ventas o productividad.

------------------------------------------------------------------------

## 4. Sistema visual: tipografía y paleta de colores

### Decisión de diseño

**No realizar un cambio radical de identidad visual.** Conservar la
estética oscura, premium y tecnológica con acentos dorados que ya
caracteriza a la web. Refinar tipografías, contraste, consistencia y
jerarquía visual.

La tipografía y la paleta que siguen son la propuesta recomendada para
la nueva versión; deben implementarse como un sistema consistente y
validarse en escritorio y móvil.

### 4.1 Tipografías recomendadas

Usar un máximo de cuatro familias, cada una con una función clara:

| Uso | Familia recomendada | Aplicación |
|---|---|---|
| Títulos y encabezados | **Sora** | H1, H2, títulos de tarjetas y mensajes principales. |
| Texto de lectura | **Inter** | Párrafos, descripciones, formularios y navegación. |
| Etiquetas técnicas | **IBM Plex Mono** | Eyebrows, categorías, números de sección, metadatos y pequeños indicadores. |
| Acentos editoriales | **Cormorant Garamond Italic** | Palabras o frases cortas destacadas en cursiva dorada. |

#### Reglas tipográficas

-   Sora: pesos 500, 600 y 700.
-   Inter: pesos 400, 500 y 600.
-   IBM Plex Mono: pesos 400 y 500.
-   Cormorant Garamond: peso 500 o 600, únicamente en cursiva.
-   No usar Cormorant para párrafos largos.
-   No utilizar tipografía monoespaciada en todo el cuerpo de texto.
-   Mantener títulos grandes, pero evitar que ocupen demasiadas líneas
    en móvil.
-   Párrafos con ancho de lectura controlado, altura de línea cómoda y
    contraste suficiente.
-   Usar `clamp()` en tamaños fluidos cuando corresponda.
-   Priorizar carga eficiente y `font-display: swap`; si se usan Google
    Fonts, evaluar alojar archivos localmente para mejorar control y
    rendimiento.

#### Ejemplo de jerarquía

-   H1: Sora 700, grande y compacto.
-   H2: Sora 600.
-   H3: Sora 600.
-   Body: Inter 400/500.
-   Labels: IBM Plex Mono 400, mayúsculas y tracking moderado.
-   Frase editorial: Cormorant Garamond Italic.

### 4.2 Paleta de colores recomendada

| Token | Hex | Uso |
|---|---|---|
| `--color-bg` | `#171512` | Fondo principal. |
| `--color-surface` | `#211D18` | Secciones y tarjetas. |
| `--color-surface-elevated` | `#2A241D` | Tarjetas destacadas, paneles y hover. |
| `--color-gold` | `#C7A64A` | Acentos, enlaces destacados y detalles de marca. |
| `--color-gold-light` | `#D8BC70` | Hover, pequeños detalles y énfasis. |
| `--color-cream` | `#F3EFE5` | Títulos y texto principal. |
| `--color-text` | `#D5CEC1` | Texto secundario de lectura. |
| `--color-muted` | `#A79E90` | Metadatos y textos terciarios (contraste ≈ 6.9:1 sobre el fondo, cumple WCAG AA). |
| `--color-border` | `#40372B` | Bordes y separadores. |
| `--color-success` | `#4CBB78` | Estados positivos, solo cuando corresponda. |

#### Reglas de color

-   El fondo oscuro debe dominar.
-   El dorado se utiliza como acento, no como color de párrafos
    extensos.
-   El color crema debe reservarse para títulos y texto de alta
    prioridad.
-   El texto secundario debe tener contraste suficiente; no usar tonos
    marrones demasiado cercanos al fondo.
-   Usar verde únicamente para WhatsApp o estados positivos. No
    convertirlo en un segundo color principal de marca.
-   Evitar múltiples colores de acento sin una función definida.
-   Revisar contraste WCAG, especialmente en textos pequeños.
-   Mantener consistencia en botones, bordes, tarjetas, estados hover y
    formularios.

### 4.3 Dirección visual

-   Mantener la estética premium, oscura y tecnológica.
-   Utilizar interfaces reales de los productos de Andes Tech Lab en
    lugar de imágenes genéricas de circuitos.
-   Preferir mockups de dashboards, aplicaciones móviles, ERP/CRM y
    agentes IA.
-   Usar bordes finos y discretos, sombras moderadas y espacios amplios.
-   Evitar exceso de cajas, líneas decorativas, gradientes y
    animaciones.
-   El diseño debe ser sobrio, legible, responsive y orientado a
    conversión.

------------------------------------------------------------------------

## 5. Arquitectura definitiva de la landing page

La página principal debe seguir el proceso mental de un potencial
cliente:

1.  ¿Esta empresa puede ayudarme?
2.  ¿Entiende mi negocio?
3.  ¿Tiene capacidad para resolver mi problema?
4.  ¿Puedo confiar en ella?
5.  ¿Cómo puedo contratarla?

### Navegación principal

Reducir el menú actual y utilizar:

-   Soluciones
-   Industrias
-   Proyectos
-   Nosotros
-   Contacto
-   Botón destacado: **Hablemos**

El apartado "Para contadores" no debe ocupar un lugar principal en la
navegación general. Debe convertirse en una página vertical
independiente. El FAQ puede permanecer dentro de la landing.

### Sección 1 — Hero

**Objetivo:** comunicar propuesta de valor en los primeros segundos y
dirigir al visitante a una acción.

#### Copy recomendado

Eyebrow: `TECNOLOGÍA PARA EMPRESAS · PERÚ`

H1: **Transformamos negocios a través de la tecnología.**

Frase destacada: **Tu empresa tiene potencial. Nosotros desarrollamos
cómo llevarlo más lejos.**

Texto: "Diseñamos e implementamos software empresarial, aplicaciones web
y móviles, automatización e inteligencia artificial para ayudarte a
gestionar mejor, optimizar procesos y crecer."

CTA principal: **Solicitar asesoría tecnológica**

CTA secundario: **Explorar proyectos**

Datos de confianza posibles:

-   14+ años de experiencia empresarial.
-   79+ destinos registrados en Explora Perú.
-   Cobertura nacional.

**Importante:** usar estos datos únicamente en el contexto correcto y
mantenerlos actualizados. Los 14 años corresponden a experiencia
ejecutiva/empresarial, no necesariamente a años de ingeniería de
software.

#### Dirección visual del Hero

-   Mantener la estética oscura y dorada.
-   Utilizar el espacio derecho para una composición de interfaces
    reales:
    -   Dashboard empresarial o ERP.
    -   Aplicación móvil.
    -   Interfaz de agente IA.
-   No usar ilustraciones genéricas de circuitos como elemento
    principal.
-   CTA principal visible sin hacer scroll.
-   En móvil, ordenar título, texto, botones y visual de forma natural.

### Sección 2 — Confianza y experiencia

Título: **Experiencia empresarial. Ingeniería tecnológica. Soluciones
reales.**

Texto: "Combinamos visión de negocio, conocimiento operativo e
ingeniería de software para desarrollar tecnología que responde a
necesidades reales de las empresas."

Elementos:

-   Experiencia en gestión empresarial.
-   Ingeniería de software full-stack.
-   Productos y plataformas propias.
-   Experiencia operativa en diferentes sectores del Perú.

Incluir un bloque secundario de capacidades tecnológicas: React,
Next.js, Node.js, Python, PostgreSQL y otras tecnologías realmente
utilizadas.

No convertir el stack tecnológico en el argumento comercial principal.

### Sección 3 — Soluciones

Título: **Soluciones tecnológicas para cada etapa de tu negocio.**

Subtítulo: "Desde digitalizar una operación hasta desarrollar una
plataforma empresarial completa, diseñamos soluciones adaptadas a tus
objetivos."

Seis categorías:

#### 1. Sistemas empresariales ERP y CRM

"Centraliza operaciones, inventarios, ventas, clientes y procesos
administrativos."

Capacidades: ERP · CRM · POS · Inventarios · Reportes y dashboards.

#### 2. Desarrollo de software a medida

"Creamos sistemas y plataformas adaptados a los procesos específicos de
tu empresa."

Capacidades: Sistemas web · APIs · Integraciones · Plataformas
empresariales.

#### 3. Aplicaciones móviles

"Conecta con tus clientes y digitaliza operaciones desde dispositivos
móviles."

Capacidades: iOS · Android · Aplicaciones multiplataforma · React
Native.

#### 4. Inteligencia artificial y automatización

"Automatiza tareas, atiende clientes y conecta tus herramientas
empresariales."

Capacidades: Agentes IA · WhatsApp · Automatización de procesos ·
Workflows · Integraciones.

#### 5. E-commerce y plataformas digitales

"Desarrollamos canales de venta digital y plataformas para conectar
empresas con clientes."

Capacidades: Tiendas virtuales · Marketplaces · Catálogos · Integración
de pagos.

#### 6. Consultoría y transformación digital

"Identificamos oportunidades, evaluamos herramientas y diseñamos una
hoja de ruta tecnológica."

Capacidades: Diagnóstico · Arquitectura · Estrategia · Implementación.

Cada tarjeta debe incluir un enlace "Conocer solución" que lleve a una
página detallada o sección específica.

### Sección 4 — Industrias

Título: **Entendemos cómo funciona tu negocio.**

Industrias y necesidades:

| Industria | Necesidades y soluciones |
|---|---|
| Retail y comercio | Inventarios, ventas, ERP, CRM y e-commerce. |
| Restaurantes | Pedidos, cocina, caja, reservas y delivery. |
| Servicios y operaciones | Clientes, turnos, pagos y control operativo. |
| Turismo | Reservas, mapas, destinos y plataformas digitales. |
| Empresas e instituciones | Sistemas a medida, integraciones y transformación digital. |

Los ejemplos deben ayudar al visitante a reconocer su propio negocio. No
presentar soluciones que no se puedan desarrollar o entregar.

### Sección 5 — Portafolio

Título: **Tecnología aplicada a proyectos reales.**

Subtítulo: "Desarrollamos productos digitales propios y soluciones
tecnológicas para diferentes industrias. Conoce lo que podemos construir
contigo."

Proyectos que deben evaluarse para esta sección:

| Proyecto | Enfoque | Acción |
|---|---|---|
| Explora Perú | Turismo digital | Explorar plataforma |
| Living Andes Store | E-commerce | Visitar tienda |
| RestaurantOS | Gestión de restaurantes | Solicitar demo |
| ZapatosPOS | Retail y punto de venta | Solicitar demo |
| ParkWash Manager | Gestión operativa | Solicitar demo |

Para cada proyecto:

-   Problema que resuelve.
-   Solución propuesta.
-   Funcionalidades principales.
-   Capturas reales.
-   Estado del producto.
-   CTA correspondiente.

Etiquetas de estado permitidas:

-   Producto operativo.
-   Producto en beta.
-   En desarrollo.
-   Proyecto implementado.

No presentar un producto en desarrollo como si ya estuviera
comercialmente disponible. No inventar clientes, testimonios, métricas
ni resultados.

### Sección 6 — Metodología

Título: **De una necesidad a una solución tecnológica.**

Cinco pasos:

1.  **Diagnóstico:** comprendemos el negocio, los procesos y los
    objetivos.
2.  **Diseño de solución:** definimos funcionalidades, alcance,
    arquitectura y presupuesto.
3.  **Desarrollo:** construimos y validamos progresivamente la solución.
4.  **Implementación:** desplegamos el sistema, configuramos servicios y
    acompañamos la puesta en marcha.
5.  **Soporte y evolución:** brindamos soporte y proponemos mejoras.

Esta sección debe reducir la incertidumbre de contratar un proyecto de
software.

### Sección 7 — Nosotros y fundador

Título: **Tecnología que entiende el terreno.**

Texto institucional: "Andes Tech Lab nace de la combinación entre
experiencia empresarial e ingeniería de software. Creemos que la
tecnología debe responder a problemas reales, ser accesible y generar
valor para quienes la implementan.

Desde Lima, con presencia en Ayacucho y el VRAEM, desarrollamos
soluciones digitales para empresas, emprendimientos e instituciones que
buscan evolucionar mediante la innovación."

Perfil: **Pablo Guzmán — Founder & Tech Lead**

Texto: "Combino 14 años de experiencia ejecutiva en gestión empresarial
y agronegocios con experiencia práctica en ingeniería de software y
desarrollo de productos digitales.

Mi enfoque es conectar la estrategia empresarial con soluciones
tecnológicas que puedan implementarse, utilizarse y generar valor."

Incluir:

-   Fotografía profesional.
-   LinkedIn.
-   Capacidades técnicas.
-   Experiencia empresarial.

Diferenciar claramente experiencia ejecutiva y experiencia específica en
desarrollo de software.

### Sección 8 — FAQ

Preguntas recomendadas:

1.  ¿Cuánto cuesta desarrollar un software a medida?
2.  ¿Puedo contratar un ERP o CRM personalizado?
3.  ¿Trabajan con pequeñas empresas?
4.  ¿Puedo solicitar una demostración?
5.  ¿Quién es propietario del software desarrollado?
6.  ¿Qué sucede después de implementar el sistema?
7.  ¿Ofrecen soporte y mantenimiento?
8.  ¿Pueden integrar sistemas existentes?

Las respuestas deben ser concretas, transparentes y evitar promesas
contractuales no confirmadas.

### Sección 9 — Contacto

Título: **¿Qué oportunidad podemos desarrollar juntos?**

Texto: "Cuéntanos qué necesita tu empresa. Evaluaremos tu requerimiento
y te ayudaremos a identificar la solución tecnológica más adecuada."

Campos:

-   Nombre.
-   Empresa.
-   Correo o WhatsApp.
-   Tipo de solución.
-   Descripción del proyecto.

CTA:

-   Solicitar cotización.
-   Hablar por WhatsApp.

No exigir presupuesto en el primer formulario. Evitar formularios
largos.

------------------------------------------------------------------------

## 6. Página independiente para estudios contables

La sección actual "Software e IA para Estudios Contables" debe
convertirse en una landing vertical:

`/soluciones/estudios-contables/`

Debe conservar el valor de la propuesta existente:

-   Sistemas de ventas/POS.
-   Reportes y procesos administrativos.
-   Chatbots con IA.
-   Automatización de consultas.
-   Alianzas y referidos con estudios contables.

No debe dominar la página principal de Andes Tech Lab.

------------------------------------------------------------------------

## 7. Conversión y llamadas a la acción

### CTA principales

Usar mensajes orientados a una acción clara:

-   Solicitar asesoría tecnológica.
-   Solicitar cotización.
-   Solicitar una demostración.
-   Hablar por WhatsApp.
-   Explorar proyectos.

Evitar botones genéricos como "Más información" cuando pueda utilizarse
una acción más concreta.

### WhatsApp

-   Mantener un botón flotante visible, sin tapar contenido.
-   Configurar un mensaje inicial que identifique el origen o servicio
    consultado.
-   Medir clics en WhatsApp.
-   Evitar abrir conversaciones con mensajes demasiado largos o
    promocionales.

### Formulario

-   Mostrar mensajes claros de validación.
-   Confirmar el envío de forma accesible.
-   Proteger el formulario contra spam.
-   Informar cómo se utilizarán los datos.
-   No afirmar que el formulario funciona hasta verificar el servicio de
    recepción.

------------------------------------------------------------------------

## 8. SEO, dominio y analítica

La web está publicada en GitHub Pages y todavía no tiene un dominio
propio conectado.

### Dominio

Adquirir y conectar un dominio coherente con la marca. Verificar
disponibilidad antes de decidirlo.

### SEO técnico

Implementar:

-   `title`: Andes Tech Lab \| Software, ERP, CRM e IA en Perú.
-   Meta description: "Desarrollo de software a medida, sistemas ERP y
    CRM, aplicaciones web y móviles, automatización e IA para empresas
    en Perú."
-   Un H1 principal y jerarquía ordenada de H2/H3.
-   Canonical con la URL definitiva.
-   `sitemap.xml`.
-   `robots.txt`.
-   Open Graph y social sharing image.
-   Favicon.
-   Datos estructurados Organization y Service cuando corresponda.
-   Imágenes optimizadas, nombres descriptivos y textos alternativos.
-   URLs limpias y enlaces internos.

### Páginas comerciales futuras

Crear contenido independiente y útil para:

-   Desarrollo de software a medida en Perú.
-   Desarrollo e implementación de sistemas ERP.
-   Desarrollo e implementación de CRM.
-   Automatización empresarial con IA.
-   Desarrollo de aplicaciones móviles.
-   Desarrollo de tiendas virtuales.
-   Soluciones para retail.
-   Soluciones para restaurantes.
-   Soluciones para estudios contables.

No crear páginas delgadas o duplicadas solo para acumular palabras
clave. Cada página debe responder a una intención de búsqueda concreta.

### Analítica

Configurar:

-   Google Analytics 4.
-   Google Search Console.
-   Eventos de clic en WhatsApp.
-   Envíos de formularios.
-   Solicitudes de demostración.
-   Solicitudes de cotización.
-   Visitas a fichas de productos.
-   Fuente/campaña de cada lead.

------------------------------------------------------------------------

## 9. Estrategia de adquisición comercial

La web debe ser el centro de un sistema comercial.

### Canales

1.  **Google y SEO:** captar empresas que buscan ERP, CRM, software a
    medida y automatización.
2.  **LinkedIn:** construir autoridad, compartir proyectos y contactar
    decisores.
3.  **Prospección directa:** contactar empresarios, identificar
    necesidades y ofrecer diagnósticos.
4.  **Meta Ads y Google Ads:** campañas segmentadas por necesidad y
    sector.

No promocionar Andes Tech Lab de forma genérica en todas las campañas.
Crear campañas por problema:

-   Control de inventario.
-   Gestión de ventas.
-   Automatización de atención al cliente.
-   Implementación de ERP o CRM.
-   Desarrollo de aplicaciones.
-   Automatización con IA.

Cada campaña debe dirigir a la página específica de la solución.

------------------------------------------------------------------------

## 10. Indicadores de rendimiento

Medir mensualmente:

| Indicador | Definición |
|---|---|
| Visitantes | Tráfico recibido. |
| Leads | Personas que dejan sus datos o inician contacto. |
| Contactos WhatsApp | Conversaciones iniciadas desde la web. |
| Leads calificados | Empresas con necesidad y capacidad de contratación. |
| Reuniones | Diagnósticos realizados. |
| Propuestas | Cotizaciones enviadas. |
| Conversiones | Proyectos contratados. |
| MRR | Ingresos recurrentes por suscripciones. |

Separar:

-   Ingresos de proyectos de desarrollo a medida.
-   Ingresos recurrentes de productos propios.

No confundir visitas o clics con clientes ni asumir tasas de conversión
sin datos.

------------------------------------------------------------------------

## 11. Plan de implementación de 30 días

### Semana 1 — Posicionamiento

-   Definir textos y mensajes comerciales.
-   Reorganizar navegación.
-   Reescribir Hero y servicios.
-   Definir CTA principales.

### Semana 2 — Diseño y portafolio

-   Mejorar tarjetas y secciones.
-   Incorporar imágenes reales.
-   Completar fichas de productos.
-   Crear sección de metodología.

### Semana 3 — Infraestructura

-   Comprar y conectar dominio.
-   Implementar SEO técnico.
-   Configurar Analytics y Search Console.
-   Configurar formularios y seguimiento.

### Semana 4 — Comercialización

-   Publicar páginas comerciales prioritarias.
-   Preparar campañas.
-   Contactar potenciales clientes.
-   Medir leads y oportunidades.

------------------------------------------------------------------------

## 12. Prioridades de implementación

No modificar toda la web de golpe. Trabajar por entregables.

### Prioridad 1

-   Hero.
-   Propuesta de valor.
-   CTA.
-   Sección de confianza.
-   Soluciones comerciales.

### Prioridad 2

-   Industrias.
-   Portafolio.
-   Fichas de productos.
-   Metodología de trabajo.

### Prioridad 3

-   Nosotros y fundador.
-   FAQ.
-   Contacto.
-   Footer.

### Prioridad 4

-   SEO técnico.
-   Dominio.
-   Analítica.
-   Páginas verticales.
-   Campañas.

------------------------------------------------------------------------

## 13. Instrucciones para la IA que implemente este documento

Antes de modificar código:

1.  Inspeccionar el proyecto y todos los archivos relevantes.
2.  Identificar el HTML, CSS, JavaScript, fuentes, imágenes y enlaces
    existentes.
3.  Documentar brevemente la estructura actual.
4.  Identificar funcionalidades que deben conservarse.
5.  Detectar problemas responsive, accesibilidad, rendimiento y SEO.
6.  Presentar un plan de cambios antes de hacer una reconstrucción
    amplia.

Durante la implementación:

-   Reutilizar componentes, estilos y recursos útiles.
-   Mantener la identidad visual oscura y dorada.
-   Aplicar el nuevo sistema tipográfico y la paleta de manera
    consistente.
-   Priorizar diseño responsive, accesibilidad y rendimiento.
-   No inventar testimonios, clientes, certificaciones, cifras,
    resultados ni estados de productos.
-   No presentar funcionalidades futuras como si estuvieran disponibles.
-   No agregar servicios que Andes Tech Lab no pueda entregar.
-   No eliminar enlaces o funcionalidades existentes sin evaluar su
    impacto.
-   Mantener una navegación clara y CTA medibles.
-   Optimizar imágenes y evitar dependencias innecesarias.
-   No introducir frameworks o servicios de pago sin justificar su
    necesidad.

Al terminar:

1.  Entregar un resumen de los cambios.
2.  Enumerar los archivos modificados.
3.  Indicar qué datos o imágenes reales faltan.
4.  Señalar formularios, analítica o integraciones pendientes de
    configurar.
5.  Probar navegación, enlaces, responsive y accesibilidad básica.
6.  Verificar metadatos, títulos, encabezados y carga de recursos.
7.  No declarar una funcionalidad como operativa sin haberla probado.

------------------------------------------------------------------------

## 14. Criterio de éxito

La nueva landing debe conseguir que un empresario comprenda rápidamente:

-   Qué es Andes Tech Lab.
-   Qué problemas empresariales puede resolver.
-   Qué soluciones ofrece.
-   Qué productos y proyectos ha desarrollado.
-   Por qué puede confiar en la empresa.
-   Cómo solicitar una asesoría, demostración o cotización.

**Objetivo final de marca y conversión:**

> Cuando un empresario visite Andes Tech Lab, no debe pensar solamente
> "esta empresa desarrolla aplicaciones", sino: "Esta empresa puede
> ayudarme a resolver problemas de mi negocio. Quiero conversar con
> ellos".

------------------------------------------------------------------------

## 15. Decisiones pendientes antes de implementar

Puntos detectados en la revisión del documento frente al `index.html`
actual. Resolver antes de empezar la Prioridad 1.

### Decisiones tomadas (14 de noviembre de 2026)

| # | Tema | Decisión |
|---|---|---|
| 1 | H1 | "Transformamos negocios a través de la tecnología." como H1; "Tu socio tecnológico para crecer" como apoyo. |
| 2 | Suscripciones | Botón "Solicitar demo" por producto + frase de planes mensuales y anuales. Sin precios publicados. |
| 3 | Frase del Hero | "Tu empresa tiene potencial. Nosotros te ayudamos a llevarlo más lejos." |
| 4 | Cobertura | "Atención remota en todo el Perú". |
| 5 | Explora Perú | Dato movido a su ficha como "79+ destinos locales destacados". |
| 6 | Tipografías | Las del documento: Sora, Inter, IBM Plex Mono y Cormorant Garamond Italic. |
| 7 | Colores | Paleta del documento; se eliminan azul, rojo y tierra. |
| 8 | WhatsApp | Conserva su verde oficial `#25D366`. |
| 9 | Dominio | Aún sin dominio: canonical apunta a GitHub Pages, listo para cambiar. |
| 10 | Formulario | Arma el mensaje y lo abre directamente en WhatsApp. |
| 11 | og-image | Se quita por ahora. |
| 12 | Enlaces de soluciones | Llevan al formulario de contacto con la solución preseleccionada. |
| 13 | Calendario | Dominio y analítica se adelantan. |

### ParkWash Manager (14 de noviembre de 2026)

- Competidor directo de referencia: carwash.pe (US$ 15/mes o US$ 99/año,
  14 días gratis).
- Estado: en desarrollo, sin clientes reales todavía → etiqueta
  "En desarrollo · Acceso anticipado". No usar testimonios ni cifras.
- Precio: S/ 400 al año (≈ S/ 33/mes). Prueba gratis: 15 días.
- Funciones confirmadas: caja y cobros, tickets por WhatsApp o impresos,
  comisiones de lavadores y control de personal.
- No confirmado (no publicar aún): cochera / entrada y salida de
  vehículos / historial por placa.
- Registro: https://www.admintienda.store/ (al ingresar por primera vez
  se elige el sistema).
- Página: `/productos/parkwash/`.

### Contenido y mensajes

- [ ] **H1 definitivo:** ¿"Tu socio tecnológico para crecer." (§3) o
      "Transformamos negocios a través de la tecnología." (§5, Hero)?
- [ ] **Frase destacada del Hero:** "Nosotros desarrollamos *cómo*
      llevarlo más lejos" es gramaticalmente forzada. Alternativa:
      "Nosotros te ayudamos a llevarlo más lejos."
- [ ] **"Cobertura nacional":** no coincide con "Lima, Ayacucho y el
      VRAEM". Confirmar o reemplazar por "Atención remota en todo el
      Perú".
- [ ] **"79+ destinos en Explora Perú":** dato poco relevante como
      prueba de confianza en el Hero; evaluar moverlo a la ficha de
      Explora Perú.
- [ ] **Suscripciones:** el objetivo de vender productos por suscripción
      (y medir MRR) no tiene sección ni CTA en la landing. Definir dónde
      se presentan planes, precios o "Solicitar demo / Probar".

### Diseño

- [ ] **Tipografías:** el sitio usa hoy Syne, Instrument Serif y Space
      Mono. Cambiar a cuatro familias nuevas contradice "no realizar un
      cambio radical". Evaluar reducir a tres (p. ej. mantener
      Instrument Serif como acento en lugar de Cormorant).
- [ ] **Colores actuales sin destino:** `--sky`, `--inca-red` y
      `--earth` se usan hoy (insignia IA, números de servicio). Decidir
      si se eliminan o qué token los reemplaza.
- [ ] **Verde de WhatsApp:** aclarar que el botón de WhatsApp conserva
      `#25D366` y que `--color-success` es solo para estados.

### Técnico

- [ ] **Dominio vs. canonical:** `index.html` ya declara canonical y
      `og:url` como `https://andestechlab.com/` y referencia
      `og-image.jpg`, que no existe en el repositorio. Confirmar si el
      dominio está comprado; si no, ajustar a la URL de GitHub Pages.
- [ ] **Formulario:** hoy solo muestra un `alert`. Elegir un servicio
      compatible con sitio estático (Formspree, Web3Forms u otro) e
      incluir aviso de tratamiento de datos (Ley 29733).
- [ ] **Enlaces "Conocer solución":** mientras no existan las páginas
      detalladas, apuntar a anclas internas para evitar enlaces rotos.
- [ ] **Página `/soluciones/estudios-contables/`:** en GitHub Pages se
      crea como carpeta con su propio `index.html`; revisar rutas
      relativas de recursos.
- [ ] **Calendario vs. prioridades:** dominio y analítica están en la
      semana 3 del plan, pero figuran como Prioridad 4. Alinear.

------------------------------------------------------------------------

**Fin del documento maestro — Andes Tech Lab**
