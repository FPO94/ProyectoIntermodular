# EduHub – Hitos comunes

Trabajo compartido del que dependen todos los demás. Se decide en grupo y lo revisan al menos dos personas antes de cerrarlo, aunque lo programe una sola.

**Regla:** si un cambio obliga a otra persona a cambiar su código (el esquema de la base de datos, un DTO compartido, los guards, el layout), es común y va por PR con dos revisiones.

Orden y criterios de cada hito: `plan.md`. Requisitos: `spec.md`.

## Resumen

| ID | Tarea | Hito | Depende de | Estado |
| --- | --- | --- | --- | --- |
| HC-01 | Cierre del análisis y diseño | H0 | — | Hecho |
| HC-02 | Base técnica del repositorio | H0 | HC-01 | Pendiente |
| HC-03 | Base de datos: esquema, migración y seed | H0 | HC-01, HC-02 | Pendiente |
| HC-04 | Núcleo de autenticación y roles | H1 | HC-03 | Pendiente |
| HC-05 | Servicios transversales | H1 | HC-02 | Pendiente |
| HC-06 | Despliegue 1 y variante 1b: VPS con Docker Compose y Nginx | H1 | HC-02, HC-03 | Pendiente |
| HC-07 | Integración de H1 | H1 | HC-04 a HC-06, HI-01 a HI-05 | Pendiente |
| HC-08 | Integración de H2 | H2 | HC-07, HI-06 a HI-12 | Pendiente |
| HC-09 | Integración de H3 | H3 | HC-08, HI-13 a HI-16 | Pendiente |
| HC-10 | Cierre del P1: valoración y documentación | H4 | HC-09, HI-17 a HI-21 | Pendiente |
| HC-11 | Entrega y defensa | H5 | HC-10 | Pendiente |

---

## HC-01 · Cierre del análisis y diseño · H0

- [x] Requisitos funcionales RF01–RF27 y no funcionales RNF01–RNF17
- [x] Casos de uso y descripción de actores
- [x] Modelo entidad-relación
- [x] Arquitectura del sistema
- [x] Prototipos de las pantallas (Figma) y flujo de navegación
- [x] Contrato de la API REST: rutas, acceso, entrada, respuesta y códigos de error (`spec.md`, apartado 12)
- [x] Decisiones D01–D25 que cierran los puntos abiertos (`spec.md`, apartado 11)
- [x] Variables de entorno (`spec.md`, apartado 13)

**Hecho cuando:** `spec.md` recoge requisitos, decisiones, contrato de la API y variables de entorno. Cualquier cambio posterior se hace por PR y se anota en el registro de cambios de `plan.md`.

## HC-02 · Base técnica del repositorio · H0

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

## HC-03 · Base de datos: esquema, migración y seed · H0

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

## HC-04 · Núcleo de autenticación y roles · H1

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

## HC-05 · Servicios transversales · H1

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

## HC-06 · Despliegue 1 y variante 1b: VPS con Docker Compose y Nginx · H1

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
- [ ] Prueba de humo (ver `hitos-independientes.md`, Despliegues) en las dos variantes
- [ ] Manual técnico de despliegue (base): requisitos previos, instalación, configuración y puesta en marcha desde cero en otro VPS, con las dos variantes

**Hecho cuando:** otra persona del equipo, siguiendo solo el manual, levanta el entorno desde cero.

## HC-07 · Integración de H1 · H1

- [ ] Comprobar que todas las tareas de M1 están unidas en `develop`
- [ ] Flujo completo en el VPS: registro con CAPTCHA → correo → verificación → login (correo y Google) → perfil → cambio de rol → logout
- [ ] Probar en Chrome, Firefox, Edge y Safari, escritorio y móvil (RNF07)
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H1 en `plan.md`.

## HC-08 · Integración de H2 · H2

- [ ] Comprobar que todas las tareas de M2 y M3 están unidas en `develop`
- [ ] Flujo completo en el VPS: admin crea asignatura y grupo → asigna profesor → matricula alumnos → profesor crea tarea → alumno entrega y sustituye → profesor ve el seguimiento, descarga y califica → alumno ve la nota
- [ ] Comprobar que nadie accede a grupos o tareas ajenos
- [ ] Probar en navegadores y móvil (RNF07)
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H2 en `plan.md`.

## HC-09 · Integración de H3 · H3

- [ ] Comprobar que todas las tareas de M4 están unidas en `develop`
- [ ] Flujo completo en el VPS: admin ve el importe en euros y en su moneda → paga con Stripe en modo pruebas → el webhook confirma → la contratación se activa → llega el correo
- [ ] Comprobar también un pago fallido: iniciar un pago, no completarlo y hacer caducar la sesión con la CLI (`stripe checkout sessions expire <id>`)
- [ ] Revisar con el anexo de requisitos mínimos de la propuesta que todas las funcionalidades P1 existen
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H3 en `plan.md`.

## HC-10 · Cierre del P1: valoración y documentación · H4

- [ ] Valoración de infraestructuras con datos reales de los cinco despliegues (coste, rendimiento y esfuerzo): nube pública frente a local y VPS en OVH, según requisitos legales (RGPD, datos de menores, ubicación en la UE), seguridad y confidencialidad, coste de computación y transferencia, requisitos tecnológicos e integración con otras infraestructuras
- [ ] Plan y resultados de pruebas (unitarias e integración en CI)
- [ ] Manual de usuario completo, por rol
- [ ] Manual técnico de despliegue completo, con una guía de cada despliegue cloud
- [ ] Documentación de análisis y diseño actualizada con lo implementado
- [ ] Revisión de privacidad (RNF17): solo datos necesarios y solo datos ficticios
- [ ] Comprobar uno por uno los requisitos mínimos (`spec.md`, apartado 10)

**Hecho cuando:** se cumple el criterio de cierre: todo el P1, incluidos los cinco despliegues, funciona y está probado y documentado.

## HC-11 · Entrega y defensa · H5

- [ ] Corrección final de la memoria
- [ ] Entorno de demostración levantado y con datos ficticios
- [ ] Presentación preparada y ensayada, con reparto de partes entre los seis
