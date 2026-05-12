# Mano a mano

Mano a mano es una plataforma web que conecta voluntarios con organizaciones sociales o viceversa, permitiendo la publicación de oportunidades, postulación de interesados.

## Alcance del sistema
- Registro de usuarios con roles (voluntario / organización)
- Publicación, edición y administración de oportunidades de voluntariado
- Exploración de convocatorias activas con causas y disponibilidad
- Postulación a oportunidades y gestión de estados
- Mensajería entre organizaciones y voluntarios

El sistema consta de dos módulos principales:

1. **API REST – Backend Django:** Modelos, lógica de negocio, autenticación por token y endpoints CRUD
2. **SPA – Frontend Angular:** Interfaz de usuario dashboard y formularios interactivos

---

## Equipo de desarrollo

| Nombre | Rol |
|--------|-----|
| Gonzalo Quiroga | Scrum Master / Developer |
| Lanfranco Darel Caballero | Product Owner / Developer |
| Pilar Molina | Developer |
| Lucas Monzón | Developer |
| Ivo Konstantinow | Developer |

---

## Tecnologías
- **Frontend:** Angular 21, Bootstrap 5
- **Backend:** Python, Django, Django REST Framework
- **Base de datos:** MySQL
- **Control de versiones:** GitHub
- **Gestión ágil:** GitHub Issues / Projects (Kanban)
---

# Sprint 0 – Planificación

## Objetivo
Preparar la base del proyecto: definición del problema, documentación inicial, setup del repositorio, modelo de datos y organización del equipo.

---

## Product Backlog (referencia)
Las historias de usuario están definidas y cargadas como Issues en GitHub. Se organizan en los siguientes bloques:

- Sprint 0 – Planificación y setup
- Sprint 1 – Autenticación, modelos y estructura base, CRUD completo, panel integrado

---

## Sprint Backlog – Sprint 0

### 1. Definición del problema
- [x] Lluvia de ideas individuales sobre problemáticas del entorno
- [x] Agrupación por categorías y detección de patrones
- [x] Evaluación de viabilidad (impacto, validación, complejidad, valor social)
- [x] Priorización por consenso y definición del pain point

### 2. Documentación inicial
- [x] Redactar situación problemática y solución propuesta
- [x] Definir listado de requerimientos funcionales y no funcionales
- [x] Escribir `README.md` con descripción, instalación y stack
- [x] Elaborar historias de usuario iniciales (HU01–HU05)

### 3. Modelado
- [x] Diseñar **DER (Diagrama Entidad-Relación)** con Mermaid
- [x] Definir **modelo relacional** con tipos, claves y restricciones
- [x] Crear script MySQL (ej: `manoamano.sql`)

### 4. Organización del equipo
- [x] Crear repositorio GitHub y estructura de carpetas
- [x] Configurar tablero
- [x] Asignar roles iniciales del equipo
- [x] Registrar actas de reunión

---

## Entregables de las ceremonias

| Ceremonia | Entregable |
|-----------|------------|
| Sprint Planning | Sprint Backlog registrado, tareas asignadas en kanban |
| Daily Scrum | Registro breve de avances y bloqueos |
| Sprint Review | Logros documentados y demostración de artefactos |
| Sprint Retrospective | Registro de feedback y plan de mejoras |

---

## Sprint 0 – Síntesis de la reunión

**Reunión N.° 1 — Viernes 17 de marzo de 2026 — 22:00 hs — Virtual**

Participantes: Gonzalo Quiroga, Lanfranco Darel Caballero, Lucas Monzón, Pilar Molina, Ivo Konstantinow.

Se definieron los bloques de trabajo: **Definición del problema, Documentación inicial, Modelado y Organización del equipo.**

**Decisiones tomadas:**
- Definir como problema principal la dificultad para encontrar oportunidades de voluntariado
- Nombre del proyecto: **Mano a mano**
- Asignación de tareas iniciales por integrante

**Tareas asignadas:**

| Integrante | Tarea |
|-----------|-------|
| Gonzalo Quiroga | Redactar borrador de situación problemática |
| Lanfranco Darel Caballero | Consolidar pain points relevados por el equipo |
| Lucas Monzón | Crear repositorio y estructura inicial |
| Pilar Molina | Configurar tablero Kanban en GitHub Projects e invitar al equipo |
| Ivo Konstantinow | Investigar referentes y plataformas similares |

