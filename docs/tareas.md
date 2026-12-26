# EduHub – Tareas

Todas las tareas del proyecto (T01–T56), repartidas por semanas. Lo que tiene que cumplir cada tarea está en `spec.md`; los hitos del proyecto, en `plan.md`.

## Cómo trabajar

1. **Cada semana trae como mucho seis tareas, una por persona.** En la reunión semanal, cada uno coge una tarea de la semana que toca. Las tareas de una misma semana se pueden hacer a la vez: solo necesitan lo de semanas anteriores y el contrato de la API (`spec.md`, apartado 12).
2. **No se empieza una semana hasta terminar la anterior.** Quien acabe antes ayuda a quien vaya más retrasado. Si se termina todo antes de la reunión, se puede adelantar la semana siguiente.
3. **Para hacer una tarea:** ve a tu rama, trae lo último de `develop`, pídele a la IA «Haz la tarea TXX según docs/tareas.md y docs/spec.md», revisa lo que haga, marca sus casillas con `[x]`, pon «Hecho» en la tabla y abre el Pull Request hacia `develop`.
4. **Tareas manuales:** las que lo indican las hace la persona, no la IA (crear cuentas, comprar el dominio, etc.).
5. **Datos de prueba:** si una tarea necesita algo que todavía no existe (grupos, alumnos matriculados, entregas…), se usan los datos ficticios que crea el seed de T08.
6. **Cada tarea de programación incluye siempre:** backend y frontend de lo que toque, textos en `es.json` y `en.json`, pruebas, su apartado de `docs/manual-usuario.md` y una línea en `docs/investigacion-ia/registro.md` con cómo se ha usado la IA.
7. **Revisión:** cada Pull Request lo revisa otra persona. Los de las semanas 1 y 2 y los de integración (T26, T38 y T39) los revisan dos personas.
8. **Despliegues:** se montan pronto con lo que haya y en la semana 8 se vuelven a desplegar con la versión final. Cada uno incluye la configuración de servicios externos de `spec.md`, apartado 7 (callback de Google, webhook de Stripe, dominio en Turnstile, `FRONTEND_URL` y, si usa S3, CORS del bucket). La **prueba de humo** completa es: registro con correo recibido, login con correo y con Google, subida y descarga de una entrega de 9 MB, pago de prueba confirmado por webhook y recarga de una ruta interna sin 404. Los recursos de AWS se apagan al terminar cada sesión.
9. **Claves y contraseñas:** nunca en el repositorio. Se pasan por privado y cada uno las pone en su `.env`.

## Resumen

| Semana | Tarea | Nombre | Estado |
| --- | --- | --- | --- |
| — | T01 | Cierre del análisis y diseño | Hecho |
| Semana 1 | T02 | Base técnica del repositorio | Pendiente |
| Semana 1 | T03 | Claves de Google para el login | Pendiente |
| Semana 1 | T04 | Cuentas de Stripe y Turnstile | Pendiente |
| Semana 1 | T05 | AWS Learner Lab, dominio y presupuesto | Pendiente |
| Semana 1 | T06 | Guía visual del prototipo de Figma | Pendiente |
| Semana 1 | T07 | Investigación de IA (1): comparativa y registro | Pendiente |
| Semana 2 | T08 | Base de datos: esquema, migración y seed | Pendiente |
| Semana 2 | T09 | Servicios transversales | Pendiente |
| Semana 2 | T10 | Diseño base del frontend | Pendiente |
| Semana 2 | T11 | Modelos y cliente de la API en el frontend | Pendiente |
| Semana 2 | T12 | Imágenes Docker y Nginx de producción | Pendiente |
| Semana 2 | T13 | Esqueleto de la documentación | Pendiente |
| Semana 3 | T14 | Autenticación y roles: backend | Pendiente |
| Semana 3 | T15 | Autenticación y roles: frontend | Pendiente |
| Semana 3 | T16 | Registro con CAPTCHA | Pendiente |
| Semana 3 | T17 | Despliegue 1 y variante 1b en EC2 | Pendiente |
| Semana 3 | T18 | Despliegue 2: Apache y Passenger | Pendiente |
| Semana 3 | T19 | Despliegue 3: híbrido | Pendiente |
| Semana 4 | T20 | Verificación de correo | Pendiente |
| Semana 4 | T21 | Pantalla de login y cierre de sesión | Pendiente |
| Semana 4 | T22 | Login con Google | Pendiente |
| Semana 4 | T23 | Perfil y gestión de roles | Pendiente |
| Semana 4 | T24 | Asignaturas y grupos | Pendiente |
| Semana 4 | T25 | Importes y conversión de divisas | Pendiente |
| Semana 5 | T26 | Integración de H1 | Pendiente |
| Semana 5 | T27 | Asignación de profesores y matrícula | Pendiente |
| Semana 5 | T28 | Consulta de grupos | Pendiente |
| Semana 5 | T29 | Creación y consulta de tareas | Pendiente |
| Semana 5 | T30 | Pagos con Stripe y transacciones | Pendiente |
| Semana 5 | T31 | Despliegue 4: PaaS con CI/CD | Pendiente |
| Semana 6 | T32 | Entregas | Pendiente |
| Semana 6 | T33 | Seguimiento, descarga y calificación | Pendiente |
| Semana 6 | T34 | Consulta de calificaciones | Pendiente |
| Semana 6 | T35 | Correo de confirmación de pago | Pendiente |
| Semana 6 | T36 | Despliegue 5: serverless | Pendiente |
| Semana 6 | T37 | Sostenibilidad | Pendiente |
| Semana 7 | T38 | Integración de H2 | Pendiente |
| Semana 7 | T39 | Integración de H3 | Pendiente |
| Semana 7 | T40 | Revisión de seguridad y privacidad | Pendiente |
| Semana 7 | T41 | Revisión de idiomas y formatos | Pendiente |
| Semana 7 | T42 | Revisión de responsive y navegadores | Pendiente |
| Semana 7 | T43 | Investigación de IA (2): conclusiones | Pendiente |
| Semana 8 | T44 | Versión final y medidas: despliegue 1 y variante 1b | Pendiente |
| Semana 8 | T45 | Versión final y medidas: despliegue 2 | Pendiente |
| Semana 8 | T46 | Versión final y medidas: despliegue 3 | Pendiente |
| Semana 8 | T47 | Versión final y medidas: despliegue 4 | Pendiente |
| Semana 8 | T48 | Versión final y medidas: despliegue 5 | Pendiente |
| Semana 8 | T49 | Plan y resultados de pruebas | Pendiente |
| Semana 9 | T50 | Valoración de infraestructuras | Pendiente |
| Semana 9 | T51 | Manual de usuario completo | Pendiente |
| Semana 9 | T52 | Manual técnico completo | Pendiente |
| Semana 9 | T53 | Análisis y diseño actualizados | Pendiente |
| Semana 9 | T54 | Comprobación de los requisitos mínimos | Pendiente |
| Semana 9 | T55 | Presentación y entorno de demostración | Pendiente |
| Semana 10 | T56 | Entrega y defensa | Pendiente |

