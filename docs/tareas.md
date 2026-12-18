# EduHub – Tareas

Todas las tareas del proyecto, ordenadas por etapa. Las etapas y lo que hay que tener para cerrar cada una están en `plan.md`; lo que tiene que cumplir cada tarea, en `spec.md`.

## Cómo leer este archivo

- **Se va en orden:** no se empieza una etapa hasta cerrar la anterior.
- **Dentro de cada etapa:** primero las tareas «Entre todos», después las de «Una persona» (cada uno la suya, a la vez) y, al final, la tarea de juntarlo todo.
- **«Entre todos»:** tareas que todos necesitan. Se acuerdan en grupo y su Pull Request lo revisan dos personas, aunque las programe una sola.
- **«Una persona»:** tareas que alguien puede hacer solo, sin esperar a nadie, en cuanto está hecho lo que pone en «Depende de».
- **Cada tarea de «Una persona» incluye siempre:** backend y frontend, textos en `es.json` y `en.json`, pruebas, su apartado del manual de usuario y un revisor distinto de quien la hace.
- **Despliegues:** cada uno incluye la configuración de servicios externos de `spec.md`, apartado 7 (callback de Google, webhook de Stripe, dominio en Turnstile, `FRONTEND_URL` y, si usa S3, CORS del bucket). Un despliegue está hecho cuando pasa la **prueba de humo**: registro con correo recibido, login con correo y con Google, subida y descarga de una entrega de 9 MB, pago de prueba confirmado por webhook y recarga de una ruta interna sin 404.
- **Al terminar una tarea:** marca sus casillas con `[x]` y pon «Hecho» en la tabla.

## Resumen

| Tarea | Nombre | Etapa | Quién | Depende de | Estado |
| --- | --- | --- | --- | --- | --- |
| T01 | Cierre del análisis y diseño | H0 | Entre todos | — | Hecho |
| T02 | Base técnica del repositorio | H0 | Entre todos | T01 | Pendiente |
| T03 | Base de datos: esquema, migración y seed | H0 | Entre todos | T01, T02 | Pendiente |
| T04 | Núcleo de autenticación y roles | H1 | Entre todos | T03 | Pendiente |
| T05 | Servicios transversales | H1 | Entre todos | T02 | Pendiente |
| T06 | Despliegue 1 y variante 1b: VPS con Docker Compose y Nginx | H1 | Entre todos | T02, T03 | Pendiente |
| T07 | Registro con CAPTCHA | H1 | Una persona | T03 | Pendiente |
| T08 | Verificación de correo | H1 | Una persona | T07, T05 | Pendiente |
| T09 | Login con correo y cierre de sesión | H1 | Una persona | T04, T08 | Pendiente |
| T10 | Login con Google | H1 | Una persona | T04 | Pendiente |
| T11 | Perfil y gestión de roles | H1 | Una persona | T04 | Pendiente |
| T12 | Integración de H1 | H1 | Entre todos | T04 a T11 | Pendiente |
| T13 | Asignaturas y grupos | H2 | Una persona | T04 | Pendiente |
| T14 | Asignación de profesores y matrícula | H2 | Una persona | T11, T13 | Pendiente |
| T15 | Consulta de grupos | H2 | Una persona | T14 | Pendiente |
| T16 | Creación y consulta de tareas | H2 | Una persona | T14 | Pendiente |
| T17 | Entregas | H2 | Una persona | T16, T05 | Pendiente |
| T18 | Seguimiento, descarga y calificación | H2 | Una persona | T17 | Pendiente |
| T19 | Consulta de calificaciones | H2 | Una persona | T18 | Pendiente |
| T20 | Integración de H2 | H2 | Entre todos | T12 a T19 | Pendiente |
| T21 | Importes y conversión de divisas | H3 | Una persona | T04, T05 | Pendiente |
| T22 | Pagos con Stripe y transacciones | H3 | Una persona | T21 | Pendiente |
| T23 | Correo de confirmación de pago | H3 | Una persona | T22, T05 | Pendiente |
| T24 | Despliegue 2: Apache y Passenger | H3 | Una persona | T06 | Pendiente |
| T25 | Integración de H3 | H3 | Entre todos | T20 a T24 | Pendiente |
| T26 | Despliegue 3: híbrido | H4 | Una persona | T05, T06 | Pendiente |
| T27 | Despliegue 4: PaaS con CI/CD | H4 | Una persona | T26 | Pendiente |
| T28 | Despliegue 5: serverless | H4 | Una persona | T27 | Pendiente |
| T29 | Investigación de IA (registro desde H0) | H4 | Una persona | — | Pendiente |
| T30 | Sostenibilidad | H4 | Una persona | — | Pendiente |
| T31 | Cierre del P1: valoración y documentación | H4 | Entre todos | T25 a T30 | Pendiente |
| T32 | Entrega y defensa | H5 | Entre todos | T31 | Pendiente |

