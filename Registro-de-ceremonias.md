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

Tener una aplicación full stack funcional con registro de usuarios, login con token, navegación entre vistas y documentación completa, todo integrado en un repositorio con flujo Git definido.

### Distribución de responsabilidades

| Integrante | Rol en el sprint |
|------------|-----------------|
| Lucas Monzón | Backend: Models, serializers.py |
| Lanfranco Darel Caballero | Frontend: Dashboard, migraciones, documentación |
| Gonzalo Quiroga | Frontend: páginas Inicio, quienes somos, core, services |
| Pilar Molina | Frontend paleta de colores, actualizacion de requeriments.txt, configuración python, componentes compartidos,  |
| Ivo Konstantinow | Rutas backend, ViewSets

### Backlog seleccionado

1. **Backend:** Modelos Django (PerfilUsuario, Organizacion, OportunidadVoluntariado, Postulacion, Mensaje), serializers, CRUD, endpoints de autenticación con token
2. **Frontend:** SPA Angular con páginas Inicio, Login, Dashboard y Quiénes somos; navbar
3. **Base de datos:** Migración inicial, script MySQL, DER y modelo relacional documentado
4. **Documentación:** Documentación del proyecto, actualización del README, DER y modelo relacional

---

## Daily Scrums

### Daily — 28/04/2026

| Integrante | ¿Qué hice? | ¿Qué haré? | ¿Tengo bloqueos? |
|------------|------------|------------|------------------|
| Lucas Monzón | Modelos Django creados, serializers y ViewSets básicos | Prueba autenticación con token | Ninguno |
| Lanfranco Darel Caballero | Dashboard inicial, migración aplicada, documentación base del proyecto | Desarrollar mejoras en documentación y estructura del dashboard | Ninguno |
| Gonzalo Quiroga | Página de inicio (Home), sección "Quiénes somos", estructura de core y services frontend | Integrar formularios con la API backend | Ninguno |
| Pilar Molina | Configuración de entorno Python, actualización de `requirements.txt`, definición de paleta de colores, componentes compartidos base | Continuar configuración de UI y reutilización de componentes | Ninguno |
| Ivo Konstantinow | Definición y mantenimiento de rutas backend, implementación de ViewSets | Continuar expansión de endpoints y pruebas de API | Ninguno |

### Daily — 05/05/2026

| Integrante | ¿Qué hice? | ¿Qué haré? | ¿Tengo bloqueos? |
|------------|------------|------------|------------------|
| Lucas Monzón | Auth con token, serializers completos y healthcheck | Revisar permisos y tests de endpoints | Ninguno |
| Lanfranco Darel Caballero | Dashboard actualizado y documentación del proyecto mejorada | Ajustes de UI y mejoras de estructura frontend | Ninguno |
| Gonzalo Quiroga | Validaciones del formulario de registro | Mejorar manejo de errores en frontend | Ninguno |
| Pilar Molina | Estandarización de paleta de colores, actualización de `requirements.txt`, ajustes de configuración Python | Revisión de consistencia visual y componentes compartidos | Ninguno |
| Ivo Konstantinow | Pruebas manuales de registro y login, verificación de endpoints backend | Documentar inconsistencias y mejoras en API | Ninguno |
---

## Sprint Review

**Fecha:** 11 de mayo de 2026  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### Funcionalidades demostradas y aceptadas

- Registro de usuario funcional desde página de inicio con validaciones
- Login/logout con token y interceptor Angular agrega cabecera `Authorization`
- API REST
- Navegación SPA funcional: `/inicio`, `/login`, `/dashboard`, `/nosotros`
- Navbar
- Modelo de datos completo 
- Documentación del proyecto

### Observaciones

- La configuración CORS requirió ajustes manuales en el `.env`; se documenta en el README para evitar repetirlo

---

## Sprint Retrospective

**Fecha:** 11 de mayo de 2026  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### ¿Qué salió bien?

- La división de responsabilidades funcionó: backend y frontend avanzaron en paralelo sin bloquearse mutuamente
- La documentación uedó completa