---

## Ya hecho

### T01 · Cierre del análisis y diseño

- [x] Requisitos funcionales RF01–RF27 y no funcionales RNF01–RNF17
- [x] Casos de uso y descripción de actores
- [x] Modelo entidad-relación
- [x] Arquitectura del sistema
- [x] Prototipos de las pantallas (Figma) y flujo de navegación
- [x] Contrato de la API REST: rutas, acceso, entrada, respuesta y códigos de error (`spec.md`, apartado 12)
- [x] Decisiones D01–D25 que cierran los puntos abiertos (`spec.md`, apartado 11)
- [x] Variables de entorno (`spec.md`, apartado 13)

**Hecho cuando:** `spec.md` recoge requisitos, decisiones, contrato de la API y variables de entorno. Cualquier cambio posterior se hace por PR y se anota en el registro de cambios de `plan.md`.

## Semana 1

Cuentas, guía visual e investigación mientras se crea el proyecto vacío.

### T02 · Base técnica del repositorio

**Requisitos:** RF26, RNF04, RNF06, RNF08, RNF09, RNF12, RNF13

- [ ] Repositorio en GitHub con `main` y `develop` protegidas (Pull Request obligatorio con al menos una revisión; los de las semanas 1 y 2 y los de integración, con dos, según «Cómo trabajar») y plantilla de PR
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

### T03 · Claves de Google para el login

**Requisitos:** RF03

Tarea manual: la hace la persona, no la IA.

- [ ] Crear el proyecto «EduHub» en console.cloud.google.com
- [ ] En **Google Auth Platform**, pulsar **Get started**: nombre EduHub, correo de soporte y público **External**
- [ ] En **Audience**, añadir como usuarios de prueba las cuentas de Google de los seis (mientras la aplicación está en pruebas, solo esas cuentas pueden entrar con Google)
- [ ] En **Clients**, crear un cliente de tipo **Web application** con la dirección de vuelta de desarrollo `http://localhost:3000/api/auth/google/callback` (las de los servidores se añaden al desplegar)
- [ ] Pasar por privado al equipo el Client ID y el Client secret, para `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET` del `.env`
- [ ] Escribir los pasos seguidos y pasárselos a quien haga T13, para el manual técnico

**Hecho cuando:** todo el equipo tiene las claves de Google en su `.env`.

### T04 · Cuentas de Stripe y Turnstile

**Requisitos:** RF01, RF23

Tarea manual: la hace la persona, no la IA.

- [ ] Crear la cuenta de Stripe y trabajar siempre en **modo de pruebas**
- [ ] Invitar como miembros del equipo de Stripe a quienes vayan a trabajar con pagos (T30, T35 y T39)
- [ ] Pasar por privado la clave secreta de pruebas, para `STRIPE_SECRET_KEY` del `.env`
- [ ] Instalar la CLI de Stripe y comprobar que inicia sesión; en desarrollo, `stripe listen` da el secreto del webhook (`STRIPE_WEBHOOK_SECRET`)
- [ ] Turnstile en desarrollo: pasar al equipo las claves de prueba que publica Cloudflare en la documentación de Turnstile (dejan pasar siempre); no hace falta cuenta
- [ ] Crear la cuenta de Cloudflare y un widget de Turnstile para los despliegues (los dominios se añaden al desplegar)
- [ ] Escribir los pasos seguidos y pasárselos a quien haga T13, para el manual técnico

**Hecho cuando:** todo el equipo tiene en su `.env` las claves de prueba de Stripe y de Turnstile.

### T05 · AWS Learner Lab, dominio y presupuesto

**Requisitos:** `spec.md`, apartado 7 (despliegues)

Tarea manual: la hace la persona, no la IA.

- [ ] Comprobar que los seis pueden entrar en su AWS Academy Learner Lab y ver su presupuesto
- [ ] Decidir en el equipo en qué Learner Lab va cada despliegue, repartiéndolos entre dos o tres personas para no gastar un solo presupuesto
- [ ] Comprobar en un Learner Lab que se pueden crear los servicios que usaremos (EC2, S3, CloudFront, Elastic Beanstalk, RDS, Lambda, API Gateway y Aurora) y apuntar cualquier restricción
- [ ] Estimar con la calculadora de precios de AWS el coste de cada despliegue y comprobar que cabe en el presupuesto (lo caro es Aurora con réplica, la NAT Gateway, el balanceador y RDS, que cobran por horas aunque no se usen)
- [ ] Comprar un dominio (decidir quién lo paga) y crear los subdominios previstos en `spec.md`, apartado 7
- [ ] Escribir todo (reparto, restricciones, costes y dominio) y pasárselo a quien haga T13, para el manual técnico

**Hecho cuando:** hay dominio, cada despliegue tiene asignado un Learner Lab y el coste estimado cabe en el presupuesto.

### T06 · Guía visual del prototipo de Figma

**Requisitos:** RNF04, RNF05