---

## Etapa H0 · Análisis, diseño y base técnica

### T01 · Cierre del análisis y diseño · Entre todos

**Depende de:** —

- [x] Requisitos funcionales RF01–RF27 y no funcionales RNF01–RNF17
- [x] Casos de uso y descripción de actores
- [x] Modelo entidad-relación
- [x] Arquitectura del sistema
- [x] Prototipos de las pantallas (Figma) y flujo de navegación
- [x] Contrato de la API REST: rutas, acceso, entrada, respuesta y códigos de error (`spec.md`, apartado 12)
- [x] Decisiones D01–D25 que cierran los puntos abiertos (`spec.md`, apartado 11)
- [x] Variables de entorno (`spec.md`, apartado 13)

**Hecho cuando:** `spec.md` recoge requisitos, decisiones, contrato de la API y variables de entorno. Cualquier cambio posterior se hace por PR y se anota en el registro de cambios de `plan.md`.

### T02 · Base técnica del repositorio · Entre todos

**Depende de:** T01

**Requisitos:** RF26, RNF04, RNF06, RNF08, RNF09, RNF12, RNF13

- [ ] Repositorio en GitHub con `main` y `develop` protegidas (Pull Request obligatorio con al menos una revisión; los cambios comunes, con dos, según la regla de arriba) y plantilla de PR
- [ ] Integración continua (lint y pruebas) en cada Pull Request a `develop` y a `main`
- [ ] `frontend/`: Angular + Tailwind CSS + Transloco con `es.json` y `en.json` y selector de idioma
- [ ] `frontend/`: rutas por área (acceso, administración, profesorado, alumnado, perfil) con carga diferida
- [ ] `frontend/`: llamadas a la API siempre con rutas relativas `/api/...`; en desarrollo, proxy de Angular hacia `localhost:3000`
- [ ] `frontend/`: carga de `GET /api/config/publica` al arrancar
- [ ] `backend/`: NestJS + Prisma, prefijo global desde `API_PREFIX` (por defecto `api`), ValidationPipe global con class-validator
- [ ] `backend/`: rutas `GET /api/config/publica` y `GET /api/salud`
- [ ] `backend/`: módulos vacíos según `spec.md`, apartado 7
- [ ] `docker-compose.yml` de desarrollo: PostgreSQL, PostgreSQL de pruebas y Mailpit
- [ ] Base de datos de pruebas separada (`.env.test`): el script `test:e2e` carga `.env.test`, aplica las migraciones y vacía y siembra la base antes de ejecutar; la CI la levanta como servicio de PostgreSQL
- [ ] ESLint y Prettier en los dos proyectos
- [ ] `.env.example` con todas las variables de `spec.md`, apartado 13 (sin valores reales)
- [ ] `AGENTS.md` con comandos reales y estructura real (es el único archivo de instrucciones para IA)
- [ ] Quien use Claude Code, con la versión 2.1.277 o posterior: sin `CLAUDE.md`, las versiones anteriores no leen `AGENTS.md`. Comprobarlo preguntándole al empezar «¿qué normas tienes para este proyecto?»
- [ ] `README.md` con arranque rápido

