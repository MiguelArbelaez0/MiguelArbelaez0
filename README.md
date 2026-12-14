# Miguel Arbeláez Vallejo

**Desarrollador Full Stack y móvil** · Medellín, Colombia

Desarrollo aplicaciones web, APIs REST y aplicaciones móviles con Flutter. Estudio Ingeniería de Sistemas en la Fundación Universitaria CEIPA. Aquí comparto el código, las pruebas y las decisiones técnicas de mis proyectos académicos y personales.

| Área | Hoja de vida | Proyectos |
| --- | --- | --- |
| Full Stack y Backend | [Descargar CV Full Stack (PDF)](https://github.com/MiguelArbelaez0/MiguelArbelaez0/raw/refs/heads/main/cv-miguel-arbelaez-vallejo.pdf) | [Ver aplicaciones web y APIs](https://miguel-arbelaez-portfolio.onrender.com/#web) |
| Desarrollo móvil | [Descargar CV Flutter (PDF)](https://github.com/MiguelArbelaez0/MiguelArbelaez0/raw/refs/heads/main/cv-miguel-arbelaez-vallejo-flutter.pdf) | [Ver las cuatro aplicaciones móviles](https://miguel-arbelaez-portfolio.onrender.com/#movil) |

[Portafolio](https://miguel-arbelaez-portfolio.onrender.com/) · [LinkedIn](https://www.linkedin.com/in/miguel-arbel%C3%A1ez-vallejo-57719542b/) · [Correo](mailto:arbelaezvallejomiguel@gmail.com)

## Full Stack y Backend

### [VITALSYNC](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK) · Citas y videoconsultas

En esta plataforma académica con React, TypeScript, FastAPI y PostgreSQL ajusté el ingreso anticipado a la videoconsulta. Solo el paciente titular y el médico asignado pueden entrar. Las citas cerradas o vencidas siguen bloqueadas.

Unifiqué las migraciones y el inicio del servidor. La mediana de arranque de la API en Docker local bajó **de 5,39 a 2,98 segundos** en cinco mediciones por versión. La prueba excluye el tiempo de reactivación de Render.

[Demo de 72 segundos](https://miguel-arbelaez-portfolio.onrender.com/#vitalsync) · [Probar la aplicación](https://vitalsync-demo.onrender.com/) · [Permisos en el PR #3](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/pull/3) · [Medición en el PR #7](https://github.com/MiguelArbelaez0/VITALSYNC-FULLSTACK/pull/7)

| Proyecto | Qué implementé y cómo lo probé |
| --- | --- |
| [API de verificación de correo](https://github.com/MiguelArbelaez0/MARTEN_SUPABASE) | Códigos de un solo uso con C#, ASP.NET Core, Marten y PostgreSQL. [Cinco comprobaciones](https://github.com/MiguelArbelaez0/MARTEN_SUPABASE/blob/main/tests/VerificationFlow/Program.cs) cubren el hash, la caducidad y el límite de intentos. |
| [Quantum Core](https://github.com/MiguelArbelaez0/QUANTUM-CORE-FULLSTACK) | Registro de movimientos y saldos en pesos colombianos con React, Flask y MySQL. [Automaticé la instalación y las pruebas de persistencia](https://github.com/MiguelArbelaez0/QUANTUM-CORE-FULLSTACK/pull/2) con Docker Compose y GitHub Actions. |
| [SoundFlow AI](https://github.com/MiguelArbelaez0/SOUNDFLOW-PRO) | Búsqueda de canciones por significado con Python, Sentence Transformers y pgvector. [Cinco pruebas](https://github.com/MiguelArbelaez0/SOUNDFLOW-PRO/blob/main/tests/test_song_service.py) verifican el filtro, el orden y el límite de los resultados. |
| [JAZA v1.4.0](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes) | CRM para consultoría gastronómica con Spring Boot, Angular y PostgreSQL. Implementé propuestas en PDF y verifiqué que dos aceptaciones simultáneas creen una sola asesoría. [Recorrido del CRM](https://miguel-arbelaez-portfolio.onrender.com/#jaza) · [Versión](https://github.com/MiguelArbelaez0/jaza-gestion-restaurantes/releases/tag/v1.4.0) |

## Aplicaciones móviles con Flutter y Dart

Construí cuatro aplicaciones con gestión de estado, integración de APIs y almacenamiento local. Al ejecutar `flutter test` en los cuatro proyectos pasaron **102 pruebas**.

| Aplicación | Decisión técnica | Pruebas |
| --- | --- | --- |
| [Libris](https://github.com/MiguelArbelaez0/FLUTTER_BOOKS_CLEAN_BLOC) | Con Cubit mantengo los resultados si falla la paginación de Open Library. Guardo favoritos con SharedPreferences para consultarlos sin conexión. | [23 pruebas](https://github.com/MiguelArbelaez0/FLUTTER_BOOKS_CLEAN_BLOC/tree/main/test) |
| [E-Commerce](https://github.com/MiguelArbelaez0/ECOMMERCE) | Integré Fake Store API con Dio, guardé el carrito en Hive y calculé los totales en centavos. El proceso de compra es una demostración. | [38 pruebas](https://github.com/MiguelArbelaez0/ECOMMERCE/tree/main/test) |
| [Sazón](https://github.com/MiguelArbelaez0/FLUTTER_RECIPES_CLEAN_STREAMS) | Con BLoC, Streams y Dio cancelé las consultas de recetas anteriores para evitar que una respuesta tardía reemplace la búsqueda actual. | [31 pruebas](https://github.com/MiguelArbelaez0/FLUTTER_RECIPES_CLEAN_STREAMS/tree/main/flutter_recipes_clean_streams/test) |
| [Finance](https://github.com/MiguelArbelaez0/FLUTTER_FINANCE_CLEAN_BLOC) | Separé el cálculo del saldo mensual de la interfaz y comprobé que los movimientos se conserven al reabrir Hive. | [10 pruebas](https://github.com/MiguelArbelaez0/FLUTTER_FINANCE_CLEAN_BLOC/blob/main/test/finance_balance_test.dart) |

## Formación y otros proyectos

- **Ingeniería de Sistemas** · Fundación Universitaria CEIPA, en curso desde enero de 2025.
- **Misión TIC 2022** · Diplomado en Habilidades en Programación con énfasis en aplicaciones móviles, Universidad de Caldas, 800 horas.
- **SIGMA VIAL** · Proyecto universitario de gestión del tránsito en intersecciones. El proceso de patente está en curso con la universidad.
- [Mis proyectos de Python](https://github.com/MiguelArbelaez0/MisProyectosPython) · Ejercicios de programación organizados por etapas.