- [ ] Quien vaya a trabajar con Figma pide el plan Education (figma.com/education/apply, con el correo del instituto, tipo **Higher Ed**)
- [ ] Crear `docs/diseno.md` con: colores (con su código), tipografía y tamaños, espaciados y bordes, componentes que se repiten (botones, campos, tarjetas, tablas, avisos y menú) y la lista de pantallas con su enlace al prototipo
- [ ] Comprobar que el prototipo tiene todas las pantallas de cada rol (`spec.md`, apartado 4) y apuntar en `docs/diseno.md` las que falten
- [ ] Si hay acceso a Figma MCP, la IA puede sacar estos datos del prototipo; si no, se hace con capturas

**Hecho cuando:** `docs/diseno.md` existe y el equipo lo ha revisado.

### T07 · Investigación de IA (1): comparativa y registro

**Requisitos:** Investigación de IA

El requisito pide investigar la IA **para la realización del proyecto**: el registro de uso lo rellena todo el equipo desde esta semana.

- [ ] Crear `docs/investigacion-ia/registro.md` con una tabla: fecha, persona, herramienta, tarea, qué se pidió, resultado, errores detectados y correcciones
- [ ] Comparar proveedores para la plataforma (OpenAI, Google Gemini, Anthropic Claude): calidad en español, coste, límites y privacidad
- [ ] Comparar asistentes de IA para el desarrollo (Claude Code, Codex, Cursor, Copilot…): qué hace cada uno, precio y planes gratuitos o de estudiante

**Hecho cuando:** la plantilla de registro está creada y las dos comparativas están en `docs/investigacion-ia/`.

## Semana 2

Base de datos y piezas comunes del frontend, el backend y los despliegues.

### T08 · Base de datos: esquema, migración y seed

**Requisitos:** apartado 8 de `spec.md`, RNF15 (índices), RNF17

- [ ] `schema.prisma` con las 13 entidades del modelo E/R (ROL, USUARIO, TOKEN_VERIFICACION, ASIGNATURA, GRUPO, PROFESOR_GRUPO, MATRICULA, TAREA, ENTREGA, CALIFICACION, CONTRATACION, TRANSACCION, TIPO_CAMBIO)
- [ ] Claves únicas: email, google_id, token_hash, stripe_session_id, (id_tarea, id_alumno) en ENTREGA, id_entrega en CALIFICACION
- [ ] Fechas como `timestamptz` (UTC)
- [ ] Índices en las consultas frecuentes (tareas por grupo, entregas por tarea, matrículas por alumno y por grupo)
- [ ] Migración inicial
- [ ] `estado` de usuario con valores `activo` e `inactivo` (D07)
- [ ] Seed de instalación (todos los entornos): los tres roles y la cuenta de administrador verificada con `ADMIN_EMAIL` y `ADMIN_PASSWORD` (D06)
- [ ] Seed de desarrollo (solo con `DEMO_MODE=true`): datos ficticios de asignaturas, grupos, profesores asignados a esos grupos, alumnos matriculados en ellos, algunas tareas, algunas entregas (con archivos pequeños de prueba en el almacenamiento local) y algunas notas, con `SEED_DEMO_PASSWORD`, que usan los botones de demo (D24). Son los datos con los que cada tarea trabaja mientras la parte de otra persona no está terminada
- [ ] El seed se puede ejecutar varias veces sin duplicar datos

**Hecho cuando:** `prisma migrate dev` y `prisma db seed` funcionan desde cero y el equipo ha revisado el esquema.

### T09 · Servicios transversales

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

### T10 · Diseño base del frontend

**Requisitos:** RNF04, RNF05, D24

- [ ] Tailwind configurado con los colores, la letra y los espaciados de `docs/diseno.md`
- [ ] Componentes comunes en `frontend/src/app/shared`: botón, campo de formulario, tarjeta, tabla, aviso y diálogo de confirmación
- [ ] Layout general: cabecera, menú y zona de contenido, responsive (móvil, tableta y escritorio); el menú muestra todas las opciones y T15 lo filtra por rol
- [ ] Pantalla de acceso según el prototipo, solo el diseño (los formularios los conectan T16, T21 y T22), sin el enlace «¿Has olvidado la contraseña?» y con los botones de demo solo si `DEMO_MODE=true` (D24)
- [ ] Textos en `es.json` y `en.json`, con claves que empiecen por `comun.` y `acceso.`

**Hecho cuando:** la aplicación arranca con el layout y la pantalla de acceso, y se ve bien en móvil y escritorio.

### T11 · Modelos y cliente de la API en el frontend

**Requisitos:** RNF09, D25

- [ ] Interfaces de TypeScript para todos los modelos de `spec.md`, apartado 12, en `frontend/src/app/core/api`
- [ ] Un servicio de Angular por módulo (autenticación, usuarios, organización, tareas, pagos y divisas) con un método por cada ruta del apartado 12, siempre con rutas relativas `/api`
- [ ] Tratamiento común de errores: leer el `code` de la respuesta y mostrar su texto traducido
- [ ] Traducción de todos los `code` de error del apartado 12 en `es.json` y `en.json`, con claves que empiecen por `errores.` (D25)
- [ ] Pruebas unitarias de los servicios con respuestas simuladas

**Hecho cuando:** cualquier pantalla puede llamar a la API con estos servicios sin escribir peticiones a mano.

### T12 · Imágenes Docker y Nginx de producción

**Requisitos:** `spec.md` apartado 7 (despliegue 1), RNF15 (compresión)

- [ ] Imágenes Docker ligeras de frontend (Nginx) y backend
- [ ] `docker-compose.prod.yml`: nginx (perfil `nginx-contenedor`), backend y postgres, con volúmenes persistentes para la base de datos y los archivos, red interna y dependencias definidas (el backend espera a que PostgreSQL esté sano)
- [ ] Nginx: sirve el build de Angular, redirige rutas internas a `index.html`, proxy inverso de `/api` al backend en el puerto 3000, compresión activada y `client_max_body_size 11m`
- [ ] Para la variante 1b: `docker-compose.1b.yml` (backend publicado solo en `127.0.0.1:3000`) y un archivo de ejemplo con la configuración de Nginx del sistema
- [ ] Probarlo en local: con `docker compose -f docker-compose.prod.yml --profile nginx-contenedor up -d`, la aplicación responde en `http://localhost`

