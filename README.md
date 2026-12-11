# Miguel Arbeláez Vallejo

**Desarrollador Full Stack con enfoque en backend**<br>
Medellín, Colombia · Estudiante de Ingeniería de Sistemas en Fundación Universitaria CEIPA

Desarrollo aplicaciones web y APIs REST con Python, C# y Java. En mis proyectos académicos y personales trabajo con React y Angular, diseño reglas de acceso y automatizo pruebas con bases de datos reales.

En VITALSYNC reduje la mediana de arranque de la API de **5,39 s a 2,98 s** en Docker local. [Cómo lo medí en el PR #7](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/pull/7) · [Ver la demo de 72 segundos](https://miguel-arbelaez-portfolio.onrender.com/#vitalsync)

[**Descargar CV (PDF)**](https://github.com/MiguelArbelaez0/MiguelArbelaez0/raw/refs/heads/main/cv-miguel-arbelaez-vallejo.pdf) · [**Portafolio**](https://miguel-arbelaez-portfolio.onrender.com/) · [**LinkedIn**](https://www.linkedin.com/in/miguel-arbel%C3%A1ez-vallejo-57719542b/) · [**Correo**](mailto:arbelaezvallejomiguel@gmail.com) · [**GitHub**](https://github.com/MiguelArbelaez0)

## Tecnologías y prácticas de desarrollo

- **Backend:** APIs REST con Java y Spring Boot, Python con FastAPI y Flask, y C# con ASP.NET Core.
- **Frontend:** Angular, React y TypeScript.
- **Búsqueda semántica:** embeddings con Sentence Transformers y búsqueda vectorial con pgvector.
- **Datos e infraestructura:** PostgreSQL, MySQL, Supabase, Docker y persistencia relacional/documental.
- **Prácticas de desarrollo:** control de acceso, validación, pruebas automatizadas, Git y CI.

## Proyectos destacados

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

- [JAZA v1.3.0](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes/releases/tag/v1.3.0) · Proyecto personal de cotizaciones para restaurantes con Angular, Spring Boot y PostgreSQL. Registra consultas de WhatsApp y permite versionar y aceptar propuestas.

- **Python:** [Mis Proyectos Python](https://github.com/MiguelArbelaez0/MisProyectosPython) — ejercicios organizados por etapas.

### Aplicaciones móviles con Flutter y Dart

- [Libris](https://github.com/MiguelArbelaez0/FLUTTER_BOOKS_CLEAN_BLOC) — catálogo de Open Library con Cubit, `package:http` y favoritos locales. [Versión v1.0.0](https://github.com/MiguelArbelaez0/FLUTTER_BOOKS_CLEAN_BLOC/releases/tag/v1.0.0).
- [E-Commerce](https://github.com/MiguelArbelaez0/ECOMMERCE) — catálogo y carrito de demostración con persistencia local.
- [Sazón](https://github.com/MiguelArbelaez0/FLUTTER_RECIPES_CLEAN_STREAMS) — catálogo de recetas con BLoC y Streams.
- [Finance](https://github.com/MiguelArbelaez0/FLUTTER_FINANCE_CLEAN_BLOC) — finanzas personales con almacenamiento local en Hive.

## Formación

- **Ingeniería de Sistemas** — Fundación Universitaria CEIPA (en curso).
- **Misión TIC 2022** — Universidad de Caldas. Diplomado en Habilidades en Programación con énfasis en aplicaciones móviles (800 horas).
