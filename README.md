# Miguel Arbeláez Vallejo

**Desarrollador Full Stack con enfoque en backend**<br>
Medellín, Colombia · Estudiante de Ingeniería de Sistemas en Fundación Universitaria CEIPA

Desarrollo aplicaciones web y APIs REST con Python, C# y Java. En mis proyectos académicos y personales trabajo con React y Angular, diseño reglas de acceso y automatizo pruebas con bases de datos reales.

En **[JAZA v1.4.0](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes#recorrido-del-portal-en-im%C3%A1genes)** desarrollé un CRM para consultoría gastronómica con tablero Kanban, indicadores comerciales y propuestas en PDF. [Ver el código](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes)

En VITALSYNC reduje la mediana de arranque de la API de **5,39 s a 2,98 s** en Docker local. [Cómo lo medí en el PR #7](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/pull/7) · [Ver la demo de 72 segundos](https://miguel-arbelaez-portfolio.onrender.com/#vitalsync)

[**Descargar CV (PDF)**](https://github.com/MiguelArbelaez0/MiguelArbelaez0/raw/refs/heads/main/cv-miguel-arbelaez-vallejo.pdf) · [**Portafolio**](https://miguel-arbelaez-portfolio.onrender.com/) · [**LinkedIn**](https://www.linkedin.com/in/miguel-arbel%C3%A1ez-vallejo-57719542b/) · [**Correo**](mailto:arbelaezvallejomiguel@gmail.com) · [**GitHub**](https://github.com/MiguelArbelaez0)

## Tecnologías y prácticas de desarrollo

- **Backend** con Java y Spring Boot, Python con FastAPI y Flask, y C# con ASP.NET Core. Diseño y documento APIs REST con OpenAPI.
- **Frontend** con Angular, React y TypeScript.
- **Búsqueda semántica** con Sentence Transformers y pgvector.
- **Datos e infraestructura** con PostgreSQL, MySQL, Neon, Supabase, Flyway, Docker, Render y Netlify.
- **Pruebas e integración continua** con JUnit, Testcontainers, Playwright, Git y GitHub Actions.

## Proyectos destacados

### [JAZA · CRM para consultoría gastronómica](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes)

El tablero Kanban reúne las solicitudes del formulario web y las consultas de WhatsApp que registra el equipo. Desde cada tarjeta, JAZA puede revisar los datos del restaurante, guardar notas internas y preparar una propuesta.

[![Tablero Kanban de JAZA v1.4.0 con datos ficticios y las cinco etapas de una solicitud](https://raw.githubusercontent.com/MiguelArbelaez0/jaza-gestion-restaurantes/v1.4.0/.github/assets/recorrido-whatsapp-kanban.webp)](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes#recorrido-del-portal-en-im%C3%A1genes)

- Implementé el cambio de etapa por arrastre o selector y la **búsqueda de clientes** por empresa, contacto, teléfono, correo o ciudad.
- El **panel de indicadores** muestra las solicitudes de los últimos seis meses, su origen y el valor aceptado por moneda. Para calcular la conversión, cada solicitud con una propuesta compartida cuenta una sola vez.
- Con OpenPDF habilité la **descarga de propuestas por versión**. Solo el equipo puede descargar borradores. El cliente accede por enlace privado y puede aceptar la versión vigente o pedir ajustes.
- Automaticé **ocho pruebas de integración** con PostgreSQL y Testcontainers. Verifiqué que dos aceptaciones simultáneas generan una sola asesoría. Con Playwright probé el recorrido en escritorio y móvil.

Desplegué la aplicación en Render con PostgreSQL en Neon. La portada estática en Netlify permite contactar a JAZA por WhatsApp incluso cuando la aplicación está suspendida.

**Java 21 · Spring Boot · Angular · TypeScript · PostgreSQL · Flyway · Docker · GitHub Actions**

[Recorrido en imágenes](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes#recorrido-del-portal-en-im%C3%A1genes) · [PDF de ejemplo](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes/releases/download/v1.4.0/JAZA-propuesta-de-ejemplo.pdf) · [Versión v1.4.0](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes/releases/tag/v1.4.0) · [Pruebas en CI](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes/actions/runs/49073229612) · [Sitio público](https://jaza-consultoria-restaurantes.netlify.app/)

### [VITALSYNC · Plataforma web de salud](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK)
Aplicación académica Full Stack con portales para pacientes, médicos y administración, reservas, autorización por rol y videoconsultas. Incluye acceso con Google, videollamadas con LiveKit Cloud y pagos simulados.

En el [PR #3](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/pull/3) habilité el ingreso anticipado solo para el paciente titular y el médico asignado. Las citas cerradas o vencidas siguen bloqueadas. En el [PR #7](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/pull/7) unifiqué las migraciones y el inicio del servidor en un proceso. Comparé cinco arranques por versión sin incluir la reactivación del servicio gratuito de Render.

**React · TypeScript · FastAPI · PostgreSQL · Docker · LiveKit**  
[Probar la aplicación](https://vitalsync-demo.onrender.com/) · [Versión v1.2.0](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/releases/tag/v1.2.0) · [Caso de estudio](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK#caso-de-estudio-y-recorrido-de-la-demo)

### [API de verificación de correo · .NET](https://github.com/MiguelArbelaez0/MARTEN_SUPABASE)
Implementé códigos de seis dígitos con vencimiento a los diez minutos. Automaticé cinco comprobaciones con PostgreSQL, incluido el rechazo de un código correcto después de cinco intentos fallidos.

**C# · .NET 10 · ASP.NET Core · Marten · PostgreSQL · MailKit**  
[Versión v1.0.0](https://github.com/MiguelArbelaez0/MARTEN_SUPABASE/releases/tag/v1.0.0) · [Pruebas de integración con PostgreSQL](https://github.com/MiguelArbelaez0/MARTEN_SUPABASE/actions/workflows/verification.yml)

### [Quantum Core · Gestión de transacciones](https://github.com/MiguelArbelaez0/QUANTUM-CORE-FULLSTACK)
Aplicación académica para registrar créditos, débitos y transferencias y consultar el saldo en pesos colombianos. Docker Compose levanta una base MySQL vacía y aplica la migración. Una prueba en GitHub Actions crea y edita movimientos, reinicia los servicios y comprueba que los datos se conservan.

**React · Vite · Python · Flask · Prisma · MySQL · Docker**

[Versión v1.0.0](https://github.com/MiguelArbelaez0/QUANTUM-CORE-FULLSTACK/releases/tag/v1.0.0) · [Instalación desde cero](https://github.com/MiguelArbelaez0/QUANTUM-CORE-FULLSTACK#instalar-desde-cero) · [Pruebas de integración](https://github.com/MiguelArbelaez0/QUANTUM-CORE-FULLSTACK/actions/workflows/checks.yml)

### [SoundFlow AI · Búsqueda semántica de música](https://github.com/MiguelArbelaez0/SOUNDFLOW-PRO)
Implementé una búsqueda por significado con embeddings y pgvector. Cinco pruebas unitarias comprueban cómo el servicio filtra, ordena y limita los resultados.

**Python · Sentence Transformers · Streamlit · Supabase · pgvector**

[Versión v1.0.0](https://github.com/MiguelArbelaez0/SOUNDFLOW-PRO/releases/tag/v1.0.0) · [Pruebas de búsqueda](https://github.com/MiguelArbelaez0/SOUNDFLOW-PRO/blob/main/tests/test_song_service.py)

## Otros proyectos

- **SIGMA VIAL** · Proyecto universitario de gestión del tránsito en intersecciones. El proceso de patente está en curso con la universidad. El objetivo es implementar la solución a escala real.

- **Python:** [Mis Proyectos Python](https://github.com/MiguelArbelaez0/MisProyectosPython) — ejercicios organizados por etapas.

### Aplicaciones móviles con Flutter y Dart

- [Libris](https://github.com/MiguelArbelaez0/FLUTTER_BOOKS_CLEAN_BLOC) — catálogo de Open Library con Cubit, `package:http` y favoritos locales. [Versión v1.0.0](https://github.com/MiguelArbelaez0/FLUTTER_BOOKS_CLEAN_BLOC/releases/tag/v1.0.0).
- [E-Commerce](https://github.com/MiguelArbelaez0/ECOMMERCE) — catálogo y carrito de demostración con persistencia local.
- [Sazón](https://github.com/MiguelArbelaez0/FLUTTER_RECIPES_CLEAN_STREAMS) — catálogo de recetas con BLoC y Streams.
- [Finance](https://github.com/MiguelArbelaez0/FLUTTER_FINANCE_CLEAN_BLOC) — finanzas personales con almacenamiento local en Hive.

## Formación

- **Ingeniería de Sistemas** — Fundación Universitaria CEIPA (en curso).
- **Misión TIC 2022** — Universidad de Caldas. Diplomado en Habilidades en Programación con énfasis en aplicaciones móviles (800 horas).