**Hecho cuando:** el entorno de producción arranca en local con un solo comando.

### T13 · Esqueleto de la documentación

**Requisitos:** Documentación de análisis, pruebas y manuales (`spec.md`, apartado 3)

- [ ] `docs/manual-usuario.md` con un apartado por rol (visitante, alumno, profesor y administrador) y un hueco por pantalla; cada tarea rellena el suyo
- [ ] `docs/manual-tecnico.md` con: requisitos previos, instalación en local, cuentas y claves (con los pasos que pasan T03, T04 y T05) y un apartado por despliegue (1 y 1b, 2, 3, 4 y 5)
- [ ] `docs/plan-pruebas.md`: qué se prueba (unitarias, integración y prueba de humo), cómo se ejecuta y una tabla de resultados
- [ ] Enlazar los tres desde `README.md`

**Hecho cuando:** los tres documentos existen con su estructura y con los pasos de las cuentas.

## Semana 3

Autenticación, registro y primeros despliegues.

### T14 · Autenticación y roles: backend

**Requisitos:** RF06, RNF02, RNF05

- [ ] Emisión y validación de JWT firmado con expiración de 2 horas (Passport JWT, D01)
- [ ] En cada petición, cargar el usuario de la base de datos y usar su rol y estado actuales (D02)
- [ ] Guard de autenticación global y decorador para rutas públicas
- [ ] Decorador `@Roles()` y guard de rol
- [ ] Utilidad común para comprobar acceso a un grupo o tarea (profesor asignado, alumno con matrícula activa)
- [ ] Filtro global de errores con el formato `{ statusCode, code, message }` (apartado 12)
- [ ] `POST /api/auth/login` con correo y contraseña; rechazar si el correo no está verificado o la cuenta está inactiva (D07); devolver `LoginRespuestaDto`
- [ ] Pruebas unitarias de guards y permisos, y de integración del login

**Hecho cuando:** con los usuarios del seed, el login devuelve el token y cada rol solo puede llamar a sus rutas; las pruebas lo demuestran.

### T15 · Autenticación y roles: frontend

**Requisitos:** RF06, RNF02, RNF05

- [ ] Servicio de sesión que guarda el token en memoria y en `sessionStorage`, nunca en `localStorage` (D01)
- [ ] Interceptor HTTP que añade `Authorization: Bearer <token>` y, ante un 401, cierra la sesión y lleva al acceso con el aviso «sesión caducada»
- [ ] Guards de rutas por estado y por rol
- [ ] Menú del layout (hecho en T10) filtrado por rol, con acceso al perfil y al cierre de sesión
- [ ] Botones de demo de la pantalla de acceso (solo con `DEMO_MODE=true`) conectados al login, para entrar con los usuarios del seed
- [ ] Pruebas unitarias de guards e interceptor

Trabaja con el contrato de la API (`spec.md`, apartado 12): el login lo hace T14 en esta misma semana. Para probar antes de que esté unido, simula su respuesta en las pruebas.

**Hecho cuando:** entrando con los botones de demo, cada rol solo ve su menú y sus pantallas.

### T16 · Registro con CAPTCHA

**Requisitos:** RF01, RNF01

- [ ] `POST /api/auth/registro` con DTO validado (correo, contraseña de mínimo 8 caracteres con letra y número, nombre, apellidos, idioma y zona horaria del navegador) (D03, D08)
- [ ] Verificación del token de Cloudflare Turnstile en el backend
- [ ] Hash con Argon2id
- [ ] Cuenta creada con rol alumno y `email_verificado = false`
- [ ] Pantalla de registro con el widget de Turnstile, responsive

### T17 · Despliegue 1 y variante 1b en EC2

**Requisitos:** `spec.md` apartado 7 (despliegue 1), RNF03 (HTTPS), RNF11

- [ ] Subdominio del VPS (comprado en T05) apuntando a una IP elástica de la instancia
- [ ] EC2 con Debian 12; solo puertos 80 y 443 expuestos
- [ ] Levantar `docker-compose.prod.yml` (hecho en T12) con el perfil `nginx-contenedor`
- [ ] HTTPS con Let's Encrypt
- [ ] Variante 1b en la misma instancia: parar la variante 1, levantar el compose sin el perfil `nginx-contenedor` y con `docker-compose.1b.yml`, y usar Nginx instalado con `apt`, sirviendo el build desde su `root`, con proxy inverso de `/api`, HTTPS y `client_max_body_size 11m`
- [ ] SMTP del proveedor por el puerto 587 (EC2 bloquea el 25)
- [ ] Configuración de servicios externos para el dominio (Google, Stripe, Turnstile, `FRONTEND_URL`)
- [ ] Prueba de humo con lo que ya funcione, en las dos variantes (la completa se hace en T44)
- [ ] Apartado «Despliegue 1 y 1b» de `docs/manual-tecnico.md`: requisitos previos, instalación, configuración y puesta en marcha desde cero en otro VPS
- [ ] Apagar la instancia al terminar si no hace falta tenerla encendida

**Hecho cuando:** la aplicación responde por HTTPS en el subdominio en las dos variantes, y otra persona del equipo la levanta desde cero siguiendo solo el manual.

### T18 · Despliegue 2: Apache y Passenger

**Requisitos:** Despliegue 2

- [ ] VPS con Apache sirviendo Angular desde el DocumentRoot
- [ ] API Node.js publicada en `/api` con Passenger; comprobar si Passenger entrega la ruta con o sin `/api` y ajustar `API_PREFIX`
- [ ] Rutas del frontend redirigidas a `index.html` (sin 404), excluyendo `/api`
- [ ] HTTPS con Let's Encrypt y `LimitRequestBody` de al menos 11 MB
- [ ] PostgreSQL en el VPS; archivos en disco local fuera del DocumentRoot
- [ ] Prueba de humo con lo que ya funcione y apartado «Despliegue 2» de `docs/manual-tecnico.md`
- [ ] Apagar los recursos al terminar