**Resultados esperados:**
- Documento de situación problemática y solución propuesta
- `README.md` inicial
- DER y modelo relacional completo
- Tablero Kanban en GitHub Projects operativo con tareas organizadas por prioridad
- Backlog inicial con historias de usuario (HU01–HU05)


## Sprint 1 – Desarrollo Inicial


**Período:** 4 de mayo al 11 de mayo de 2026

---

## Sprint Planning

**Fecha:** Martes 4 de mayo de 2026, 20:00 hs — Virtual  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### Objetivo del Sprint

Tener una aplicación full stack funcional con registro de usuarios, login con token, navegación entre vistas y documentación IEEE 830 completa, todo integrado en un repositorio con flujo Git definido.

### Distribución de responsabilidades

| Integrante | Rol en el sprint |
|------------|-----------------|
| Lucas Monzón | Backend: modelos, ViewSets, autenticación, migraciones |
| Lanfranco Darel Caballero | Frontend: layout, navbar, footer, estilos Bootstrap |
| Gonzalo Quiroga | Frontend: páginas Inicio y Login, formularios |
| Pilar Molina | Documentación: requisitos IEEE 830, HU con criterios Gherkin |
| Ivo Konstantinow | QA: validaciones funcionales, revisión de criterios de aceptación, creación de pages usuarios & admin |

### Backlog seleccionado

1. **Backend:** Modelos Django (PerfilUsuario, Organizacion, OportunidadVoluntariado, Postulacion, Mensaje), serializers, ViewSets CRUD, endpoints de autenticación (login/logout/me) con token DRF
2. **Frontend:** SPA Angular con páginas Inicio, Login, Panel y Quiénes somos; navbar responsive con estado de sesión; routing con lazy loading
3. **Base de datos:** Migración inicial, script DDL MySQL, DER documentado con Mermaid
4. **Documentación:** Especificación IEEE 830, actualización del README, DER y modelo relacional

---

## Daily Scrums

### Daily — 28/04/2026

| Integrante | ¿Qué hice? | ¿Qué haré? | ¿Tengo bloqueos? |
|------------|------------|------------|------------------|
| Lucas | Modelos Django creados, migración inicial ejecutada, ViewSets básicos | Implementar auth con token DRF | Ninguno |
| Lanfranco | Estructura Angular generada, navbar y footer con Bootstrap | Desarrollar página Login | Ninguno |
| Gonzalo | Página de inicio con hero informativo y formulario de registro | Integrar formulario con la API | Ninguno |
| Pilar | Borrador de requisitos IEEE 830 con RF01–RF05 y RNF01–RNF03 | Completar trazabilidad RF → HU | Ninguno |
| Ivo | Revisión de criterios de aceptación HU01–HU05 | Continuar con HU06–HU10 | Ninguno |

### Daily — 05/05/2026

| Integrante | ¿Qué hice? | ¿Qué haré? | ¿Tengo bloqueos? |
|------------|------------|------------|------------------|
| Lucas | Auth con token DRF funcional (login/logout/me), healthcheck, serializers completos | Revisar permisos y pruebas de endpoints | Configuración CORS inicial |
| Lanfranco | Página Login con validaciones, paleta de colores CSS custom properties | Ajustes responsive y accesibilidad | Ninguno |
| Gonzalo | Validaciones de formulario registro, integración con `POST /api/usuarios/` | Refinamiento de mensajes de error | Ninguno |
| Pilar | Trazabilidad RF → HU completada, documento IEEE con 14 RF y 6 RNF | Revisión final del documento | Ninguno |
| Ivo | Pruebas manuales de registro y login, verificación de mensajes de error | Documentar inconsistencias encontradas | Ninguno |

---

## Sprint Review

**Fecha:** 11 de mayo de 2026  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### Funcionalidades demostradas y aceptadas

- Registro de usuario funcional desde página de inicio con validaciones cliente y servidor
- Login/logout con token DRF; interceptor Angular agrega cabecera `Authorization: Token`
- Guard de ruta: usuario autenticado no puede acceder a `/login` (redirige a `/panel`)
- API REST operativa con 6 ViewSets CRUD + endpoints de autenticación + healthcheck
- Navegación SPA funcional: `/inicio`, `/login`, `/panel`, `/nosotros`
- Navbar responsive con indicación de sesión activa (nombre de usuario y botón salir)
- Modelo de datos completo migrado a MySQL (5 tablas + auth_user)
- Documentación IEEE 830 con 14 RF, 6 RNF y 14 HU con criterios Gherkin