**Hecho cuando:** cualquiera clona el repositorio, sigue el README y tiene frontend y backend en marcha; la CI pasa en verde.

### T03 · Base de datos: esquema, migración y seed · Entre todos

**Depende de:** T01, T02

**Requisitos:** apartado 8 de `spec.md`, RNF15 (índices), RNF17

- [ ] `schema.prisma` con las 13 entidades del modelo E/R (ROL, USUARIO, TOKEN_VERIFICACION, ASIGNATURA, GRUPO, PROFESOR_GRUPO, MATRICULA, TAREA, ENTREGA, CALIFICACION, CONTRATACION, TRANSACCION, TIPO_CAMBIO)
- [ ] Claves únicas: email, google_id, token_hash, stripe_session_id, (id_tarea, id_alumno) en ENTREGA, id_entrega en CALIFICACION
- [ ] Fechas como `timestamptz` (UTC)
- [ ] Índices en las consultas frecuentes (tareas por grupo, entregas por tarea, matrículas por alumno y por grupo)
- [ ] Migración inicial
- [ ] `estado` de usuario con valores `activo` e `inactivo` (D07)
- [ ] Seed de instalación (todos los entornos): los tres roles y la cuenta de administrador verificada con `ADMIN_EMAIL` y `ADMIN_PASSWORD` (D06)
- [ ] Seed de desarrollo (solo con `DEMO_MODE=true`): datos ficticios de asignaturas, grupos, profesores y alumnos, con `SEED_DEMO_PASSWORD`, que usan los botones de demo (D24)
- [ ] El seed se puede ejecutar varias veces sin duplicar datos

**Hecho cuando:** `prisma migrate dev` y `prisma db seed` funcionan desde cero y el equipo ha revisado el esquema.

## Etapa H1 · Acceso completo desplegado en el VPS

### T04 · Núcleo de autenticación y roles · Entre todos

**Depende de:** T03

**Requisitos:** RF06, RNF02, RNF05

Backend:
- [ ] Emisión y validación de JWT firmado con expiración de 2 horas (Passport JWT, D01)
- [ ] En cada petición, cargar el usuario de la base de datos y usar su rol y estado actuales (D02)
- [ ] Guard de autenticación global y decorador para rutas públicas
- [ ] Decorador `@Roles()` y guard de rol
- [ ] Utilidad común para comprobar acceso a un grupo o tarea (profesor asignado, alumno con matrícula activa)
- [ ] Filtro global de errores con el formato `{ statusCode, code, message }` (apartado 12)

Frontend:
- [ ] Servicio de sesión que guarda el token en memoria y en `sessionStorage`, nunca en `localStorage` (D01)
- [ ] Interceptor HTTP que añade `Authorization: Bearer <token>` y, ante un 401, cierra la sesión y lleva al acceso con el aviso «sesión caducada»
- [ ] Traducción de los `code` de error de la API en `es.json` y `en.json` (D25)
- [ ] Guards de rutas por estado y por rol
- [ ] Layout con menú principal según el rol y acceso al perfil y al cierre de sesión
- [ ] Pantalla de acceso según el prototipo, sin el enlace «¿Has olvidado la contraseña?» y con los botones de demo solo si `DEMO_MODE=true` (D24)

- [ ] Pruebas unitarias de guards y permisos

**Hecho cuando:** con usuarios del seed, cada rol solo ve y llama a lo suyo, y las pruebas lo demuestran.

### T05 · Servicios transversales · Entre todos

**Depende de:** T02

**Requisitos:** RF27, RNF10, RNF16

