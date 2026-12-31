<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/portada-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/portada-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-dark.svg">
  <img src="assets/portada-light.svg" width="100%" alt="Pablo González, ingeniero de software full stack. Sistemas industriales y empresariales, agentes de IA, web y móvil, UI/UX, integraciones, servidores y robótica.">
</picture>
</p>

Convierto procesos que viven en hojas de Excel y papeles en sistemas que la gente usa todos los días. Trabajo en León, Guanajuato, y estudio la Maestría en Tecnologías Web y Móvil.

## Proyectos

### Revisor de expedientes

Subes los documentos de un mismo asunto y te avisa qué falta y qué no coincide. También puedes preguntarle, y cada respuesta abre la página de donde salió.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/revisor-app-movil.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/revisor-app-fija.webp">
  <img src="assets/revisor-app.webp" width="100%" alt="Al preguntar cuándo termina el contrato se iluminan las páginas que se consultan. Después aparece la respuesta y una línea la une con la frase resaltada en el documento.">
</picture>
</p>

La IA lee y propone, el código comprueba y una persona decide:

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/revisor-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/revisor-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/revisor-dark.svg">
  <img src="assets/revisor-light.svg" width="100%" alt="Dos recorridos. Revisión: subes los PDF, la IA lee los datos, el código los comprueba, las reglas los comparan y una persona decide. Preguntas: haces una pregunta, el agente busca, el código revisa la cita y, si no la acepta, el agente vuelve a buscar; al final sale la respuesta con su página.">
</picture>
</p>

- **RAG con citas comprobadas.** Busca por significado y por palabras, con pgvector y PostgreSQL. Si la cita no está en la página o no trae esa cifra, la frase se descarta.
- **Agente con límites.** Está hecho con LangGraph, tiene un máximo de vueltas y ninguna de sus herramientas cambia datos.
- **Costo a la vista.** Registra tokens, costo y duración de cada llamada, y se detiene al llegar a un límite diario.
- **Aciertos medidos.** Cada casilla es una prueba con respuesta conocida, sobre ocho expedientes inventados:

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/aciertos-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/aciertos-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/aciertos-dark.svg">
  <img src="assets/aciertos-light.svg" width="100%" alt="239 de 242 datos bien leídos, 9 de 9 errores detectados y 27 de 30 respuestas correctas.">
</picture>
</p>