### Observaciones

- El panel aún no diferencia vistas por rol; se traslada al Sprint 2
- La configuración CORS requirió ajustes manuales en el `.env`; se documenta en el README para evitar repetirlo

---

## Sprint Retrospective

**Fecha:** 11 de mayo de 2026  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### ¿Qué salió bien?

- La división de responsabilidades funcionó: backend y frontend avanzaron en paralelo sin bloquearse mutuamente
- El stack elegido (Angular + Django + MySQL) resultó adecuado para el alcance del proyecto
- La documentación IEEE 830 quedó completa

### ¿Qué mejorar?

- La configuración del entorno (CORS, variables de entorno) consumió tiempo no planificado
- Los mensajes de error del backend no eran consistentes, lo que dificultó las pruebas manuales
- Faltó un checklist de criterios de aceptación por historia antes de dar una tarea por terminada

### Acciones para el Sprint 2

| Responsable | Acción |
|-------------|--------|
| Lucas | Agregar permisos granulares por rol en los ViewSets |
| Lanfranco | Mejorar accesibilidad y contraste en componentes Bootstrap |
| Gonzalo | Unificar manejo de errores de API en un servicio centralizado |
| Pilar | Incorporar criterios de aceptación más específicos para la funcionalidad de mensajería |
| Ivo | Crear checklist de validación por historia de usuario para el próximo sprint |


# Sprint 2 – Construcción del Panel Integrado

**Período:** Mayo 2026

## Objetivo
Consolidar el desarrollo **full stack**, completando el panel integrado con CRUD de organizaciones, oportunidades, postulaciones y mensajería; dockerización del proyecto y documentación final.

---

## Sprint Planning — 10/05/2026

- Panel integrado con 7 pestañas como objetivo central del sprint
- Lucas Monzón: backend (bandeja de mensajes, filtros en ViewSets, Docker Compose)
- Lanfranco Darel Caballero: frontend (componentes del panel: organizaciones, publicar oferta, postulantes)
- Gonzalo Quiroga: frontend (feed de oportunidades, postulaciones, mensajería con chat burbujas)
- Pilar Molina: documentación Actividad 3, actualización de requisitos y backlog
- Ivo Konstantinow: pruebas funcionales end-to-end del panel, coherencia documental
- Issues y tareas vinculadas al Sprint 2
- Fechas de revisión y checklist de entregables establecidos

---

## Dailys

### 12/05/2026
| Integrante | Avance | Bloqueos |
|------------|--------|----------|
| Lucas | Docker Compose con 3 servicios (db, backend, frontend), scripts setup Linux/Windows | Ninguno |
| Lanfranco | Componente de organizaciones con formulario alta/edición, validación de URL sitio web | Ninguno |
| Gonzalo | Feed de oportunidades activas con tarjetas Bootstrap, botón Postularme | Ninguno |
| Pilar | Documento Actividad 3 — secciones 1 a 4 (contexto, viabilidad, alcance, SMART) | Ninguno |
| Ivo | Verificación de flujo registro → login → panel sin errores | Ninguno |

### 19/05/2026
| Integrante | Avance | Bloqueos |
|------------|--------|----------|
| Lucas | Endpoint bandeja mensajes, filtros query params en oportunidades y postulaciones | Ninguno |
| Lanfranco | Formulario publicar oferta con 27 categorías de tipo actividad, selector de organización | Ninguno |
| Gonzalo | Sistema de mensajería con hilos contextuales y chat burbujas, sección postulantes | Ninguno |
| Pilar | Documento Actividad 3 completo — secciones 5 a 9 (requisitos, stakeholders, HU, bibliografía) | Ninguno |
| Ivo | Pruebas de CRUD organizaciones y oportunidades, verificación de constraint duplicados en postulaciones | Ninguno |

---

## Sprint Review — 23/05/2026

