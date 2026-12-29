<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/portada-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/portada-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-dark.svg">
  <img src="assets/portada-light.svg" width="100%" alt="Juan Pablo González, ingeniero de software full stack. Sistemas industriales y empresariales, agentes de IA, web y móvil, UI/UX, integraciones, servidores y robótica.">
</picture>

Convierto procesos que viven en hojas de Excel y papeles en sistemas que la gente usa todos los días. Trabajo en León, Guanajuato, y estudio la Maestría en Tecnologías Web y Móvil.

## Lo que he hecho

- **Sistemas industriales y agrícolas.** Mapeo geoespacial, visualización interactiva de terrenos y análisis de superficie, elevación y pendientes.
- **Robótica.** Configuración y puesta en marcha de robots Dobot, humanoide y hexápodo, con centros de control en Python, simulador, seguimiento de personas y recorridos con LiDAR.
- **Sistemas empresariales.** Plataforma de Capital Humano desarrollada en equipo: reclutamiento, expedientes digitales, asistencia y autorizaciones, con Django, PostgreSQL, Redis, Celery y Flutter Web.
- **Integraciones y datos.** Sincronización con relojes checadores por API REST y conciliación de archivos de Excel que detecta diferencias y deja que una persona decida.
- **Kioscos y apps multiplataforma.** Registro de información en pantallas táctiles, reportes en Excel y datos reunidos de varias sedes.
- **IA aplicada.** [Prototipo con FastAPI y Gemini](https://github.com/Pavloh-sudo/fastapi-gemini-capital-humano-demo) que interpreta solicitudes en lenguaje natural. El modelo entiende el mensaje; las reglas las decide el código.
- **Infraestructura.** CI/CD, Docker, Nginx y servidores Linux y Windows, con respaldos y verificación en cada despliegue.
- **Sitios web.** Portales empresariales y catálogos digitales, con mejoras de rendimiento, SEO y experiencia de usuario.

Ingeniero en Software y Sistemas Computacionales. AWS Certified Cloud Practitioner.

## Frontend y UI/UX

Diseño antes de programar: investigo a quién le sirve, armo el design system y el prototipo en Figma, lo pruebo con personas y corrijo. Estos son componentes reales de Falta Uno:

<picture>
  <source media="(max-width: 600px)" srcset="assets/design-system-movil.webp">
  <img src="assets/design-system.webp" width="100%" alt="Design system de Falta Uno en Figma: íconos, dorsales, botones con sus estados, colores con contraste, pizarra de posiciones y marcadores.">
</picture>

- **Design system.** Atomic Design en Figma, con 85 variables de color, espacio y tamaño, y componentes con sus variantes y estados.
- **Investigación.** Benchmarking, user personas, recorridos y prototipo navegable.
- **Usabilidad.** Leyes de Hick y Fitts: una acción principal por pantalla, pocas opciones y botones al alcance del pulgar.
- **Accesibilidad.** WCAG 2.2: contraste, teclado, foco visible, zoom al 200 %, estados que no dependen del color y revisión con axe-core.
- **Pruebas con usuarios.** Las 14 personas que probaron el prototipo en Maze completaron la tarea. La encuesta SUS, con 11 respuestas válidas, dio 81.6 de 100.
- **En código.** Componentes reutilizables en Flutter, Angular y JavaScript, temas de color, diseño responsivo, estados de carga sin brincos y tablas que solo arman lo que se ve.

### Las 10 heurísticas de Nielsen

Cada principio con un ejemplo de un proyecto donde lo apliqué:

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/nielsen-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/nielsen-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/nielsen-dark.svg">
  <img src="assets/nielsen-light.svg" width="100%" alt="1. Visibilidad del estado, Kiosco: Pregunta «¿Sigues ahí?» y muestra la cuenta regresiva antes de cerrar la sesión. 2. Relación con el mundo real, Falta Uno: Habla como en la cancha: portero, base, «Falta 1», hora límite. 3. Control y libertad, Controlate: Un aviso permite deshacer la última acción si te equivocaste. 4. Consistencia y estándares, Capital Humano: Listas, fichas y formularios usan los mismos componentes en todos los módulos. 5. Prevención de errores, Controlate: Simula una compra y ves cómo quedarías antes de hacerla. 6. Reconocer antes que recordar, Capital Humano: Los íconos llevan texto y las migas de pan dicen dónde estás. 7. Flexibilidad y eficiencia, Falta Uno: El enlace abre directo el partido y apartas sin crear una cuenta. 8. Diseño estético y minimalista, Falta Uno: Una sola acción principal por pantalla, con el precio a la vista. 9. Ayuda para corregir errores, Capital Humano: Cada campo dice qué está mal y cómo corregirlo, con ícono y texto. 10. Ayuda y documentación, Falta Uno: Una página explica pagos, devoluciones, cancelaciones y acceso a la cancha.">
</picture>

### Gestalt aplicada

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/gestalt-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/gestalt-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/gestalt-dark.svg">
  <img src="assets/gestalt-light.svg" width="100%" alt="Cinco principios de la Gestalt: proximidad, similitud, cierre, continuidad, y figura y fondo.">
</picture>

En Falta Uno, la proximidad agrupa los datos de una tarjeta, la similitud dice qué lugares están ocupados, el cierre deja ver el hueco en la alineación, la continuidad guía los pasos y el contraste entre figura y fondo destaca el botón principal.

## Cómo publico

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/despliegue-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/despliegue-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/despliegue-dark.svg">
  <img src="assets/despliegue-light.svg" width="100%" alt="Push, pruebas, respaldo, despliegue y verificación.">
</picture>

Con GitHub Actions, GitLab CI y Docker, en servidores Linux y Windows Server.

## Proyectos

### Falta Uno

Para cuando ya hay cancha y falta gente. Publicas el partido, compartes el enlace en el grupo y cada quien aparta su posición. Si a la hora límite no se llena, se devuelve todo.

<img src="assets/falta-uno.webp" width="100%" alt="Tres pantallas de Falta Uno: la portada, un partido de fútbol 7 al que le faltan 2 de 14 jugadores y la alineación con los lugares libres en la cancha.">

Aplicación web instalable con Node.js y SQLite, sin frameworks. Incluye básquet en silla de ruedas y datos de acceso de cada cancha, y está diseñada para cumplir WCAG 2.2 AA. El pago es simulado. [Ver el código](https://github.com/Pavloh-sudo/falta-uno).

### Tienda en línea con despliegue automático

Una tienda en Angular que se publica sola en un VPS con cada cambio, detrás de un firewall que bloquea inyecciones SQL y XSS.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/tienda-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/tienda-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/tienda-dark.svg">
  <img src="assets/tienda-light.svg" width="100%" alt="Un push a GitLab construye la imagen con BuildKit, la guarda en el registro y la despliega por SSH. El visitante entra por HTTPS y pasa por Nginx y ModSecurity antes de llegar a la tienda.">
</picture>

Certificados de Let's Encrypt que se renuevan solos, reglas OWASP CRS y contenedores que se pueden escalar.

### Controlate

[App de finanzas personales para iPhone](https://github.com/Pavloh-sudo/Controlate), hecha con Swift 6 y SwiftData. Te dice cuánto puedes gastar hoy, te avisa antes de cada cobro y simula una compra antes de hacerla.

### Proyectos anteriores

- **[FashionFinder](https://github.com/Pavlitoh/FashionFinder).** App en Flutter para encontrar tiendas de moda y sus sucursales en el mapa. Hecha en equipo.
- **[Registro de casos](https://github.com/Pavlitoh/App-Mono-GeoS).** API con TypeScript, Express y MongoDB que guarda casos con su ubicación y los avisa por correo.
- **[Punto de venta](https://github.com/Pavlitoh/PuntoVenta).** App de escritorio para Mac en Swift, con productos, compras, ventas y usuarios.

## Herramientas

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/herramientas-dark-movil.svg">
  <source media="(max-width: 600px)" srcset="assets/herramientas-light-movil.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/herramientas-dark.svg">
  <img src="assets/herramientas-light.svg" width="100%" alt="Python, Django, FastAPI, Celery, Laravel, PHP, Flutter, Dart, Swift, JavaScript, Node.js, Angular, TypeScript, HTML, CSS, Figma, Maze, axe-core, WCAG 2.2, PostgreSQL, Redis, MySQL, SQLite, Claude Code, Codex, OpenCode, Gemini, Antigravity, herdr, MCP, OpenSpec, Engram, Docker, Nginx, GitHub Actions, GitLab CI, Linux, AWS.">
</picture>

## Contacto

[LinkedIn](https://www.linkedin.com/in/pablo-gonz%C3%A1lez-784017175/) · [Proyectos anteriores en @Pavlitoh](https://github.com/Pavlitoh)