Se despliega lo que haya en ese momento. En la semana 8 se vuelve a desplegar con la versión final (T45).

### T19 · Despliegue 3: híbrido

**Requisitos:** Despliegue 3

- [ ] Backend y base de datos en un servidor local con el docker-compose del despliegue 1
- [ ] Backend publicado por HTTPS en un subdominio propio (DNS dinámico, puerto 443 y Let's Encrypt), con el Nginx del perfil `nginx-contenedor` como proxy de `/api`
- [ ] Frontend en un bucket S3 privado; distribución CloudFront con el comportamiento por defecto hacia S3 (Origin Access Control y CloudFront Function para `index.html`) y `/api/*` hacia el servidor local, sin caché y con `AllViewerExceptHostHeader` (sin páginas de error personalizadas)
- [ ] Archivos de las entregas en S3, en un bucket privado con CORS para el dominio de CloudFront y regla de ciclo de vida para `pendientes/`
- [ ] El servidor local accede a S3 con un usuario IAM limitado al bucket (`AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`)
- [ ] Prueba de humo con lo que ya funcione y apartado «Despliegue 3» de `docs/manual-tecnico.md`
- [ ] Apagar los recursos al terminar

Se despliega lo que haya en ese momento. En la semana 8 se vuelve a desplegar con la versión final (T46).

## Semana 4

Resto del acceso, primeras pantallas de organización y divisas.

### T20 · Verificación de correo

**Requisitos:** RF02

- [ ] Generar token de un solo uso; guardar solo su hash, con caducidad de 24 horas (D04)
- [ ] Enviar correo con el enlace, en el idioma del usuario (Mailpit en desarrollo)
- [ ] `POST /api/auth/verificar`: marca `email_verificado`, rellena `fecha_uso` y rechaza tokens usados o caducados
- [ ] `POST /api/auth/reenviar-verificacion`: anula los enlaces anteriores y responde siempre igual (D04)
- [ ] Pantalla de resultado de la verificación, con opción de pedir un enlace nuevo

### T21 · Pantalla de login y cierre de sesión

**Requisitos:** RF03, RF04

- [ ] Formulario de login de la pantalla de acceso (diseño de T10) conectado a `POST /api/auth/login` (hecho en T14)
- [ ] Mostrar traducidos los errores `CREDENCIALES_INVALIDAS`, `EMAIL_NO_VERIFICADO` y `CUENTA_INACTIVA`
- [ ] Guardar el token con el servicio de sesión (T15)
- [ ] Redirigir al panel principal según el rol
- [ ] Cierre de sesión: limpiar el estado y volver a la pantalla de acceso

### T22 · Login con Google

**Requisitos:** RF01, RF03

- [ ] Estrategia Google OAuth 2.0 / OpenID Connect con Passport
- [ ] Rechazar si Google no indica el correo como verificado (D05)
- [ ] Si la cuenta no existe, crearla con rol alumno, `google_id` y `email_verificado = true`; si existe, asociar el `google_id`; si existía sin verificar, borrar además su contraseña y sus enlaces pendientes (D05)
- [ ] Parámetro `state` en una cookie firmada y `HttpOnly` de 10 minutos, sin sesión en el servidor (D05)
- [ ] Redirigir al frontend con el token en el fragmento `#token=…`; el frontend lo guarda y borra el fragmento (D05)
- [ ] Botón «Continuar con Google» en la pantalla de acceso

### T23 · Perfil y gestión de roles

**Requisitos:** RF05, RF07

- [ ] Pantalla de perfil: idioma (es/en), zona horaria y moneda preferida (EUR/USD/GBP)
- [ ] Al guardar, la interfaz cambia de idioma y de formato al momento
- [ ] Pantalla de administración de usuarios: cambiar rol entre alumno y profesor, solo para el admin
- [ ] Rechazar el cambio si el usuario es administrador o tiene asignaciones o matrículas activas, explicando qué retirar (D09)

### T24 · Asignaturas y grupos

**Requisitos:** RF08, RF09

- [ ] CRUD de asignaturas (solo admin)
- [ ] CRUD de grupos asociados a una asignatura (solo admin)
- [ ] No permitir borrar asignaturas con grupos ni grupos con tareas (D10)
- [ ] Pantallas de gestión académica

### T25 · Importes y conversión de divisas

**Requisitos:** RF21, RF22

- [ ] Mostrar el importe de «Ampliación EduHub» (`PRECIO_SERVICIO_EUR`) en euros con el formato del idioma activo (D19)
- [ ] Consultar Frankfurter desde el backend y guardar el tipo en `tipo_cambio` con la fecha UTC de la consulta (caché de un día, con `upsert`); si falla, usar el último guardado con su fecha (D21)
- [ ] Prueba: en sábado y domingo solo se llama a Frankfurter una vez al día
- [ ] Mostrar el equivalente en la moneda preferida del usuario (USD o GBP); con EUR, sin conversión (D20)

## Semana 5

Se cierra el hito H1 y se sigue con organización, tareas y pagos.

### T26 · Integración de H1

- [ ] Comprobar que todas las tareas de M1 están unidas en `develop`
- [ ] Flujo completo en el VPS: registro con CAPTCHA → correo → verificación → login (correo y Google) → perfil → cambio de rol → logout
- [ ] Probar en Chrome, Firefox, Edge y Safari, escritorio y móvil (RNF07)
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H1 en `plan.md`.

### T27 · Asignación de profesores y matrícula

**Requisitos:** RF10, RF11

- [ ] Asignar y retirar uno o varios profesores de un grupo (solo usuarios con rol profesor)
- [ ] Matricular alumnos de forma individual o seleccionándolos de una lista, y darlos de baja (estado `baja`, conservando entregas y notas) (D11)
- [ ] Pantallas dentro de gestión académica

### T28 · Consulta de grupos

**Requisitos:** RF12

- [ ] Profesor: lista de sus grupos asignados («Mis grupos»)
- [ ] Alumno: lista de los grupos en los que está matriculado
- [ ] Nadie ve grupos ajenos

### T29 · Creación y consulta de tareas

**Requisitos:** RF13, RF14

- [ ] Profesor: crear tarea en uno de sus grupos con título, enunciado y fecha límite futura (D12)
- [ ] Fecha límite guardada en UTC y mostrada en la zona del usuario
- [ ] Alumno: «Mis tareas» con los estados pendiente, entregada, calificada y no entregada, y detalle de la tarea (D16)

### T30 · Pagos con Stripe y transacciones

**Requisitos:** RF23, RF24

- [ ] `POST /api/pagos/checkout`: reutilizar o crear la contratación `pendiente` e iniciar Stripe Checkout en modo pruebas, en EUR, con caducidad de 30 minutos, haciendo caducar antes las sesiones abiertas de esa contratación, y con las URLs de vuelta de D22 (solo admin; 409 si ya está activa) (D19, D20, D22)
- [ ] Webhook con verificación de firma: `checkout.session.completed` pagado → `pagada` y contratación `activa`; `checkout.session.expired` o `checkout.session.async_payment_failed` → `fallida`; eventos repetidos se ignoran (D22)
- [ ] Pantalla de resultado del pago (pagado, pendiente o cancelado, volviendo a consultar mientras esté pendiente) y estado de las transacciones
- [ ] En desarrollo, reenviar los webhooks con la CLI de Stripe

### T31 · Despliegue 4: PaaS con CI/CD

**Requisitos:** Despliegue 4

- [ ] Backend en contenedor en Elastic Beanstalk con autoescalado de 1 a 3 instancias y comprobación de salud en `/api/salud`
- [ ] Base de datos en RDS PostgreSQL; archivos en S3 con permisos dados por el rol de la instancia
- [ ] Balanceador con escucha HTTPS y certificado de AWS Certificate Manager para un subdominio propio
- [ ] Frontend en S3 + CloudFront, con `/api/*` hacia el balanceador por HTTPS (misma configuración que el despliegue 3)
- [ ] GitHub Actions al integrar en `main` (al cerrar una etapa): pruebas, `prisma migrate deploy`, despliegue del backend y subida del frontend a S3 con invalidación de CloudFront
- [ ] Probar el autoescalado con una prueba de carga y registrar cuántas instancias se levantan
- [ ] Prueba de humo con lo que ya funcione y apartado «Despliegue 4» de `docs/manual-tecnico.md`
- [ ] Borrar el entorno al terminar (el balanceador y RDS cobran por horas)

Se despliega lo que haya en ese momento. En la semana 8 se vuelve a desplegar con la versión final (T47).

## Semana 6

Entregas, calificaciones, último despliegue y sostenibilidad.

### T32 · Entregas

**Requisitos:** RF15, RF16

- [ ] `POST /api/tareas/:id/entrega/subida`: comprobar matrícula, plazo, tipo (PDF, JPEG, PNG, WebP o ZIP) y tamaño (≤ 10 MB) y devolver la URL firmada de 5 minutos del módulo `almacenamiento` (D13, D14)
- [ ] Frontend: comprobar tipo y tamaño antes de pedir la subida y subir el archivo directamente a la URL con barra de progreso
- [ ] `PUT /api/tareas/:id/entrega`: comprobar que el archivo existe, su tamaño real y su firma; si no es válido, borrarlo y responder 400 (D13)
- [ ] Mover el archivo de `pendientes/` a su clave definitiva y crear o sustituir la entrega (una por alumno y tarea), borrando el archivo anterior
- [ ] Probar con `STORAGE_DRIVER=local` y con `STORAGE_DRIVER=s3`, con archivos de 9 MB y de 11 MB, y con un archivo renombrado de otro tipo

### T33 · Seguimiento, descarga y calificación

**Requisitos:** RF17, RF18, RF19

- [ ] Profesor: lista del grupo para cada tarea con quién ha entregado y quién no; vencido el plazo, «No entregada» (D15)
- [ ] `GET /api/entregas/:id/descarga`: comprobar el permiso y devolver la URL firmada con el nombre original (D18); probar con los dos `STORAGE_DRIVER` y con un nombre con tildes
- [ ] Calificar con nota de 0 a 10 con hasta 2 decimales, también después del plazo, y poder modificarla (D17)

### T34 · Consulta de calificaciones

**Requisitos:** RF20

- [ ] Alumno: «Mis calificaciones» con la nota y el estado de cada tarea

### T35 · Correo de confirmación de pago

**Requisitos:** RF25

- [ ] Cuando la transacción pasa a `pagada` o `fallida`, enviar al admin un correo con servicio, importe, moneda, estado y fecha, en su idioma (D23)

### T36 · Despliegue 5: serverless

**Requisitos:** Despliegue 5

- [ ] Backend NestJS con adaptador para AWS Lambda detrás de API Gateway HTTP API (stage `$default`)
- [ ] Alta disponibilidad: Lambda en dos subredes de zonas distintas; Aurora Serverless v2 con escritura y réplica de lectura en otra zona; probar una conmutación por error y anotar cuánto tarda
- [ ] Prisma con `binaryTargets` para Lambda y `connection_limit=1`
- [ ] NAT Gateway para que la Lambda llegue a Google, Stripe, Turnstile, Frankfurter y el SMTP; endpoint de puerta de enlace de VPC para S3
- [ ] Archivos en S3 con URLs firmadas (nunca a través de Lambda); frontend en S3 + CloudFront con `/api/*` hacia API Gateway
- [ ] Comprobar que el webhook de Stripe verifica la firma a través del adaptador (cuerpo sin procesar)
- [ ] Estimación de costes con crecimiento progresivo (por ejemplo, 1, 10 y 50 centros), incluidas la réplica de Aurora y la NAT Gateway
- [ ] Prueba de humo con lo que ya funcione y apartado «Despliegue 5» de `docs/manual-tecnico.md`
- [ ] Borrar el entorno al terminar (Aurora con réplica y la NAT Gateway cobran por horas)

Se despliega lo que haya en ese momento. En la semana 8 se vuelve a desplegar con la versión final (T48).

### T37 · Sostenibilidad

**Requisitos:** RNF14, RNF15

- [ ] Comprobar y documentar las medidas: carga diferida de rutas, imágenes optimizadas, compresión en Nginx, caché diaria de divisas, índices, imágenes de contenedor ligeras e instancias dimensionadas
- [ ] Relacionar cada medida con los ODS 9, 12 y 13

## Semana 7

Se cierran los hitos H2 y H3 y se revisa toda la aplicación.

### T38 · Integración de H2

- [ ] Comprobar que todas las tareas de M2 y M3 están unidas en `develop`
- [ ] Flujo completo en el VPS: admin crea asignatura y grupo → asigna profesor → matricula alumnos → profesor crea tarea → alumno entrega y sustituye → profesor ve el seguimiento, descarga y califica → alumno ve la nota
- [ ] Comprobar que nadie accede a grupos o tareas ajenos
- [ ] Probar en navegadores y móvil (RNF07)
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H2 en `plan.md`.

### T39 · Integración de H3

- [ ] Comprobar que todas las tareas de M4 están unidas en `develop`
- [ ] Flujo completo en el VPS: admin ve el importe en euros y en su moneda → paga con Stripe en modo pruebas → el webhook confirma → la contratación se activa → llega el correo
- [ ] Comprobar también un pago fallido: iniciar un pago, no completarlo y hacer caducar la sesión con la CLI (`stripe checkout sessions expire <id>`)
- [ ] Revisar con el anexo de requisitos mínimos de la propuesta que todas las funcionalidades P1 existen
- [ ] Actualizar estado en `plan.md`

**Hecho cuando:** se cumplen los criterios de H3 en `plan.md`.

### T40 · Revisión de seguridad y privacidad

**Requisitos:** RNF01, RNF02, RNF03, RNF17

- [ ] Comprobar en el código cada punto de RNF03: HTTPS, validación de entradas, CAPTCHA y firma del webhook verificados en el servidor, acceso a grupo o tarea comprobado en cada petición, archivos validados y claves solo en el backend
- [ ] Intentar entrar con cada rol en rutas de otros roles y en grupos ajenos: tiene que dar 403
- [ ] Comprobar que no hay claves en el repositorio ni en su historial
- [ ] Privacidad (RNF17): solo los datos personales necesarios, y solo datos ficticios en el seed, las pruebas y las capturas
- [ ] Corregir cada fallo, o abrir una incidencia en GitHub si es de otra tarea

**Hecho cuando:** la lista está revisada y no queda ningún fallo sin corregir o sin incidencia.

### T41 · Revisión de idiomas y formatos

**Requisitos:** RF26, RF27, RNF06

- [ ] Recorrer todas las pantallas en español y en inglés: ningún texto sin traducir
- [ ] Fechas y horas en la zona horaria del usuario; números y monedas con el formato es-ES o en-US
- [ ] Correos automáticos en el idioma del usuario
- [ ] Mensajes de error traducidos
- [ ] Corregir cada fallo, o abrir una incidencia en GitHub si es de otra tarea

**Hecho cuando:** toda la aplicación funciona igual de bien en los dos idiomas.

### T42 · Revisión de responsive y navegadores

**Requisitos:** RNF04, RNF05, RNF07

- [ ] Todas las pantallas en móvil, tableta y escritorio
- [ ] Chrome, Firefox, Edge y Safari
- [ ] Cada rol ve solo su menú y sus opciones
- [ ] Corregir cada fallo, o abrir una incidencia en GitHub si es de otra tarea

**Hecho cuando:** todas las pantallas se ven y funcionan bien en los cuatro navegadores y en los tres tamaños.

### T43 · Investigación de IA (2): conclusiones

**Requisitos:** Investigación de IA

- [ ] Comparar los asistentes de IA para el desarrollo con los datos reales de `docs/investigacion-ia/registro.md`: en qué tareas ayudaron, cuánto tiempo ahorraron y qué errores cometieron
- [ ] Conclusiones: qué ayudó, qué no, riesgos (código incorrecto, privacidad, dependencia) y buenas prácticas
- [ ] Documentar el uso de `AGENTS.md` como forma de dar el mismo contexto a todos los asistentes, con ejemplos reales del proyecto
- [ ] Justificar las herramientas elegidas
- [ ] Es documental: no obliga a implementar la IA en la aplicación

**Hecho cuando:** la investigación de IA está completa en `docs/investigacion-ia/`.

## Semana 8

Versión final en los cinco despliegues, con sus medidas.

### T44 · Versión final y medidas: despliegue 1 y variante 1b

**Requisitos:** `spec.md`, apartado 7

- [ ] Desplegar en el despliegue 1 (y en la variante 1b) la versión de `develop` con todo el P1
- [ ] Prueba de humo completa (ver «Cómo trabajar»)
- [ ] Medir y apuntar para la valoración (T50): coste (del Learner Lab o estimado), tiempo de respuesta de tres pantallas y de la API, y horas que ha costado ponerlo en marcha
- [ ] Capturas para la memoria
- [ ] Actualizar su apartado de `docs/manual-tecnico.md`
- [ ] Apagar o borrar los recursos de AWS al terminar

**Hecho cuando:** el despliegue 1, en sus dos variantes, pasa la prueba de humo completa y sus medidas están apuntadas.

### T45 · Versión final y medidas: despliegue 2

**Requisitos:** `spec.md`, apartado 7

- [ ] Desplegar en el despliegue 2 la versión de `develop` con todo el P1
- [ ] Prueba de humo completa (ver «Cómo trabajar»)
- [ ] Medir y apuntar para la valoración (T50): coste (del Learner Lab o estimado), tiempo de respuesta de tres pantallas y de la API, y horas que ha costado ponerlo en marcha
- [ ] Capturas para la memoria
- [ ] Actualizar su apartado de `docs/manual-tecnico.md`
- [ ] Apagar o borrar los recursos de AWS al terminar

**Hecho cuando:** el despliegue 2 pasa la prueba de humo completa y sus medidas están apuntadas.

### T46 · Versión final y medidas: despliegue 3

**Requisitos:** `spec.md`, apartado 7

- [ ] Desplegar en el despliegue 3 la versión de `develop` con todo el P1
- [ ] Prueba de humo completa (ver «Cómo trabajar»)
- [ ] Medir y apuntar para la valoración (T50): coste (del Learner Lab o estimado), tiempo de respuesta de tres pantallas y de la API, y horas que ha costado ponerlo en marcha
- [ ] Capturas para la memoria
- [ ] Actualizar su apartado de `docs/manual-tecnico.md`
- [ ] Apagar o borrar los recursos de AWS al terminar

**Hecho cuando:** el despliegue 3 pasa la prueba de humo completa y sus medidas están apuntadas.

### T47 · Versión final y medidas: despliegue 4

**Requisitos:** `spec.md`, apartado 7

- [ ] Desplegar en el despliegue 4 la versión de `develop` con todo el P1
- [ ] Prueba de humo completa (ver «Cómo trabajar»)
- [ ] Medir y apuntar para la valoración (T50): coste (del Learner Lab o estimado), tiempo de respuesta de tres pantallas y de la API, y horas que ha costado ponerlo en marcha
- [ ] Capturas para la memoria
- [ ] Actualizar su apartado de `docs/manual-tecnico.md`
- [ ] Probar el autoescalado con una prueba de carga y apuntar cuántas instancias se levantan
- [ ] Apagar o borrar los recursos de AWS al terminar

**Hecho cuando:** el despliegue 4 pasa la prueba de humo completa y sus medidas están apuntadas.

### T48 · Versión final y medidas: despliegue 5

**Requisitos:** `spec.md`, apartado 7

- [ ] Desplegar en el despliegue 5 la versión de `develop` con todo el P1
- [ ] Prueba de humo completa (ver «Cómo trabajar»)
- [ ] Medir y apuntar para la valoración (T50): coste (del Learner Lab o estimado), tiempo de respuesta de tres pantallas y de la API, y horas que ha costado ponerlo en marcha
- [ ] Capturas para la memoria
- [ ] Actualizar su apartado de `docs/manual-tecnico.md`
- [ ] Completar la estimación de costes (1, 10 y 50 centros) con los datos medidos
- [ ] Apagar o borrar los recursos de AWS al terminar

**Hecho cuando:** el despliegue 5 pasa la prueba de humo completa y sus medidas están apuntadas.

### T49 · Plan y resultados de pruebas

**Requisitos:** RNF13

- [ ] Completar `docs/plan-pruebas.md`: pruebas unitarias y de integración de cada módulo y qué comprueban
- [ ] Resultado de la CI en `develop` (todas en verde) y cobertura si la da Jest
- [ ] Recoger al final de la semana los resultados de las pruebas de humo de T44 a T48

**Hecho cuando:** `docs/plan-pruebas.md` tiene el plan y los resultados reales.

## Semana 9

Documentación final y preparación de la defensa.

### T50 · Valoración de infraestructuras

**Requisitos:** Valoración nube frente a local u OVH

- [ ] Con las medidas de T44 a T48 (coste, rendimiento y esfuerzo), comparar la nube pública con el despliegue local y con un VPS en OVH
- [ ] Criterios: requisitos legales (RGPD, datos de menores y ubicación de los datos en la UE), seguridad y confidencialidad, coste de computación y transferencia, requisitos tecnológicos e integración con otras infraestructuras
- [ ] Conclusión: qué opción recomendaríamos para un centro real y por qué

**Hecho cuando:** la valoración está escrita con datos reales de los cinco despliegues.

### T51 · Manual de usuario completo

**Requisitos:** Manual de usuario

- [ ] Revisar y completar `docs/manual-usuario.md`: cada pantalla de cada rol, con capturas y datos ficticios
- [ ] Comprobar que alguien que no conoce la aplicación puede seguirlo

**Hecho cuando:** el manual cubre todas las pantallas de los cuatro roles.

### T52 · Manual técnico completo

**Requisitos:** RNF11, manual técnico de despliegue

- [ ] Revisar y completar `docs/manual-tecnico.md`: instalación en local, cuentas y claves, y los seis despliegues
- [ ] Pedir a otra persona del equipo que siga el apartado del despliegue 1 desde cero en otro VPS y corregir lo que falle

**Hecho cuando:** otra persona levanta el despliegue 1 desde cero siguiendo solo el manual.

### T53 · Análisis y diseño actualizados

**Requisitos:** Documentación de análisis y diseño

- [ ] Actualizar el documento de análisis y diseño (requisitos, casos de uso, modelo de datos, arquitectura y API) con lo que se ha implementado de verdad
- [ ] Comprobar que `spec.md` coincide con el código

**Hecho cuando:** la documentación de análisis y diseño describe la aplicación tal como es.

### T54 · Comprobación de los requisitos mínimos

**Requisitos:** `spec.md`, apartado 10

- [ ] Comprobar uno por uno los requisitos mínimos del proyecto (`spec.md`, apartado 10, y la lista del profesor) y apuntar dónde se cumple cada uno, con un enlace o una captura
- [ ] Si falta alguno, avisar al equipo enseguida

**Hecho cuando:** todos los requisitos mínimos tienen su prueba de que se cumplen.

### T55 · Presentación y entorno de demostración

**Requisitos:** Defensa

- [ ] Preparar la presentación y el guion de la defensa, con el reparto de partes entre los seis
- [ ] Preparar el entorno de demostración con datos ficticios y escribir cómo levantarlo el día de la defensa (T56 lo levanta y se ensaya)

**Hecho cuando:** la presentación está lista para ensayar.

## Semana 10

Entrega y defensa, entre todos.

### T56 · Entrega y defensa

- [ ] Corrección final de la memoria
- [ ] Entorno de demostración levantado y con datos ficticios
- [ ] Presentación preparada y ensayada, con reparto de partes entre los seis