**Resultados demostrados:**
- Panel integrado funcional con 7 pestañas: Oportunidades, Mis postulaciones, Mis publicaciones, Postulantes, Mensajes, Mis organizaciones, Publicar oferta
- CRUD completo de organizaciones vinculadas al usuario propietario
- CRUD de oportunidades con campos completos (título, descripción, ubicación, causa, tipo actividad, disponibilidad, requisitos, cupos, fecha, activa)
- Postulación con validación de duplicados (constraint unique voluntario+oportunidad)
- Gestión de estados de postulación (PEN/ACE/REC) desde vista de postulantes
- Mensajería contextual con bandeja de recibidos/enviados por usuario
- Selector staff para inspección de datos en modo demo
- Dockerización completa: `docker-compose.yml` con MySQL 8 + Django + Angular
- Documentación actualizada: Actividad 3, requisitos IEEE 830, DER, esquema SQL

---

## Sprint Retrospective

| Integrante | Evaluación / Aprendizaje | Mejora propuesta |
|------------|--------------------------|------------------|
| Lucas | Dockerización del proyecto y API completa con bandeja de mensajes | Implementar filtros avanzados (ubicación, causa) como query params GET |
| Lanfranco | Componentes Angular standalone con signals para estado reactivo | Mejorar UX en formularios largos (publicar oferta) con pasos o acordeón |
| Gonzalo | Chat con hilos contextuales y gestión de pestañas dinámicas | Agregar notificaciones visuales de mensajes nuevos |
| Pilar | Documentación completa alineada a consigna con trazabilidad RF → HU → CA | Vincular Issues de GitHub con milestones por sprint |
| Ivo | Cobertura manual de flujos principales sin errores bloqueantes | Incorporar tests unitarios en backend (al menos modelos y serializers) |

---

## Novedades del equipo
- Paleta de colores personalizada via CSS custom properties (magenta, orange, blue, green, lavender)
- Selector de usuario staff para modo demo/inspección
- Interceptor HTTP funcional con exclusión de ruta de login
- Guard de ruta `guestGuard` para evitar acceso a login con sesión activa
- Constraint de base de datos para postulaciones únicas (voluntario + oportunidad)
- Endpoint custom `bandeja` para mensajería (recibidos + enviados en una sola consulta)
- Scripts de setup interactivos para Docker en Linux (`setup.linux.sh`) y Windows (`setup.windows.bat`)

---

## Historias de Usuario – Referencia por Sprint

| Sprint | Historias incluidas |
|--------|-------------------|
| Sprint 0 | Definición del problema, pain points, backlog inicial (HU01–HU05 EV1) |
| Sprint 1 | US-01 Registro, US-02 Login/Logout, US-04 Feed oportunidades, HU-10 Navegación, HU-12 Interceptor token |
| Sprint 2 | US-03 Gestión organización, US-05 Publicar oportunidades, US-06 Postulaciones, US-07 Mensajería, HU-13 Panel integrado |

---

## Documentación actualizada

| Documento | Ubicación |
|-----------|-----------|
| Actividad 3 — Documentación inicial de proyecto | [`docs/actividad-3-documentacion-inicial-proyecto.md`](./actividad-3-documentacion-inicial-proyecto.md) |
| Especificación IEEE 830 — Requisitos | [`docs/requisitos.md`](./requisitos.md) |
| DER y Modelo Relacional | [`docs/DER_Y_MODELO_RELACIONAL.md`](./DER_Y_MODELO_RELACIONAL.md) |
| Esquema SQL MySQL | [`docs/mysql_schema_manoamano.sql`](./mysql_schema_manoamano.sql) |
| README — Instalación y endpoints | [`README.md`](../README.md) |

---

## Entregables del Sprint 2
- API REST funcional con 6 ViewSets CRUD + auth + healthcheck + bandeja
- SPA Angular con 4 páginas y panel integrado de 7 pestañas
- Base de datos MySQL normalizada con 5 tablas de dominio + auth_user
- Dockerización completa (3 servicios)
- Documentación Actividad 3 (viabilidad, alcance, SMART, RF/RNF, stakeholders, HU)
- Especificación IEEE 830 con 14 RF, 6 RNF y 14 HU
- DER, modelo relacional y script DDL actualizados
- Backlog con Issues en GitHub

**Sprint cerrado:** 23/05/2026

---

## Enlaces del proyecto

| Recurso | URL |
|---------|-----|
| Repositorio GitHub | <https://github.com/devcordoba/mano-a-mano> |
| GitHub Projects (Kanban) |  |
| GitHub Issues |  |

---