### ¿Qué mejorar?
- Faltó un checklist de criterios de aceptación por historia antes de dar una tarea por terminada

### Acciones para el Sprint 2

Mejor seguridad, implementar sisterma de valoración, soporte de imágenes, mejorar en el aspecto UX/UI.

# Sprint 2 — MVP (EV3)

## Objetivo del sprint

Consolidar la plataforma **Mano a Mano** como producto mínimo viable (MVP) end-to-end: dominio completo en la API REST (Django + MySQL), panel operativo en Angular 21, autenticación JWT, permisos DRF, despliegue reproducible con Docker Compose y documentación de entrega (DER, modelo relacional, diagrama de clases, capturas y evidencia de prueba funcional).

**Objetivo medible:** un visitante puede registrarse; un voluntario puede postularse a convocatorias activas; una organización puede publicar oportunidades, gestionar postulantes y coordinar por mensajería contextual.

**Acciones heredadas de la retrospectiva del Sprint 1:** reforzar seguridad (JWT), mejorar UX/UI responsive, completar flujos del panel y cerrar documentación de entrega.

---

## Sprint Planning

**Fecha:** Lunes 12 de mayo de 2026, 20:00 hs — Virtual  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### Backlog seleccionado (Sprint Backlog)

| Prioridad | Ítem | Issue / referencia | Responsable principal |
| --- | --- | --- | --- |
| Must | Completar panel integrado (feed, publicar, postulaciones, mensajes) | [#21](https://github.com/devcordoba/mano-a-mano/issues/21) US-08 | Lucas Monzón / Lanfranco Darel Caballero |
| Must | Gestión de organizaciones | [#15](https://github.com/devcordoba/mano-a-mano/issues/15) US-03 | Gonzalo Quiroga |
| Must | Publicación y administración de convocatorias | [#17](https://github.com/devcordoba/mano-a-mano/issues/17) US-05 | Ivo Konstantinow |
| Must | Postulación y estados de postulantes | [#18](https://github.com/devcordoba/mano-a-mano/issues/18) US-06 | Ivo Konstantinow |
| Must | Mensajería con bandeja | [#19](https://github.com/devcordoba/mano-a-mano/issues/19) US-07 | Gonzalo Quiroga |
| Must | Feed / listado de oportunidades | [#14](https://github.com/devcordoba/mano-a-mano/issues/14) US-04 | Ivo Konstantinow |
| Should | Filtrado de oportunidades en el listado | [#16](https://github.com/devcordoba/mano-a-mano/issues/16) | Ivo Konstantinow |
| Must | Seguridad: JWT, guards, interceptores, permisos API | [#22](https://github.com/devcordoba/mano-a-mano/issues/22) US-11 | Lanfranco Darel Caballero |
| Should | Interfaz adaptativa y UX | [#23](https://github.com/devcordoba/mano-a-mano/issues/23) US-12 | Gonzalo Quiroga / Pilar Molina |
| — | Documentación EV3 (DER, SQL, capturas, video, doc. técnica) | — | Lanfranco Darel Caballero |

### Distribución de responsabilidades por módulo

| Integrante | Rol en el sprint |
| --- | --- |
| Lucas Monzón | Backend: modelos y serializers base; frontend: layout del panel, menú de pestañas, listas de publicaciones y postulantes recibidos; facade del dashboard |
| Lanfranco Darel Caballero | JWT, seed de datos, guards e interceptores Angular, permisos DRF personalizados, Docker Compose, documentación de entrega y merges EV3 |
| Gonzalo Quiroga | Serializers y estilos; componentes de organizaciones y mensajes; página 404; rutas de navegación; refactor SQL |
| Pilar Molina | Apoyo en UI, paleta, componentes compartidos y consistencia visual en panel |
| Ivo Konstantinow | ViewSets y URLs API; componentes listar oportunidades, publicar y postulaciones; facade y servicios de consumo HTTP; validación de token en backend |

### Criterio de terminado acordado

- Historia cerrada en GitHub Issues con PR mergeado a `develop`.
- Flujo verificable en panel o páginas públicas según criterios de aceptación de cada US.
- Sin regresión en registro/login (US-01, US-02).
- Documentación EV3 actualizada en rama de release antes de merge a `main`.

---

## Daily Scrums

### Daily — 01/06/2026

| Integrante | ¿Qué hice? | ¿Qué haré? | ¿Tengo bloqueos? |
| --- | --- | --- | --- |
| Lucas Monzón | Layout del dashboard, menú de pestañas, listas de publicaciones y postulantes; modelos backend; facade del panel | Integrar con releases EV3 y revisar listados en panel | Ninguno |
| Lanfranco Darel Caballero | Implementación JWT, seed, `environment`, guards, interceptor Bearer, refactor UI responsive, utilidades compartidas | Permisos DRF personalizados y merge de ramas `feature/lcaballero-EV3` | Ninguno |
| Gonzalo Quiroga | Serializers, componentes de organizaciones y mensajes, estilos, página no encontrada, URLs API en frontend | Merge `release/quiroga-EV3-dev` (#40) | Ninguno |
| Pilar Molina | Revisión de consistencia visual y componentes compartidos en panel | Apoyo en pruebas manuales de UI responsive | Ninguno |
| Ivo Konstantinow | Views backend, listado/publicar oportunidades, postulaciones, facade de servicios, validación de token | Merge `release/konstantinow-EV3-dev` (#38–#39) | Ninguno |

### Daily — 02/06/2026

| Integrante | ¿Qué hice? | ¿Qué haré? | ¿Tengo bloqueos? |
| --- | --- | --- | --- |
| Lucas Monzón | Cierre de `release/monzon-EV3-dev` (#37) | Apoyo en revisión final y demo | Ninguno |
| Lanfranco Darel Caballero | DER y modelo relacional corregidos, diagrama de clases, SQL refactorizado, capturas, video de prueba funcional, documentación principal | Hotfix de enlaces README y merge a `main` (#45–#47) | Ninguno |
| Gonzalo Quiroga | Integración de filtrado y mensajes en panel tras merges EV3 | Verificación de criterios US-04 / US-07 | Ninguno |
| Pilar Molina | Validación visual de capturas para documentación | — | Ninguno |
| Ivo Konstantinow | Cierre filtrado (#16) y pruebas de flujo postulación | Demo en Sprint Review | Ninguno |

---

## Sprint Review

**Fecha:** Lunes 2 de junio de 2026  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### Funcionalidades demostradas y aceptadas

- **Autenticación JWT:** login con token en `localStorage`, interceptor `Authorization: Bearer`, logout que limpia sesión, guards en rutas del panel ([#22](https://github.com/devcordoba/mano-a-mano/issues/22)).
- **Panel único (`/panel`):** navegación por pestañas — feed de oportunidades, mis organizaciones, mis publicaciones, postulaciones, mensajes ([#21](https://github.com/devcordoba/mano-a-mano/issues/21)).
- **US-03:** CRUD de organizaciones propias ([#15](https://github.com/devcordoba/mano-a-mano/issues/15)).
- **US-04 / US-05:** listado de convocatorias activas, publicación, edición, pausa y eliminación ([#14](https://github.com/devcordoba/mano-a-mano/issues/14), [#17](https://github.com/devcordoba/mano-a-mano/issues/17)); filtrado en listado ([#16](https://github.com/devcordoba/mano-a-mano/issues/16), cerrado 02/06).
- **US-06:** postulación sin duplicados y gestión de estados por la organización ([#18](https://github.com/devcordoba/mano-a-mano/issues/18)).
- **US-07:** envío y bandeja de mensajes en contexto de oportunidad/postulación ([#19](https://github.com/devcordoba/mano-a-mano/issues/19)).
- **UX responsive** y página 404 ([#23](https://github.com/devcordoba/mano-a-mano/issues/23)).
- **Despliegue:** Docker Compose con MySQL, backend y frontend alineados al `.env` de prueba.
- **Documentación EV3:** DER, modelo relacional, diagrama de clases, esquema SQL, capturas en `Documentación/Capturas del sistema/`, video en `Documentación/Evidencias de pruebas funcionales/`, [Documento Técnico Sprint 2.docx](Documento%20Técnico%20Sprint%202.docx).

### Observaciones del Product Owner

- El MVP cumple el recorrido visitante → registro → login → panel → postular / publicar → mensajería.
- Pendiente para sprints futuros: 

1. Recuperación de contraseña: Flujo "Olvidé mi contraseña": solicitud por email/usuario, enlace o código temporal y restablecimiento.
2. Página de detalle para oportunidad:  Vista dedicada (/oportunidades/:id) con toda la información o detalles, organización convocante, redes, WhatsApp, instituciones).
3. Mapa o filtro por barrio/zona.
4. Sistema de insignias (badges): "Primer voluntariado", "5 actividades completadas".
5. Sistema de tags – Para buscar/filtrar o localizar categorías.
6. Multi-idioma (ES/EN)

---

## Sprint Retrospective

**Fecha:** Lunes 2 de junio de 2026  
**Participantes:** Lucas Monzón, Gonzalo Quiroga, Pilar Molina, Lanfranco Darel Caballero, Ivo Konstantinow

### ¿Qué salió bien?

- Trabajo en **ramas por integrante** (`feature/*-EV3`) con merges ordenados redujo conflictos graves.
- La división backend (Monzón / Konstantinow) vs frontend integración (Quiroga / Caballero) permitió cerrar el sprint en dos días de integración intensiva.
- La documentación de entrega quedó alineada al código desplegado (DER, SQL, capturas y video).

### ¿Qué mejorar?

- El sprint concentró mucho desarrollo en **01–02/06**; conviene repartir integración y pruebas durante la ventana completa (12/05–02/06).
- Faltó checklist explícito de criterios de aceptación por US antes de cerrar cada Issue (acción ya identificada en Sprint 1).
- Mensajes de error del servidor en registro (usuario duplicado) aún no son tan claros como en postulaciones.

### Acciones para el sprint siguiente

| Acción | Responsable | Fecha objetivo |
| --- | --- | --- |
| Definir backlog del próximo sprint (features nuevas, no repetir MVP) | Lanfranco Darel Caballero (PO) | Primera semana post-EV3 |
| Normalizar respuestas 400 en `UserCreateSerializer` (username/email duplicado) | Lucas Monzón | Sprint 3 |
| Mantener dailies async con enlace a Issue/PR del día | Gonzalo Quiroga (SM) | Continuo |

---

## Actas de reunión

### Acta N.° 2 — Sprint Planning (Sprint 2)

**Reunión:** Lunes 12 de mayo de 2026 — 20:00 hs — Virtual  
**Tipo:** Sprint Planning  
**Participantes:** Gonzalo Quiroga, Lanfranco Darel Caballero, Lucas Monzón, Pilar Molina, Ivo Konstantinow.

**Orden del día:**

1. Revisión del incremento del Sprint 1 (auth, modelos, panel básico).
2. Lectura del objetivo EV3 y priorización MoSCoW (US-01 a US-07).
3. Selección del Sprint Backlog y asignación por módulo.
4. Acuerdo de ramas `feature/<apellido>-EV3` y flujo de PR hacia `develop`.

**Decisiones tomadas:**

- El sprint se denomina **Sprint 2 — MVP integrado (EV3)**.
- Se priorizan US-03 a US-07 y seguridad JWT (US-11) sobre features “Could” (valoración, imágenes avanzadas).
- La documentación de entrega (DER, capturas, video) es responsabilidad del PO con apoyo del equipo en capturas.
- Las ceremonias diarias serán **async** publicadas en el canal del equipo y reflejadas en GitHub Projects.

**Tareas asignadas (resumen):**

| Integrante | Tarea |
| --- | --- |
| Gonzalo Quiroga | Organizaciones, mensajes, estilos globales del panel, serializers |
| Lanfranco Darel Caballero | JWT, guards, interceptores, Docker, permisos DRF, documentación EV3 |
| Lucas Monzón | Modelos, layout dashboard, listas publicaciones/postulantes, facade |
| Pilar Molina | UI compartida, paleta y revisión responsive |
| Ivo Konstantinow | Endpoints REST, componentes oportunidades/postulaciones, facade HTTP |

**Resultados esperados:**

- Issues US-03 a US-07 y US-11 cerradas en GitHub.
- PRs EV3 mergeados en `develop` y release documentada en `main`.
- Carpeta `Documentación/` con DER, modelo relacional, capturas y evidencia de prueba funcional.

---

### Acta N.° 3 — Sprint Review y Retrospective (cierre Sprint 2)

**Reunión:** Lunes 2 de junio de 2026 — 21:00 hs — Virtual  
**Tipo:** Sprint Review + Sprint Retrospective  
**Participantes:** Gonzalo Quiroga, Lanfranco Darel Caballero, Lucas Monzón, Pilar Molina, Ivo Konstantinow.

**Orden del día:**

1. MVP (registro, login, panel, postulación, mensajes, Docker).
2. Revisión de Issues cerradas y PR #37–#47.
3. Retrospectiva: qué salió bien, qué mejorar, acciones Sprint 3.

**Decisiones tomadas:**

- Se **acepta** el incremento del Sprint 2 como entregable EV3.
- Se archiva el video de prueba funcional en `Documentación/Evidencias de pruebas funcionales/`.
- El backlog del Sprint 3 se planificará con **nuevas capacidades** (no re-trabajo del MVP).

**Acuerdos de seguimiento:**

| Tema | Acuerdo |
| --- | --- |
| Wiki | Incorporar esta sección al [Registro de ceremonias](https://github.com/devcordoba/mano-a-mano/wiki/Registro-de-ceremonias) |
| Tablero | Mover tarjetas Done y preparar columnas para Sprint 3 |
| Calidad | Checklist de criterios de aceptación obligatorio antes de cerrar Issue |

---

## Entregables de las ceremonias (Sprint 2)

| Ceremonia | Entregable |
| --- | --- |
| Sprint Planning | Sprint Backlog en GitHub Projects; Issues asignadas; acta N.° 2 |
| Daily Scrum | Registros 01/06 y 02/06 (tabla de avances) |
| Sprint Review | MVP + documentación EV3; acta N.° 3 |
| Sprint Retrospective | Acciones Sprint 3 documentadas arriba |

---

## Enlaces del proyecto

| Recurso | URL |
|---------|-----|
| Repositorio GitHub | <https://github.com/devcordoba/mano-a-mano> |
| GitHub Projects (Kanban) | <https://github.com/orgs/devcordoba/projects/17> |
| GitHub Issues | <https://github.com/devcordoba/mano-a-mano/issues> |

## Documentación del proyecto

| Recurso | Enlace |
|--------|--------|
| Documentación del proyecto | https://github.com/devcordoba/mano-a-mano/blob/main/Documentaci%C3%B3n/Documentaci%C3%B3n%20del%20proyecto.docx |
| Esquema SQL (MySQL) | https://github.com/devcordoba/mano-a-mano/blob/main/Documentaci%C3%B3n/mano-a-mano-esquemaDB.sql |
| Diagrama DER | https://github.com/devcordoba/mano-a-mano/blob/main/Documentaci%C3%B3n/Diagrama%20entidad-relaci%C3%B3n%20(DER).png |
| Modelo relacional | https://github.com/devcordoba/mano-a-mano/blob/main/Documentaci%C3%B3n/Modelo%20relacional.png |
| Diagrama de clases | https://github.com/devcordoba/mano-a-mano/blob/main/Documentaci%C3%B3n/Diagrama%20de%20clases.png |
| Documento técnico Sprint 2 | https://github.com/devcordoba/mano-a-mano/blob/main/Documentaci%C3%B3n/Documento%20T%C3%A9cnico%20Sprint%202.docx |
| Capturas del sistema | https://github.com/devcordoba/mano-a-mano/tree/main/Documentaci%C3%B3n/Capturas%20del%20sistema/ |
| Evidencias de pruebas funcionales | https://github.com/devcordoba/mano-a-mano/tree/main/Documentaci%C3%B3n/Evidencias%20de%20pruebas%20funcionales/ |


---
