# Historias de usuario — Mano a Mano

Leyenda **MoSCoW:** M = Must, S = Should, C = Could, W = Won't.

---

## Resumen

| ID | Título | RF | MoSCoW | SP |
|----|--------|-----|--------|-----|
| US-01 | Registro de usuario | RF01 | Must | 5 |
| US-02 | Inicio y cierre de sesión | RF02 | Must | 5 |
| US-03 | Gestión de mi organización | RF04 | Must | 8 |
| US-04 | Exploración de convocatorias (feed) | RF03 | Must | 5 |
| US-05 | Publicar y administrar convocatorias | RF05 | Must | 8 |
| US-06 | Postularme y gestionar postulaciones | RF06 | Must | 8 |
| US-07 | Mensajería entre organización y voluntario | RF07 | Should | 8 |

**Total:** 6 Must + 1 Should = **47 SP**

---

## US-01 — Registro de usuario

| Campo | Valor |
|-------|--------|
| **ID** | US-01 |
| **Título** | Registro de usuario público |
| **Prioridad** | Must (M) |
| **Estimación** | 5 SP |
| **RF alineado** | RF01 |
| **Actor** | Visitante |

**Historia:** Como visitante sin cuenta, quiero registrarme con usuario, correo electrónico y contraseña válidos desde la página de inicio, para poder después iniciar sesión y acceder a las funcionalidades de la plataforma.

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | Ingreso desde la página de inicio sin sesión iniciada | Completo el formulario de registro con datos válidos y envío | El sistema confirma el alta exitosa con un mensaje visible; el usuario queda creado en la base de datos sin crear sesión automática. |
| 2 | El servidor rechaza el alta (username duplicado, email inválido, contraseña débil) | Envío el formulario | Veo un mensaje describiendo el error del servidor sin inconsistencia en la interfaz. |
| 3 | Dejo campos obligatorios vacíos o con formato incorrecto | Intento enviar | El formulario muestra validaciones por campo y no realiza la petición al servidor. |

---

## US-02 — Inicio de sesión (Login)

| Campo | Valor |
|-------|--------|
| **ID** | US-02 |
| **Título** | Inicio y cierre de sesión |
| **Prioridad** | Must (M) |
| **Estimación** | 5 SP |
| **RF alineado** | RF02 |
| **Actor** | Usuario registrado |

**Historia:** Como usuario registrado, quiero iniciar sesión con mi nombre de usuario y contraseña, para acceder a las funciones protegidas del panel (postular, publicar, mensajería).

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | Tengo credenciales válidas | Envío login en `/login` | El sistema guarda el JWT, envía `Authorization: Bearer` y me redirige a `/panel`. |
| 2 | Usuario o contraseña son incorrectos | Envío el formulario | Veo mensaje de error (“Credenciales inválidas”) y permanezco en login. |
| 3 | Tengo sesión activa | Pulso “Salir” en la barra de navegación | El JWT se borra del navegador, el estado local se limpia y vuelvo a visitante en `/inicio`. |

---

## US-03 — Gestión de perfil / organización

| Campo | Valor |
|-------|--------|
| **ID** | US-03 |
| **Título** | Gestión de mi organización (perfil organizador) |
| **Prioridad** | Must (M) |
| **Estimación** | 8 SP |
| **RF alineado** | RF04 |
| **Actor** | Usuario autenticado con rol organización |

**Historia:** Como usuario autenticado con rol de organización, quiero crear, editar y eliminar los datos de mi organización (nombre, descripción, email, teléfono, sitio web), para identificarme frente a los voluntarios al publicar oportunidades.

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | Tengo sesión iniciada y datos válidos | Completo el formulario de alta de organización y guardo | La organización aparece en mi listado de organizaciones tras refresco de datos del panel. |
| 2 | Existe una organización de mi propiedad | Modifico campos y guardo | Los cambios se reflejan contra PATCH API correctamente. |
| 3 | Confirmo la eliminación de una organización | Ejecuto eliminar | La organización desaparece del listado y las oportunidades asociadas se gestionan según cascada del modelo. |

---

## US-04 — Listado principal de oportunidades

| Campo | Valor |
|-------|--------|
| **ID** | US-04 |
| **Título** | Exploración de convocatorias (feed principal) |
| **Prioridad** | Must (M) |
| **Estimación** | 5 SP |
| **RF alineado** | RF03 |
| **Actor** | Visitante o usuario autenticado |

**Historia:** Como visitante o usuario autenticado, quiero ver un listado de oportunidades de voluntariado activas con datos de ubicación, causa, tipo de actividad y disponibilidad en cada tarjeta, para evaluar rápidamente dónde puedo colaborar.

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | El backend tiene oportunidades con `activa=true` | Abro el panel | Se muestran tarjetas con título, organización, ubicación, causa, tipo de actividad y disponibilidad. |
| 2 | No hay oportunidades activas | Abro el panel | Se muestra un mensaje de lista vacía sin error de aplicación. |
| 3 | Una organización pausa/desactiva una oportunidad | Recargo el feed | La oportunidad pausada ya no aparece en el listado público. |