- [ ] Módulo `correo`: Nodemailer con SMTP configurable; Mailpit en desarrollo; plantillas en es y en
- [ ] Módulo `almacenamiento`: misma interfaz para disco local y S3, elegido con `STORAGE_DRIVER`: generar URL firmada de subida (a `pendientes/`) y de descarga (5 minutos, con `Content-Disposition`), comprobar existencia y tamaño, leer los primeros bytes, mover a la clave definitiva y borrar (D13, D18)
- [ ] Limpieza de `pendientes/` a las 24 horas: regla de ciclo de vida en S3; tarea diaria en el backend con disco local
- [ ] Con `local`: rutas `PUT /api/almacenamiento/subidas/:token` y `GET /api/almacenamiento/descargas/:token` con token firmado; archivos fuera de cualquier carpeta pública
- [ ] Con `s3`: URLs `PUT` firmadas con el tipo; el tamaño se comprueba al confirmar; credenciales del rol de AWS o, sin rol, de un usuario IAM limitado al bucket
- [ ] Configuración centralizada por variables de entorno, validada al arrancar
- [ ] Formato regional en el frontend: locales es-ES y en-US, pipes de fecha con la zona horaria del usuario y de moneda
- [ ] Pruebas unitarias de zonas horarias y monedas

**Hecho cuando:** cualquier módulo puede enviar un correo, guardar un archivo y mostrar fechas y monedas formateadas sin saber en qué entorno corre.

### T06 · Despliegue 1 y variante 1b: VPS con Docker Compose y Nginx · Entre todos

**Depende de:** T02, T03

**Requisitos:** `spec.md` apartado 7 (despliegue 1), RNF03 (HTTPS), RNF11, RNF15 (compresión)

- [ ] Imágenes Docker ligeras de frontend (Nginx) y backend
- [ ] `docker-compose.prod.yml`: nginx (perfil `nginx-contenedor`), backend y postgres, con volúmenes persistentes para la base de datos y los archivos, red interna y dependencias definidas (el backend espera a que PostgreSQL esté sano)
- [ ] Dominio propio con un subdominio para el VPS apuntando a una IP elástica de la instancia
- [ ] Nginx: sirve el build de Angular, redirige rutas internas a `index.html`, proxy inverso de `/api` al backend en el puerto 3000, compresión activada y `client_max_body_size 11m`
- [ ] EC2 con Debian 12; solo puertos 80 y 443 expuestos
- [ ] HTTPS con Let's Encrypt
- [ ] Variante 1b en la misma instancia: parar la variante 1, levantar el compose sin el perfil `nginx-contenedor` y con `docker-compose.1b.yml` (backend solo en `127.0.0.1:3000`), y usar Nginx instalado con `apt`, sirviendo el build desde su `root`, con proxy inverso de `/api`, HTTPS y `client_max_body_size 11m`
- [ ] SMTP del proveedor por el puerto 587 (EC2 bloquea el 25)
- [ ] Configuración de servicios externos para el dominio (Google, Stripe, Turnstile, `FRONTEND_URL`)
- [ ] Prueba de humo (ver «Cómo leer este archivo») en las dos variantes
- [ ] Manual técnico de despliegue (base): requisitos previos, instalación, configuración y puesta en marcha desde cero en otro VPS, con las dos variantes

**Hecho cuando:** otra persona del equipo, siguiendo solo el manual, levanta el entorno desde cero.

### T07 · Registro con CAPTCHA · Una persona

**Requisitos:** RF01, RNF01 · **Depende de:** T03

- [ ] `POST /api/auth/registro` con DTO validado (correo, contraseña de mínimo 8 caracteres con letra y número, nombre, apellidos, idioma y zona horaria del navegador) (D03, D08)
- [ ] Verificación del token de Cloudflare Turnstile en el backend
- [ ] Hash con Argon2id
- [ ] Cuenta creada con rol alumno y `email_verificado = false`
- [ ] Pantalla de registro con el widget de Turnstile, responsive

### T08 · Verificación de correo · Una persona

**Requisitos:** RF02 · **Depende de:** T07, T05

- [ ] Generar token de un solo uso; guardar solo su hash, con caducidad de 24 horas (D04)
- [ ] Enviar correo con el enlace, en el idioma del usuario (Mailpit en desarrollo)
- [ ] `POST /api/auth/verificar`: marca `email_verificado`, rellena `fecha_uso` y rechaza tokens usados o caducados
- [ ] `POST /api/auth/reenviar-verificacion`: anula los enlaces anteriores y responde siempre igual (D04)
- [ ] Pantalla de resultado de la verificación, con opción de pedir un enlace nuevo