Python, Django, Celery, HTMX y Gemini, con pruebas automáticas en cada cambio. [Ver el código](https://github.com/Pavloh-sudo/revisor-expedientes) · [Cómo se midió](https://github.com/Pavloh-sudo/revisor-expedientes#resultados)

### Falta Uno

Para cuando ya hay cancha y falta gente. Publicas el partido, compartes el enlace en el grupo y cada quien aparta su posición. Si a la hora límite no se llena, se devuelve todo.

<img src="assets/falta-uno.webp" width="100%" alt="Tres pantallas de Falta Uno: la portada, un partido de fútbol 7 al que le faltan 2 de 14 jugadores y la alineación con los lugares libres en la cancha.">

Aplicación web instalable con Node.js y SQLite, sin frameworks. Incluye básquet en silla de ruedas y datos de acceso de cada cancha, y está diseñada para cumplir WCAG 2.2 AA. El pago es simulado. [Ver el código](https://github.com/Pavloh-sudo/falta-uno).

### Tienda en línea con despliegue automático

Una tienda en Angular que se publica sola en un VPS con cada cambio, detrás de un firewall que bloquea inyecciones SQL y XSS.

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/tienda-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/tienda-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/tienda-dark.svg">
  <img src="assets/tienda-light.svg" width="100%" alt="Un push a GitLab construye la imagen con BuildKit, la guarda en el registro y la despliega por SSH. El visitante entra por HTTPS y pasa por Nginx y ModSecurity antes de llegar a la tienda.">
</picture>
</p>

Certificados de Let's Encrypt que se renuevan solos, reglas OWASP CRS y contenedores que se pueden escalar.

### Controlate

[App de finanzas personales para iPhone](https://github.com/Pavloh-sudo/Controlate), hecha con Swift 6 y SwiftData. Te dice cuánto puedes gastar hoy, te avisa antes de cada cobro y simula una compra antes de hacerla.

### Proyectos anteriores

- **[FashionFinder](https://github.com/Pavlitoh/FashionFinder).** App en Flutter para encontrar tiendas de moda y sus sucursales en el mapa. Hecha en equipo.
- **[Registro de casos](https://github.com/Pavlitoh/App-Mono-GeoS).** API con TypeScript, Express y MongoDB que guarda casos con su ubicación y los avisa por correo.
- **[Punto de venta](https://github.com/Pavlitoh/PuntoVenta).** App de escritorio para Mac en Swift, con productos, compras, ventas y usuarios.

## IA y automatización

- **Procesos.** Reviso cómo trabaja cada área y paso lo que hacen en Excel y papel a flujos con responsables, estados y avisos.
- **Agentes y RAG.** [Revisor de expedientes](https://github.com/Pavloh-sudo/revisor-expedientes) que consulta documentos, responde con citas y mide sus propios aciertos.
- **LLMs con salida estructurada.** [Prototipo con FastAPI y Gemini](https://github.com/Pavloh-sudo/fastapi-gemini-capital-humano-demo) que convierte mensajes en lenguaje natural en datos validados con Pydantic, conserva el estado de la conversación y maneja los errores del modelo.
- **Control y seguridad.** El modelo interpreta; las reglas las aplica el código y las decisiones las toma una persona. No escribe SQL ni aprueba, y las claves nunca llegan al navegador.
- **Integraciones.** APIs REST propias y de terceros, como relojes checadores, con cola de envíos, verificación y registro de cada cambio.
- **Reportes y datos.** Importación, limpieza y conciliación de archivos de Excel, consultas en PostgreSQL y reportes listos para descargar.
- **Tareas en segundo plano.** Celery y Redis para sincronizar, avisar y procesar sin detener a la gente.
- **Capacitación.** Manuales paso a paso para personas sin perfil técnico y experiencia como docente.

## Lo que he hecho

- **Sistemas industriales y agrícolas.** Mapeo geoespacial, visualización interactiva de terrenos y análisis de superficie, elevación y pendientes.
- **Robótica.** Configuración y puesta en marcha de robots Dobot, humanoide y hexápodo, con centros de control en Python, simulador, seguimiento de personas y recorridos con LiDAR.
- **Sistemas empresariales.** Plataforma de Capital Humano desarrollada en equipo: reclutamiento, expedientes digitales, asistencia y autorizaciones, con Django, PostgreSQL, Redis, Celery y Flutter Web.
- **Kioscos y apps multiplataforma.** Registro de información en pantallas táctiles, reportes en Excel y datos reunidos de varias sedes.
- **Infraestructura.** CI/CD, Docker, Nginx y servidores Linux y Windows, con respaldos y verificación en cada despliegue.
- **Sitios web.** Portales empresariales y catálogos digitales, con mejoras de rendimiento, SEO y experiencia de usuario.

Ingeniero en Software y Sistemas Computacionales. AWS Certified Cloud Practitioner.

## Frontend y UI/UX

Diseño antes de programar: investigo a quién le sirve, armo el design system y el prototipo en Figma, lo pruebo con personas y corrijo. Una muestra de los componentes, colores y estados que diseño:

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/design-system-movil.webp">
  <img src="assets/design-system.webp" width="100%" alt="Design system de Falta Uno en Figma: íconos, dorsales, botones con sus estados, colores con contraste, pizarra de posiciones y marcadores.">
</picture>
</p>

- **Design system.** Atomic Design en Figma, variables de color, espacio y tamaño, y componentes con sus variantes y estados.
- **Investigación.** Benchmarking, user personas, recorridos y prototipos navegables.
- **Usabilidad.** Leyes de Hick y Fitts: una acción principal por pantalla, pocas opciones y botones al alcance del pulgar.
- **Accesibilidad.** WCAG 2.2: contraste, teclado, foco visible, zoom al 200 %, estados que no dependen del color y revisión con axe-core.
- **Pruebas con usuarios.** Misiones en Maze, encuestas SUS y ajustes según los resultados.
- **En código.** Componentes reutilizables en Flutter, Angular y JavaScript, temas de color, diseño responsivo, estados de carga sin brincos y tablas que solo arman lo que se ve.

### Principios de usabilidad de Nielsen

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/nielsen-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/nielsen-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/nielsen-dark.svg">
  <img src="assets/nielsen-light.svg" width="100%" alt="Las 10 heurísticas de Nielsen. 1. Visibilidad del estado: Que siempre se sepa qué está pasando: avance, carga y resultado. 2. Relación con el mundo real: Palabras y orden que la gente ya usa, sin términos técnicos. 3. Control y libertad: Salidas claras: cancelar, regresar y deshacer. 4. Consistencia y estándares: Lo mismo se ve y se comporta igual en todas las pantallas. 5. Prevención de errores: Formato a la vista, límites y confirmación antes de lo irreversible. 6. Reconocer antes que recordar: Opciones visibles, íconos con texto y ubicación siempre clara. 7. Flexibilidad y eficiencia: Atajos, filtros y caminos cortos para quien lo usa a diario. 8. Diseño estético y minimalista: Solo lo necesario, con una acción principal por pantalla. 9. Ayuda para corregir errores: Mensajes que dicen qué falló y cómo resolverlo. 10. Ayuda y documentación: Guías breves en el momento en que hacen falta.">
</picture>
</p>

### Principios de la Gestalt

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/gestalt-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/gestalt-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/gestalt-dark.svg">
  <img src="assets/gestalt-light.svg" width="100%" alt="Cinco principios de la Gestalt: proximidad, similitud, cierre, continuidad, y figura y fondo.">
</picture>
</p>

Los uso para agrupar información, distinguir estados, guiar los pasos y destacar la acción principal sin llenar la pantalla de líneas y cajas.

## Cómo publico

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/despliegue-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/despliegue-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/despliegue-dark.svg">
  <img src="assets/despliegue-light.svg" width="100%" alt="Push, pruebas, respaldo, despliegue y verificación.">
</picture>
</p>

Con GitHub Actions, GitLab CI y Docker, en servidores Linux y Windows Server.

## Herramientas

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/herramientas-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/herramientas-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/herramientas-dark.svg">
  <img src="assets/herramientas-light.svg" width="100%" alt="Python, Django, FastAPI, Celery, Pydantic, SQLAlchemy, Laravel, PHP, Flutter, Dart, Swift, JavaScript, Node.js, Angular, TypeScript, HTML, CSS, HTMX, Figma, Maze, axe-core, WCAG 2.2, PostgreSQL, Redis, MySQL, SQLite, pgvector, LangGraph, Claude Code, Codex, OpenCode, Gemini, Antigravity, herdr, MCP, OpenSpec, Engram, Docker, Nginx, GitHub Actions, GitLab CI, Linux, AWS, Git, pytest.">
</picture>
</p>

## Contacto

[LinkedIn](https://www.linkedin.com/in/pablo-gonz%C3%A1lez-784017175/) · [Proyectos anteriores en @Pavlitoh](https://github.com/Pavlitoh)