---

## US-05 — Publicación de oportunidades

| Campo | Valor |
|-------|--------|
| **ID** | US-05 |
| **Título** | Publicar y administrar convocatorias |
| **Prioridad** | Must (M) |
| **Estimación** | 8 SP |
| **RF alineado** | RF05 |
| **Actor** | Organización |

**Historia:** Como organización, quiero crear, editar, pausar y eliminar convocatorias de voluntariado con todos sus datos (título, descripción, ubicación, causa, tipo de actividad, disponibilidad, requisitos, cupos, fecha), para atraer postulaciones a mis necesidades.

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | Tengo al menos una organización creada | Publico una convocatoria con datos válidos | Aparece en “Mis publicaciones” y en el feed público si `activa=true`. |
| 2 | Existe una oportunidad mía | Alterno el estado activa/inactiva | El cambio se persiste vía PATCH y se refleja en el feed público. |
| 3 | Quiero eliminar una convocatoria | Confirmo la eliminación | La oportunidad se elimina y desaparece de todos los listados. |

---

## US-06 — Postulación a voluntariados

| Campo | Valor |
|-------|--------|
| **ID** | US-06 |
| **Título** | Postularme y gestionar postulaciones |
| **Prioridad** | Must (M) |
| **Estimación** | 8 SP |
| **RF alineado** | RF06 |
| **Actor** | Voluntario / Organización |

**Historia:** Como voluntario autenticado, quiero postularme a una convocatoria activa, para que la organización pueda evaluar mi participación. Como organización, quiero ver los postulantes y actualizar el estado de las postulaciones (pendiente/aceptada/rechazada), para coordinar mi equipo de voluntarios.

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | Hay una convocatoria activa y no tengo postulación previa a ella | Pulso “Postularme” | Se registra la postulación y la interfaz muestra estado coherente (pendiente). |
| 2 | Ya existe una postulación mía para la misma oportunidad | Intento postular nuevamente | El servidor responde HTTP 400 con mensaje de duplicado interpretable por el cliente. |
| 3 | Soy organización con postulantes en mi convocatoria | Cambio el estado de una postulación y guardo | El nuevo estado (aceptada/rechazada) se persiste vía PATCH y se refleja en el listado. |

---

## US-07 — Mensajería con bandeja

| Campo | Valor |
|-------|--------|
| **ID** | US-07 |
| **Título** | Mensajería entre organización y voluntario |
| **Prioridad** | Should (S) |
| **Estimación** | 8 SP |
| **RF alineado** | RF07 |
| **Actor** | Usuario autenticado (voluntario u organización) |

**Historia:** Como usuario autenticado (voluntario u organización), quiero enviar y leer mensajes en contexto de una oportunidad/postulación, para coordinar detalles de la actividad sin depender exclusivamente de WhatsApp o email externo.

### Criterios de aceptación

| # | Dado que | Cuando | Entonces |
|---|----------|--------|----------|
| 1 | Tengo sesión activa y un contexto válido (oportunidad/destinatario) | Envío un mensaje con texto válido | El mensaje aparece en el historial tras la operación de guardado; se registra fecha/hora de envío. |
| 2 | Existen mensajes dirigidos a mi cuenta | Abro la sección de mensajes del panel | Puedo revisar mensajes recibidos y enviados vía endpoint bandeja del API. |

---

## Alineación con requisitos funcionales (RF)

Referencia cruzada del documento del proyecto (sección 9.1):

| RF | Actor | MoSCoW | Descripción breve |
|----|-------|--------|-------------------|
| RF01 | Visitante | M | Registro con validación cliente/servidor → `POST /api/usuarios/` |
| RF02 | Usuario registrado | M | Login/logout con JWT en `localStorage` y `Authorization: Bearer` |
| RF03 | Visitante/usuario | M | Feed de convocatorias activas (ubicación, causa, tipo, disponibilidad) |
| RF04 | Usuario organización | M | CRUD de organizaciones propias |
| RF05 | Usuario organización | M | CRUD de oportunidades + activar/desactivar |
| RF06 | Voluntario / Org. | M | Postulación sin duplicados; gestión de estados |
| RF07 | Usuario autenticado | S | Mensajería: `POST /api/mensajes/`, `GET /api/mensajes/bandeja/` |
| RF08 | Visitante | S | Páginas informativas (`/inicio`, `/nosotros`) y navegación SPA |


---

## Gestión en GitHub

- **Backlog / tareas:** [GitHub Projects](https://github.com/devcordoba/mano-a-mano/projects) (Kanban: Backlog, To Do, In Progress, Done)
- **Issues:** [Link](https://github.com/devcordoba/mano-a-mano/issues)
