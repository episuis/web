# EPISUIS — sitio web consolidado

Sitio web ligero para EPISUIS, construido con HTML, CSS y JavaScript sin WordPress ni dependencias de compilación.

Este repositorio es la **fuente canónica del sitio público `episuis.com.mx`**. Su función es mantener la presencia empresarial y editorial de EPISUIS; no sustituye los repositorios operativos de **Vigilancia EPISUIS**, **EPISUIS Producción** ni **SwineEpiDataMx**.

El diseño, la identidad visual, la estructura general, la iconografía actual y la experiencia responsive se consideran **consolidados**. No se contemplan cambios de identidad ni rediseños generales mientras no exista una necesidad funcional concreta.

## Posicionamiento vigente

Desde octubre de 2026, el sitio deja de definir a EPISUIS únicamente como una consultoría.

Definición maestra corta:

> **EPISUIS es una firma técnica especializada en sistemas de producción porcina que combina epidemiología, análisis de datos y soluciones propias para transformar información sanitaria y productiva en decisiones útiles.**

La arquitectura de la oferta se comunica mediante cuatro componentes complementarios:

1. **Consultoría** — servicio especializado construido alrededor de la pregunta y del contexto.
2. **Vigilancia EPISUIS** — infraestructura propia para estructurar y ejecutar proyectos epidemiológicos con trazabilidad.
3. **EPISUIS Producción** — solución propia para organizar información productiva, dar seguimiento a las unidades de producción y generar indicadores útiles.
4. **SwineEpiDataMx** — Plataforma de inteligencia de datos para organizaciones porcinas, orientada a la gestión censal, el análisis territorial y la exploración de información epidemiológica a través del tiempo. En desarrollo y validación.

La fuente de verdad editorial completa está en [`docs/POSICIONAMIENTO.md`](docs/POSICIONAMIENTO.md).

## Función editorial por página

La segunda pasada editorial de octubre de 2026 redujo repeticiones y asignó una función principal a cada página:

- **Home (`index.html`)** — responde qué es EPISUIS, qué puede hacer por el visitante, cuáles son sus cuatro componentes y en qué escalas trabaja.
- **EPISUIS (`sobre.html`)** — responde quién es la firma, cómo piensa, quién está detrás y cuál es su alcance institucional.
- **Consultoría (`consultoria.html`)** — concentra capacidades, proceso de trabajo, decisiones que puede apoyar y entregables.
- **Contacto (`contacto.html`)** — facilita la entrada sin exigir que el visitante conozca de antemano la metodología o el componente adecuado.

Regla editorial: **no repetir de forma extensa en dos páginas una idea que ya tiene una ubicación principal**. Se permiten referencias breves cuando una página debe poder entenderse de manera independiente.

## Estructura

- `index.html` — inicio en español
- `consultoria.html` — consultoría en español
- `sobre.html` — identidad y alcance institucional de EPISUIS
- `contacto.html` — contacto
- `en/` — versión inglesa equivalente, redactada para audiencia internacional y no como traducción literal
- `assets/css/style.css` — sistema visual completo
- `assets/js/main.js` — navegación, animaciones y formulario
- `assets/images/identity/` — logo y favicon
- `assets/images/visuals/` — visuales vectoriales propios
- `docs/POSICIONAMIENTO.md` — fuente de verdad de posicionamiento y comunicación
- `sobre-nosotros/index.html` — puente de migración desde una URL heredada
- `robots.txt` y `sitemap.xml` — SEO técnico
- `CNAME` — dominio personalizado `episuis.com.mx`

## Publicación en GitHub Pages

El sitio se publica desde GitHub Pages usando la rama `main` y la raíz del repositorio. El dominio personalizado `episuis.com.mx` está configurado mediante el archivo `CNAME`.

Relación de infraestructura:

`episuis/web → GitHub Pages → episuis.com.mx`

El repositorio pertenece a la organización GitHub `episuis`. La organización es el contenedor del recurso; las cuentas Owner autorizadas administran GitHub mediante sus propias identidades. El dominio se administra de forma separada en su proveedor correspondiente.

## Formulario de contacto

El formulario está diseñado para captar un primer contacto sin pedir información sanitaria confidencial. Solicita únicamente nombre, organización o institución, correo, ámbito y una descripción breve de lo que se necesita comprender, resolver o desarrollar.

Por decisión de diseño, en su estado actual el formulario **no utiliza un servicio externo ni un endpoint de formularios**. Cuando no existe `data-endpoint`, el sitio genera un correo dirigido a `episuis@gmail.com` con los campos organizados para facilitar el primer contacto.

La posibilidad de conectar posteriormente un servicio de formularios estáticos queda abierta como mejora funcional futura, pero no constituye un pendiente del sitio actual.

## Identidad visual