### T09 · Login con correo y cierre de sesión · Una persona

**Requisitos:** RF03, RF04 · **Depende de:** T04, T08

- [ ] `POST /api/auth/login`; rechazar si no está verificado o la cuenta está inactiva (D07)
- [ ] Devolver el JWT y guardarlo con el servicio de sesión (T04)
- [ ] Redirigir al panel principal según el rol
- [ ] Cierre de sesión: limpiar el estado y volver a la pantalla de acceso

### T10 · Login con Google · Una persona

**Requisitos:** RF01, RF03 · **Depende de:** T04

- [ ] Estrategia Google OAuth 2.0 / OpenID Connect con Passport
- [ ] Rechazar si Google no indica el correo como verificado (D05)
- [ ] Si la cuenta no existe, crearla con rol alumno, `google_id` y `email_verificado = true`; si existe, asociar el `google_id`; si existía sin verificar, borrar además su contraseña y sus enlaces pendientes (D05)
- [ ] Parámetro `state` en una cookie firmada y `HttpOnly` de 10 minutos, sin sesión en el servidor (D05)
- [ ] Redirigir al frontend con el token en el fragmento `#token=…`; el frontend lo guarda y borra el fragmento (D05)
- [ ] Botón «Continuar con Google» en la pantalla de acceso

### T11 · Perfil y gestión de roles · Una persona

**Requisitos:** RF05, RF07 · **Depende de:** T04

- [ ] Pantalla de perfil: idioma (es/en), zona horaria y moneda preferida (EUR/USD/GBP)
- [ ] Al guardar, la interfaz cambia de idioma y de formato al momento
- [ ] Pantalla de administración de usuarios: cambiar rol entre alumno y profesor, solo para el admin
- [ ] Rechazar el cambio si el usuario es administrador o tiene asignaciones o matrículas activas, explicando qué retirar (D09)

### T12 · Integración de H1 · Entre todos

**Depende de:** T04 a T11

- [ ] Comprobar que todas las tareas de M1 están unidas en `develop`
- [ ] Flujo completo en el VPS: registro con CAPTCHA → correo → verificación → login (correo y Google) → perfil → cambio de rol → logout
- [ ] Probar en Chrome, Firefox, Edge y Safari, escritorio y móvil (RNF07)
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H1 en `plan.md`.

## Etapa H2 · Ciclo completo de una tarea

### T13 · Asignaturas y grupos · Una persona

**Requisitos:** RF08, RF09 · **Depende de:** T04

- [ ] CRUD de asignaturas (solo admin)
- [ ] CRUD de grupos asociados a una asignatura (solo admin)
- [ ] No permitir borrar asignaturas con grupos ni grupos con tareas (D10)
- [ ] Pantallas de gestión académica

### T14 · Asignación de profesores y matrícula · Una persona

**Requisitos:** RF10, RF11 · **Depende de:** T11, T13

- [ ] Asignar y retirar uno o varios profesores de un grupo (solo usuarios con rol profesor)
- [ ] Matricular alumnos de forma individual o seleccionándolos de una lista, y darlos de baja (estado `baja`, conservando entregas y notas) (D11)
- [ ] Pantallas dentro de gestión académica

### T15 · Consulta de grupos · Una persona

**Requisitos:** RF12 · **Depende de:** T14

- [ ] Profesor: lista de sus grupos asignados («Mis grupos»)
- [ ] Alumno: lista de los grupos en los que está matriculado
- [ ] Nadie ve grupos ajenos

### T16 · Creación y consulta de tareas · Una persona

**Requisitos:** RF13, RF14 · **Depende de:** T14

- [ ] Profesor: crear tarea en uno de sus grupos con título, enunciado y fecha límite futura (D12)
- [ ] Fecha límite guardada en UTC y mostrada en la zona del usuario
- [ ] Alumno: «Mis tareas» con los estados pendiente, entregada, calificada y no entregada, y detalle de la tarea (D16)

