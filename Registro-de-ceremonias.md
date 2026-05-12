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

## Documentación actualizada

| Documento | Ubicaación |
|-----------|------------|
| Documentación del proyecto | https://github.com/devcordoba/mano-a-mano/blob/main/Documentación/Documentación del proyecto.md |
| DER y modelo relacional | [`Documentación/DER_Y_MODELO_RELACIONAL.md`](https://github.com/devcordoba/mano-a-mano/blob/main/Documentación/DER_Y_MODELO_RELACIONAL.md) |
| Esquema SQL | [`Documentación/mano-a-mano-esquemaDB.sql`](https://github.com/devcordoba/mano-a-mano/blob/main/Documentación/mano-a-mano-esquemaDB.sql) |
| Wiki | [Link](https://github.com/devcordoba/mano-a-mano/wiki) |
| Registro de ceremonias Scrum | [Link](https://github.com/devcordoba/mano-a-mano/wiki/Registro-de-ceremonias) |

---

## Enlaces del proyecto

| Recurso | URL |
|---------|-----|
| Repositorio GitHub | <https://github.com/devcordoba/mano-a-mano> |
| GitHub Projects (Kanban) | <https://github.com/orgs/devcordoba/projects/17> |
| GitHub Issues | <https://github.com/devcordoba/mano-a-mano/issues> |

---