Dirección consolidada: **red epidemiológica + laboratorio de soluciones**, con elementos de cartografía del riesgo.

Paleta base:

- Verde epidemiológico: `#0F3D36`
- Rosa EPISUIS: `#E6AAAA`
- Marrón profundo: `#662112`
- Grafito: `#4D4D4D`
- Fondo cálido: `#F6F3EE`
- Verde suave: `#E8EEE9`

Los SVG de `assets/images/visuals/` son propios del sitio y pueden editarse como texto. La identidad visual vigente se considera definitiva para esta etapa y no requiere sustitución por otra paleta, estilo iconográfico o sistema gráfico.

## Responsive

La versión de escritorio y la experiencia móvil han sido revisadas y se consideran funcionalmente cerradas.

Regla de mantenimiento: **cambiar primero contenido, no estructura**. Las ampliaciones editoriales deben reutilizar las clases y componentes existentes antes de introducir nuevos patrones. En especial, preservar el comportamiento responsive de `split`, `capability-grid`, `scale-track`, `output-flow`, `process`, `about-panel` y `contact-grid`.

Los cambios futuros deberán responder a necesidades concretas de contenido o funcionalidad, no a un rediseño general.

## SEO e internacionalización

La raíz es español (`es-MX`) y `en/` contiene una versión inglesa adaptada a audiencia técnica internacional.

La actualización editorial y SEO de octubre de 2026 incorporó:

- títulos y metadescripciones específicos por página;
- Open Graph y tarjeta de Twitter en las páginas principales;
- `canonical`, `hreflang` y `x-default` homogéneos;
- sitemap bilingüe actualizado con `lastmod`;
- datos estructurados `Organization` + `WebSite` en Home;
- datos estructurados `Service` en Consultoría;
- actualización de footers para representar Consultoría, Vigilancia, Producción y SwineEpiDataMx;
- posicionamiento semántico alrededor de epidemiología porcina, salud porcina, vigilancia epidemiológica, riesgo, bioseguridad, epidemiología molecular, producción porcina y análisis de datos, sin relleno artificial de palabras clave.

No se utiliza `meta keywords`.

## URL heredada `/sobre-nosotros/`

Una versión anterior del portal utilizó la ruta `https://episuis.com.mx/sobre-nosotros/`. Esa URL puede permanecer temporalmente en índices externos, pero la página canónica vigente es:

```text
https://episuis.com.mx/sobre.html
```

GitHub Pages no permite definir desde este repositorio una redirección HTTP 301 tradicional. Por ello, `sobre-nosotros/index.html` funciona como puente mediante:

- `canonical` a `/sobre.html`;
- `meta refresh` inmediato;
- `window.location.replace()` para navegación del visitante;
- enlace HTML de respaldo.

La URL antigua no se incluye en `sitemap.xml` y no debe reutilizarse como URL canónica.

## Reglas de comunicación importantes

- No definir EPISUIS únicamente como consultoría.
- No posicionar EPISUIS como una empresa de software; la tecnología es una capacidad aplicada al problema.
- Mantener la consultoría como servicio, y Vigilancia EPISUIS, EPISUIS Producción y SwineEpiDataMx como soluciones propias visibles en el sitio. EPISUIS Analítica forma parte de la familia empresarial como suite científica privada de operación interna y no debe presentarse como plataforma pública o producto comercial disponible sin decisión expresa. SwineEpiDataMx conserva su identidad y su infraestructura separada; pertenecer a EPISUIS no autoriza el uso comercial de datos privados. No cambiar navegación ni diseño por esta precisión documental.
- EPISUIS Producción se comunica externamente como producto consolidado.
- En EPISUIS Producción comunicar el valor para el usuario, **no revelar la lógica interna que constituye su ventaja de facilidad de uso**.
- Mantener separados EPISUIS, el perfil académico/profesional y Notas técnicas.
- Las colaboraciones nacionales o internacionales pueden comunicarse como capacidad técnica de EPISUIS sin sustituir la identidad académica del responsable.
- Evitar que Home, EPISUIS y Consultoría repitan extensamente la misma secuencia argumental; cada una debe respetar su función editorial.

## Derechos y reutilización

Este repositorio es público para sostener el sitio institucional y facilitar su despliegue, pero **no es un proyecto open source**.

Los textos, documentación, identidad visual, gráficos, estructura editorial y demás materiales originales de EPISUIS permanecen protegidos. La reutilización sustancial, redistribución, adaptación o creación de trabajos derivados requiere autorización expresa, salvo los usos legítimos de referencia, enlace o cita breve con atribución.

Consultar [`LICENSE`](LICENSE) para el aviso de derechos aplicable al repositorio.

## Pendientes editoriales