### T17 · Entregas · Una persona

**Requisitos:** RF15, RF16 · **Depende de:** T16, T05

- [ ] `POST /api/tareas/:id/entrega/subida`: comprobar matrícula, plazo, tipo (PDF, JPEG, PNG, WebP o ZIP) y tamaño (≤ 10 MB) y devolver la URL firmada de 5 minutos del módulo `almacenamiento` (D13, D14)
- [ ] Frontend: comprobar tipo y tamaño antes de pedir la subida y subir el archivo directamente a la URL con barra de progreso
- [ ] `PUT /api/tareas/:id/entrega`: comprobar que el archivo existe, su tamaño real y su firma; si no es válido, borrarlo y responder 400 (D13)
- [ ] Mover el archivo de `pendientes/` a su clave definitiva y crear o sustituir la entrega (una por alumno y tarea), borrando el archivo anterior
- [ ] Probar con `STORAGE_DRIVER=local` y con `STORAGE_DRIVER=s3`, con archivos de 9 MB y de 11 MB, y con un archivo renombrado de otro tipo

### T18 · Seguimiento, descarga y calificación · Una persona

**Requisitos:** RF17, RF18, RF19 · **Depende de:** T17

- [ ] Profesor: lista del grupo para cada tarea con quién ha entregado y quién no; vencido el plazo, «No entregada» (D15)
- [ ] `GET /api/entregas/:id/descarga`: comprobar el permiso y devolver la URL firmada con el nombre original (D18); probar con los dos `STORAGE_DRIVER` y con un nombre con tildes
- [ ] Calificar con nota de 0 a 10 con hasta 2 decimales, también después del plazo, y poder modificarla (D17)

### T19 · Consulta de calificaciones · Una persona

**Requisitos:** RF20 · **Depende de:** T18

- [ ] Alumno: «Mis calificaciones» con la nota y el estado de cada tarea

### T20 · Integración de H2 · Entre todos

**Depende de:** T12 a T19

- [ ] Comprobar que todas las tareas de M2 y M3 están unidas en `develop`
- [ ] Flujo completo en el VPS: admin crea asignatura y grupo → asigna profesor → matricula alumnos → profesor crea tarea → alumno entrega y sustituye → profesor ve el seguimiento, descarga y califica → alumno ve la nota
- [ ] Comprobar que nadie accede a grupos o tareas ajenos
- [ ] Probar en navegadores y móvil (RNF07)
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H2 en `plan.md`.

## Etapa H3 · Funcionalidades P1 completas

### T21 · Importes y conversión de divisas · Una persona

**Requisitos:** RF21, RF22 · **Depende de:** T04, T05

- [ ] Mostrar el importe de «Ampliación EduHub» (`PRECIO_SERVICIO_EUR`) en euros con el formato del idioma activo (D19)
- [ ] Consultar Frankfurter desde el backend y guardar el tipo en `tipo_cambio` con la fecha UTC de la consulta (caché de un día, con `upsert`); si falla, usar el último guardado con su fecha (D21)
- [ ] Prueba: en sábado y domingo solo se llama a Frankfurter una vez al día
- [ ] Mostrar el equivalente en la moneda preferida del usuario (USD o GBP); con EUR, sin conversión (D20)

### T22 · Pagos con Stripe y transacciones · Una persona

**Requisitos:** RF23, RF24 · **Depende de:** T21

- [ ] `POST /api/pagos/checkout`: reutilizar o crear la contratación `pendiente` e iniciar Stripe Checkout en modo pruebas, en EUR, con caducidad de 30 minutos, haciendo caducar antes las sesiones abiertas de esa contratación, y con las URLs de vuelta de D22 (solo admin; 409 si ya está activa) (D19, D20, D22)
- [ ] Webhook con verificación de firma: `checkout.session.completed` pagado → `pagada` y contratación `activa`; `checkout.session.expired` o `checkout.session.async_payment_failed` → `fallida`; eventos repetidos se ignoran (D22)
- [ ] Pantalla de resultado del pago (pagado, pendiente o cancelado, volviendo a consultar mientras esté pendiente) y estado de las transacciones
- [ ] En desarrollo, reenviar los webhooks con la CLI de Stripe

### T23 · Correo de confirmación de pago · Una persona

**Requisitos:** RF25 · **Depende de:** T22, T05

- [ ] Cuando la transacción pasa a `pagada` o `fallida`, enviar al admin un correo con servicio, importe, moneda, estado y fecha, en su idioma (D23)

### T24 · Despliegue 2: Apache y Passenger · Una persona

**Requisitos:** Despliegue 2 · **Depende de:** T06

- [ ] VPS con Apache sirviendo Angular desde el DocumentRoot
- [ ] API Node.js publicada en `/api` con Passenger; comprobar si Passenger entrega la ruta con o sin `/api` y ajustar `API_PREFIX`
- [ ] Rutas del frontend redirigidas a `index.html` (sin 404), excluyendo `/api`
- [ ] HTTPS con Let's Encrypt y `LimitRequestBody` de al menos 11 MB
- [ ] PostgreSQL en el VPS; archivos en disco local fuera del DocumentRoot
- [ ] Prueba de humo y guía en el manual técnico

### T25 · Integración de H3 · Entre todos

**Depende de:** T20 a T24

- [ ] Comprobar que todas las tareas de M4 están unidas en `develop`
- [ ] Flujo completo en el VPS: admin ve el importe en euros y en su moneda → paga con Stripe en modo pruebas → el webhook confirma → la contratación se activa → llega el correo
- [ ] Comprobar también un pago fallido: iniciar un pago, no completarlo y hacer caducar la sesión con la CLI (`stripe checkout sessions expire <id>`)
- [ ] Revisar con el anexo de requisitos mínimos de la propuesta que todas las funcionalidades P1 existen
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H3 en `plan.md`.

## Etapa H4 · Todo el P1 desplegado, probado y documentado

### T26 · Despliegue 3: híbrido · Una persona

**Requisitos:** Despliegue 3 · **Depende de:** T05, T06