- Construir una guía específica para redes sociales — LinkedIn, Facebook e Instagram — con propósito, tono, banco de temas, mensajes reutilizables y reglas de separación entre marca y perfil académico.
- Revisar periódicamente si quedan otras URLs históricas indexadas y, cuando corresponda, crear puentes de migración equivalentes sin incorporarlas al sitemap.

No existen pendientes de rediseño visual ni de corrección general del responsive en esta etapa.

## Integración de SwineEpiDataMx (2026-11-26)
El titular aprueba incorporar SwineEpiDataMx como cuarto componente sin rediseñar el sitio, en ambas lenguas. Navegación compartida en `assets/js/main.js` después de Producción; botones de Inicio y EPISUIS y enlaces de todos los footers conservan URL estática de respaldo y usan la constante `swineEpiDataMxUrl` al cargar JavaScript. URL pública actual https://swineepidatamx.pages.dev/; al aprobar dominio propio actualizar constante y enlaces HTML de respaldo. Producto en desarrollo y validación, modalidades y cotizaciones en su propia portada. No ofrecer acceso operativo ni datos. Ajuste responsive limitado al encabezado para acomodar el enlace adicional. Pendiente comprobar publicación y navegación en escritorio/móvil; no se modifica CNAME, formularios ni proyectos operativos.

2026-11-26: ajuste visual puntual de Sobre/About: cuatro filas con iconos SVG integrados, CSS compartido y responsive, sin cambiar contenido sustantivo ni botones. Validación estructural de ambas lenguas realizada; revisión visual pendiente.


## Auditoría puntual de publicación y consistencia — 2026-12-15

Se realizó una auditoría específica por una discrepancia observada entre una copia pública indexada de `episuis.com.mx` y el estado canónico del repositorio.

### Publicación de SwineEpiDataMx

- `main` contiene SwineEpiDataMx como cuarto componente en `index.html` y `sobre.html`, además de enlaces de respaldo en footers y botones.
- `assets/js/main.js` mantiene la URL pública canónica de SwineEpiDataMx e incorpora dinámicamente el acceso después de Producción en la navegación compartida.
- El commit `240714349f3a6d3ae87ce2966b3866ebe5104980`, que integró SwineEpiDataMx al sitio bilingüe, fue publicado correctamente por GitHub Pages el 2026-11-26 (workflow run `45883838374`, conclusión `success`).
- El último despliegue comprobado de `main`, commit `ddd21b71186d90211197ccec093b13063f1ce8b2`, fue publicado correctamente por GitHub Pages el 2026-12-03 (workflow run `47170677454`, conclusión `success`; pasos de build y deploy completados correctamente).
- Una copia indexada externa consultada el 2026-12-15 todavía mostraba la versión previa de tres componentes. Esa diferencia se interpreta como rezago de caché/indexación externa y no como evidencia de un despliegue fallido, porque los despliegues posteriores a la integración están confirmados como exitosos.
- No se modificó código por este hallazgo.

### Navegación y responsive

Se revisó la lógica del DOM y las reglas responsive vigentes:

- en escritorio amplio (más de 1150 px), la navegación permanece visible y admite los accesos dinámicos a Vigilancia, Producción y SwineEpiDataMx;
- hasta 1150 px, la navegación pasa al menú desplegable existente; los enlaces dinámicos permanecen dentro del mismo elemento `.nav` y, por tanto, se muestran al abrir el menú;
- en móvil (hasta 680 px), el ecosistema de cuatro componentes se apila mediante las reglas existentes y no requiere una estructura distinta;
- no se detectó una condición de código que excluya SwineEpiDataMx por tamaño de pantalla.

Esta comprobación es estructural y de despliegue. No introduce cambios visuales, de paleta, identidad o navegación.

### Formulario de contacto

- `data-endpoint=""` es intencional y no representa un formulario roto.
- Cuando no hay endpoint, `assets/js/main.js` construye un enlace `mailto:episuis@gmail.com` con asunto y cuerpo codificados a partir de los campos del formulario.
- La interfaz en español e inglés informa expresamente bajo el botón que se preparará un correo en la aplicación de correo del visitante.
- Se validó la generación del `mailto:` con caracteres acentuados, correo, ámbito y texto libre; la codificación conserva los campos correctamente.
- No se añadieron servicios externos, servidores, dependencias ni cambios de comportamiento.

### Infraestructura aclarada

El portal principal `episuis.com.mx` se publica mediante **GitHub Pages**, no mediante Cloudflare Pages. La relación vigente es `episuis/web → GitHub Pages → episuis.com.mx`. Algunas soluciones del ecosistema sí utilizan Cloudflare Pages o Workers, pero esa infraestructura es independiente del portal principal.

**Resultado de auditoría:** no se identificó una discrepancia funcional que requiera corrección de código. Se mantiene el sitio sin cambios funcionales y se cierra el pendiente de comprobación de publicación asociado a la integración de SwineEpiDataMx.