- [ ] Backend y base de datos en un servidor local con el docker-compose del despliegue 1
- [ ] Backend publicado por HTTPS en un subdominio propio (DNS dinámico, puerto 443 y Let's Encrypt), con el Nginx del perfil `nginx-contenedor` como proxy de `/api`
- [ ] Frontend en un bucket S3 privado; distribución CloudFront con el comportamiento por defecto hacia S3 (Origin Access Control y CloudFront Function para `index.html`) y `/api/*` hacia el servidor local, sin caché y con `AllViewerExceptHostHeader` (sin páginas de error personalizadas)
- [ ] Archivos de las entregas en S3, en un bucket privado con CORS para el dominio de CloudFront y regla de ciclo de vida para `pendientes/`
- [ ] El servidor local accede a S3 con un usuario IAM limitado al bucket (`AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`)
- [ ] Prueba de humo y guía en el manual técnico

### T27 · Despliegue 4: PaaS con CI/CD · Una persona

**Requisitos:** Despliegue 4 · **Depende de:** T26

- [ ] Backend en contenedor en Elastic Beanstalk con autoescalado de 1 a 3 instancias y comprobación de salud en `/api/salud`
- [ ] Base de datos en RDS PostgreSQL; archivos en S3 con permisos dados por el rol de la instancia
- [ ] Balanceador con escucha HTTPS y certificado de AWS Certificate Manager para un subdominio propio
- [ ] Frontend en S3 + CloudFront, con `/api/*` hacia el balanceador por HTTPS (misma configuración que el despliegue 3)
- [ ] GitHub Actions al integrar en `main` (al cerrar una etapa): pruebas, `prisma migrate deploy`, despliegue del backend y subida del frontend a S3 con invalidación de CloudFront
- [ ] Probar el autoescalado con una prueba de carga y registrar cuántas instancias se levantan
- [ ] Prueba de humo y guía en el manual técnico

### T28 · Despliegue 5: serverless · Una persona

**Requisitos:** Despliegue 5 · **Depende de:** T27

- [ ] Backend NestJS con adaptador para AWS Lambda detrás de API Gateway HTTP API (stage `$default`)
- [ ] Alta disponibilidad: Lambda en dos subredes de zonas distintas; Aurora Serverless v2 con escritura y réplica de lectura en otra zona; probar una conmutación por error y anotar cuánto tarda
- [ ] Prisma con `binaryTargets` para Lambda y `connection_limit=1`
- [ ] NAT Gateway para que la Lambda llegue a Google, Stripe, Turnstile, Frankfurter y el SMTP; endpoint de puerta de enlace de VPC para S3
- [ ] Archivos en S3 con URLs firmadas (nunca a través de Lambda); frontend en S3 + CloudFront con `/api/*` hacia API Gateway
- [ ] Comprobar que el webhook de Stripe verifica la firma a través del adaptador (cuerpo sin procesar)
- [ ] Estimación de costes con crecimiento progresivo (por ejemplo, 1, 10 y 50 centros), incluidas la réplica de Aurora y la NAT Gateway
- [ ] Prueba de humo y guía en el manual técnico

### T29 · Investigación de IA (registro desde H0) · Una persona

**Requisitos:** Investigación de IA · **Depende de:** —

El requisito pide investigar la IA **para la realización del proyecto**, así que el registro de uso empieza desde H0 y se cierra en H4.

- [ ] Registro de uso de asistentes de IA durante el desarrollo en `docs/investigacion-ia/registro.md`: fecha, herramienta, tarea, qué se pidió, resultado, errores detectados y correcciones
- [ ] Documentar el uso de `AGENTS.md` como forma de dar el mismo contexto a todos los asistentes, con ejemplos reales del proyecto
- [ ] Comparar asistentes de IA para el desarrollo (programación, pruebas y documentación) con los datos del registro
- [ ] Comparar proveedores para la plataforma (OpenAI, Google Gemini, Anthropic Claude): calidad en español, coste, límites y privacidad
- [ ] Conclusiones: qué ayudó, qué no, riesgos (código incorrecto, privacidad, dependencia) y buenas prácticas
- [ ] Es documental: no obliga a implementar la IA en la aplicación

### T30 · Sostenibilidad · Una persona

**Requisitos:** RNF14, RNF15 · **Depende de:** —

- [ ] Comprobar y documentar las medidas: carga diferida de rutas, imágenes optimizadas, compresión en Nginx, caché diaria de divisas, índices, imágenes de contenedor ligeras e instancias dimensionadas
- [ ] Relacionar cada medida con los ODS 9, 12 y 13

### T31 · Cierre del P1: valoración y documentación · Entre todos

**Depende de:** T25 a T30

- [ ] Valoración de infraestructuras con datos reales de los cinco despliegues (coste, rendimiento y esfuerzo): nube pública frente a local y VPS en OVH, según requisitos legales (RGPD, datos de menores, ubicación en la UE), seguridad y confidencialidad, coste de computación y transferencia, requisitos tecnológicos e integración con otras infraestructuras
- [ ] Plan y resultados de pruebas (unitarias e integración en CI)
- [ ] Manual de usuario completo, por rol
- [ ] Manual técnico de despliegue completo, con una guía de cada despliegue cloud
- [ ] Documentación de análisis y diseño actualizada con lo implementado
- [ ] Revisión de privacidad (RNF17): solo datos necesarios y solo datos ficticios
- [ ] Comprobar uno por uno los requisitos mínimos (`spec.md`, apartado 10)

**Hecho cuando:** se cumple el criterio de cierre: todo el P1, incluidos los cinco despliegues, funciona y está probado y documentado.

## Etapa H5 · Entrega y defensa

### T32 · Entrega y defensa · Entre todos

**Depende de:** T31

- [ ] Corrección final de la memoria
- [ ] Entorno de demostración levantado y con datos ficticios
- [ ] Presentación preparada y ensayada, con reparto de partes entre los seis
