# EduHub – Especificación

> Fuente de verdad sobre **qué** hace EduHub.
> Se basa en la *Propuesta de proyecto intermodular* y en el documento *Primeros apartados* (análisis y diseño).
> Si el código y este documento no coinciden, se corrigen en el mismo PR.
> Los identificadores (RF, RNF) son los del documento de análisis: no se renumeran.
> Las decisiones que completan los requisitos (D01–D25) están en el apartado 11 y el contrato de la API en el 12.

<!-- Propuesta de Sergio: dividir este archivo por módulos (SDD). Yo lo mantendría todo en un solo archivo para que la IA tenga todo el contexto y las funcionalidades no se pisen. Decidir en la reunión. -->

## 1. Visión

EduHub es una aplicación web para **un único centro educativo** que reúne en un solo lugar la organización de asignaturas y grupos y el ciclo completo de una tarea: publicación, entrega y calificación. Incluye además un módulo de contratación y pago en modo de pruebas con consulta de tipos de cambio.

**Problema que resuelve.** Hoy el trabajo del aula se reparte entre varias herramientas (tareas, entregas, hojas de cálculo para las notas y correo). Es difícil saber quién ha entregado, las notas están dispersas, los plazos no se controlan solos y los datos del alumnado, a menudo menor de edad, acaban en servicios distintos.

## 2. Prioridades

| Nivel | Qué incluye | Regla |
| --- | --- | --- |
| **P1** – Mínimo comprometido | Módulos M1–M4, requisitos transversales, cinco despliegues, documentación, pruebas, investigación de IA y sostenibilidad | Obligatorio. Ninguna funcionalidad P1 puede sustituirse por una P2. |
| **P2** – Ampliaciones previstas | Todo lo que no es requisito mínimo, salvo la IA (apartado 9) | Solo se empieza con el P1 terminado, probado y desplegado. |
| **P3** – Ampliaciones futuras | Varios centros, biblioteca digital, familias, etc. (apartado 9) | Solo si sobra tiempo tras el P2. |
| **Opcional final** – IA | Generador de actividades y asistente de dudas (apartado 9) | Lo último de todo. El proyecto está completo sin ella. |

La **investigación** sobre IA sí es P1; su **implementación** en la aplicación es opcional.

## 3. Alcance

### Incluye
- Los módulos M1–M4 y los requisitos transversales funcionando de principio a fin.
- Cinco despliegues con la misma base de código, más la variante 1b con Nginx del sistema (apartado 7).
- Valoración de infraestructuras: nube pública frente a despliegue local y VPS en OVH.
- Documentación: análisis y diseño, plan y resultados de pruebas, manual de usuario y manual técnico de despliegue reproducible desde cero en otro VPS, con una guía de cada despliegue cloud.
- Pruebas unitarias y de integración ejecutadas en GitHub Actions.
- Investigación de IA: proveedores para la plataforma y uso real de asistentes de IA en el desarrollo del proyecto, con registro de su uso y resultados.
- Medidas de sostenibilidad (ODS 9, 12 y 13).

### No incluye
- Cobros reales: Stripe funciona solo en modo de pruebas.
- Entrenamiento de modelos de IA propios.
- Aplicación móvil nativa (la web responsive cubre el móvil).
- Kubernetes (como PaaS se usa AWS Elastic Beanstalk).
- Varios centros: la primera versión es para un único centro.

### Limitaciones
- Servicios externos en sus planes gratuitos o de prueba, con sus límites.
- Entornos cloud creados con los créditos de AWS disponibles; tras validarlos y documentarlos pueden apagarse y volver a levantarse siguiendo el manual.
- **Solo datos ficticios.** Nunca datos reales de alumnado menor de edad.

### Criterio de cierre
El proyecto está completo cuando **todo el P1, incluidos los cinco despliegues, funciona y está probado y documentado**. P2, P3 e IA no son necesarios para el cierre.

## 4. Actores, roles y permisos

| Actor | Descripción | Funciones principales |
| --- | --- | --- |
| Visitante | Persona sin cuenta | Registrarse con correo y contraseña (con CAPTCHA) o entrar por primera vez con Google, y verificar su correo. Su cuenta se crea con rol de alumno. |
| Administrador | Responsable de la configuración y organización académica | Cambiar el rol de los usuarios, gestionar asignaturas y grupos, asignar profesores, matricular alumnos y gestionar los pagos. |
| Profesor | Gestiona las actividades de los grupos que tiene asignados | Crear tareas, consultar y descargar entregas, hacer el seguimiento del alumnado y calificar. |
| Alumno | Matriculado en uno o varios grupos | Consultar tareas, entregar trabajos, sustituir archivos antes de la fecha límite y consultar calificaciones. |

Administrador, profesor y alumno pueden iniciar y cerrar sesión, configurar sus preferencias personales y acceder **solo** a las funcionalidades de su rol.

**Reglas de cuentas**
- La cuenta de administrador se crea **al instalar la aplicación** (no se registra).
- Toda cuenta nueva, también la creada al entrar por primera vez con Google, recibe el rol de **alumno**.
- Solo el administrador puede cambiar un rol, y solo entre **alumno** y **profesor**, sin eliminar la cuenta.

### Matriz de permisos

| Acción | Visitante | Admin | Profesor | Alumno |
| --- | :-: | :-: | :-: | :-: |
| Registrarse, verificar correo y pedir un enlace nuevo | ✔ | | | |
| Iniciar y cerrar sesión, editar perfil | | ✔ | ✔ | ✔ |
| Cambiar rol alumno ↔ profesor | | ✔ | | |
| Gestionar asignaturas y grupos | | ✔ | | |
| Asignar profesores y matricular alumnos | | ✔ | | |
| Consultar grupos | | | ✔ (asignados) | ✔ (matriculado) |
| Crear tareas | | | ✔ (sus grupos) | |
| Consultar tareas | | | ✔ (sus grupos) | ✔ (sus grupos) |
| Entregar y sustituir entregas | | | | ✔ (antes de la fecha límite) |
| Seguimiento, descarga y calificación | | | ✔ (sus grupos) | |
| Consultar sus calificaciones y descargar su propia entrega | | | | ✔ |
| Consultar importes, pagar y ver transacciones | | ✔ | | |

## 5. Requisitos funcionales (todos P1)

Cada requisito tiene criterios de aceptación. Un requisito está hecho cuando se cumplen todos sus criterios y tienen prueba.

### Módulo 1 – Gestión de usuarios y seguridad

**RF01 · Registro de usuarios.** Un visitante se registra con correo y contraseña, protegido con CAPTCHA. Toda cuenta nueva, también la creada al entrar por primera vez con Google, recibe el rol de alumno.
- [ ] El token de Cloudflare Turnstile se verifica en el backend; sin verificación válida no se crea la cuenta.
- [ ] El correo es único.
- [ ] La contraseña se guarda con Argon2id (RNF01), nunca en claro.
- [ ] La cuenta se crea con rol alumno y `email_verificado = false`.

**RF02 · Verificación de cuenta.** El correo se verifica con un enlace de un solo uso antes de permitir el acceso.
- [ ] Se envía un correo automático con el enlace.
- [ ] El token se guarda como hash, caduca a las 24 horas y queda inutilizado al usarse (`fecha_uso`) (D04).
- [ ] Se puede pedir un enlace nuevo, que anula los anteriores (D04).
- [ ] No se puede iniciar sesión con correo y contraseña sin haber verificado.

**RF03 · Inicio de sesión.** Acceso con correo y contraseña o con una cuenta de Google (OAuth 2.0 / OpenID Connect).
- [ ] Credenciales correctas y correo verificado → se emite un JWT firmado con expiración.
- [ ] Credenciales incorrectas o correo sin verificar → error y no hay sesión.
- [ ] Con Google, si la cuenta no existe se crea con rol alumno y correo verificado; si existe, se asocia (D05).

**RF04 · Cierre de sesión.**
- [ ] Limpia el estado de autenticación en el cliente y redirige a la pantalla de acceso.

**RF05 · Gestión de roles.** El administrador cambia el rol de un usuario entre alumno y profesor sin eliminar su cuenta. La cuenta de administrador se crea al instalar.
- [ ] Solo el administrador puede hacerlo.
- [ ] Solo se permiten los valores alumno y profesor.
- [ ] La cuenta conserva su identidad (mismo `id_usuario`).
- [ ] Se rechaza si tiene asignaciones o matrículas activas, o si es administrador (D09).

**RF06 · Control de acceso.** Las funcionalidades se restringen según el estado de autenticación y el rol.
- [ ] Guards de rutas en Angular por estado y por rol.
- [ ] Guards y decoradores en los endpoints de NestJS por estado y por rol.
- [ ] El backend comprueba además en cada petición que el usuario tiene acceso al grupo o la tarea que pide (RNF03).

**RF07 · Configuración del perfil.** El usuario configura idioma, zona horaria y moneda preferida.
- [ ] Idioma: es / en.
- [ ] Moneda preferida: EUR, USD o GBP.
- [ ] Los cambios se aplican en la interfaz (RF26, RF27).

### Módulo 2 – Organización académica

**RF08 · Gestión de asignaturas.** El administrador crea, modifica y elimina asignaturas.
- [ ] No se puede eliminar una asignatura con grupos (D10).

**RF09 · Gestión de grupos.** El administrador crea, modifica y elimina grupos; cada grupo pertenece a una asignatura.
- [ ] No se puede eliminar un grupo con tareas (D10).

**RF10 · Asignación de profesores.** El administrador asigna uno o varios profesores a un grupo y puede retirarlos.
- [ ] Solo se pueden asignar usuarios con rol profesor.

**RF11 · Matriculación de alumnos.** El administrador matricula alumnos en los grupos (de forma individual o seleccionándolos de una lista) y puede darlos de baja.
- [ ] Solo se pueden matricular usuarios con rol alumno.
- [ ] La baja cambia el estado de la matrícula a `baja` y conserva entregas y notas (D11).

**RF12 · Consulta de grupos.** Profesores y alumnos consultan únicamente los grupos que tienen asignados o en los que están matriculados.

### Módulo 3 – Tareas, entregas y calificaciones

**RF13 · Creación de tareas.** El profesor publica tareas en sus grupos, con título, enunciado y fecha límite.
- [ ] La fecha límite se guarda en UTC y se muestra en la zona horaria del usuario.
- [ ] Un profesor no puede crear tareas en grupos que no tiene asignados.
- [ ] La fecha límite debe ser futura (D12).

**RF14 · Consulta de tareas.** El alumnado consulta las tareas de sus grupos (pendientes y entregadas).

**RF15 · Entrega de trabajos.** El alumno entrega un archivo (PDF, imagen o ZIP, de hasta 10 MB) antes de la fecha límite.
- [ ] El backend valida tipo y tamaño (RNF03, D13); fuera de rango → error.
- [ ] Después de la fecha límite (comparada en UTC) no se acepta la entrega (D14).
- [ ] Como máximo una entrega por alumno y tarea.

**RF16 · Modificación de entregas.** El alumno sustituye el archivo entregado mientras no venza la fecha límite.

**RF17 · Seguimiento de entregas.** El profesor ve, para cada tarea, la lista del grupo con quién ha entregado y quién no.
- [ ] Vencido el plazo, quien no entregó aparece como «No entregada», sin nota (D15).

**RF18 · Descarga de trabajos.** El profesor descarga los archivos entregados por sus alumnos.
- [ ] El backend comprueba el permiso y devuelve una URL firmada de corta duración (D18).

**RF19 · Calificación de tareas.** El profesor asigna una nota numérica entre 0 y 10.
- [ ] Valores fuera de 0–10 → error de validación; hasta 2 decimales (D17).
- [ ] La nota se puede modificar; la nueva sustituye a la anterior (D17).

**RF20 · Consulta de calificaciones.** El alumnado consulta sus notas y el estado de sus tareas (D16).

### Módulo 4 – Contratación, divisas y pagos

Este módulo cubre de forma sencilla la pasarela de pago y la API externa. **No** incluye en P1 cuotas, porcentajes, planes ni caducidades.

**RF21 · Consulta de importes.** Se muestra en euros el importe del servicio que contrata el centro, con el formato del idioma activo.
- [ ] Servicio «Ampliación EduHub», precio configurable (D19).

**RF22 · Conversión de divisas.** Se consulta la API externa Frankfurter (tipos de cambio del BCE) para mostrar el importe equivalente en la moneda preferida del usuario (USD o GBP).
- [ ] La consulta se hace desde el backend.
- [ ] Los tipos de cambio se guardan en caché un día (tabla `tipo_cambio`), con respaldo si Frankfurter falla (D21).
- [ ] La conversión es informativa: el cobro es en EUR (D20).

**RF23 · Procesamiento de pagos.** El administrador paga con Stripe Checkout en modo de pruebas.

**RF24 · Registro de transacciones.** Se registra el estado de cada operación (pendiente, pagada o fallida) y se actualiza el estado de la contratación tras la confirmación del pago.
- [ ] La confirmación llega por webhook de Stripe y se verifica su firma (RNF03, D22).
- [ ] Eventos repetidos no duplican cambios (D22).
- [ ] El administrador puede consultar el estado de las transacciones.

**RF25 · Confirmación por correo.** Se envía automáticamente un correo con el resumen del pago procesado, pagado o fallido (D23).

### Transversales

**RF26 · Cambio de idioma.** La aplicación funciona en español e inglés, con cambio de idioma (Transloco).

**RF27 · Adaptación regional.** Fechas, horas, números y monedas se muestran según las preferencias del usuario (es-ES / en-US) y las fechas en su zona horaria.

## 6. Requisitos no funcionales (todos P1)

| ID | Categoría | Requisito |
| --- | --- | --- |
| RNF01 | Seguridad | Contraseñas almacenadas con Argon2id. |
| RNF02 | Seguridad | JWT con tiempo de expiración y controles de acceso en frontend y backend. El token viaja en `Authorization: Bearer <token>` mediante un interceptor HTTP de Angular y se guarda en memoria y en `sessionStorage`, nunca en almacenamiento persistente (D01, D02). |
| RNF03 | Seguridad | Solo HTTPS; validar todas las entradas en el backend; verificar en el servidor el CAPTCHA y la firma de los webhooks de Stripe; comprobar en cada petición el acceso al grupo o la tarea; validar tipo y tamaño de los archivos; claves de servicios externos solo en el backend. |
| RNF04 | Usabilidad | Diseño responsive para ordenador, tableta y móvil (Tailwind CSS). |
| RNF05 | Usabilidad | Navegación organizada según el rol del usuario. |
| RNF06 | Internacionalización | Interfaz en español e inglés; fechas, horas y monedas adaptadas. |
| RNF07 | Compatibilidad | Versiones actuales de Chrome, Firefox, Edge y Safari, en escritorio y móvil. |
| RNF08 | Arquitectura | Frontend en Angular, backend en NestJS, base de datos PostgreSQL. |
| RNF09 | Arquitectura | Comunicación frontend–backend mediante API REST. |
| RNF10 | Despliegue | Portabilidad: varias infraestructuras con una misma base de código. |
| RNF11 | Despliegue | Reproducibilidad: pasos documentados para instalar y configurar en un VPS. |
| RNF12 | Mantenimiento | Control de versiones, estructura modular y buenas prácticas. |
| RNF13 | Calidad | Pruebas unitarias y de integración. |
| RNF14 | Sostenibilidad | Medidas de optimización relacionadas con los ODS 9, 12 y 13. |
| RNF15 | Rendimiento | Rutas de Angular con carga diferida, compresión en Nginx, índices en las consultas frecuentes y caché de un día de los tipos de cambio. |
| RNF16 | Escalabilidad | Backend sin estado de sesión (JWT) y almacenamiento de archivos intercambiable entre disco local y S3, para ejecutar varias instancias (1 a 3 en PaaS). |
| RNF17 | Privacidad | Cumplir RGPD y LOPDGDD: solo los datos personales necesarios, solo datos ficticios en desarrollo y pruebas, y tener en cuenta que parte del alumnado puede ser menor. |

### Sostenibilidad (detalle de RNF14)
- Carga diferida de rutas, imágenes optimizadas y compresión en Nginx, Apache o CloudFront según el despliegue (ODS 12).
- Caché diaria de tipos de cambio y consultas con índices (ODS 12 y 13).
- Si se implementa la IA opcional: solo bajo demanda y con respuestas de longitud limitada (ODS 13).
- Imágenes de contenedor ligeras e instancias dimensionadas a la carga real (ODS 9 y 13).

## 7. Arquitectura

Cliente-servidor en tres capas: interfaz (Angular), lógica de negocio (NestJS) y datos (PostgreSQL).

| Componente | Tecnología | Función |
| --- | --- | --- |
| Frontend | Angular, TypeScript, Tailwind CSS, Transloco | Interfaz, navegación según rol y traducción es/en |
| Backend | Node.js, NestJS, Passport (JWT y Google OAuth), argon2, class-validator, Prisma ORM | API REST, autenticación y lógica de negocio |
| Base de datos | PostgreSQL | Datos de la plataforma |
| Archivos | Disco local o Amazon S3 | Archivos de las entregas |
| Correo | Nodemailer con un proveedor SMTP (Mailpit en desarrollo) | Correos automáticos |
| Calidad y despliegue | Git y GitHub, GitHub Actions, Jest, Docker, Nginx | Control de versiones, pruebas, CI y despliegue |

**Frontend.** Rutas agrupadas por área (acceso, administración, profesorado, alumnado y perfil) y cargadas de forma diferida. Guards por estado y rol. Interceptor HTTP que añade el JWT.

**Backend.** Controladores (reciben la petición y validan la entrada) → servicios (lógica de negocio y permisos) → Prisma (acceso a datos). Módulos de NestJS:

| Módulo NestJS | Responsabilidad | Módulo funcional |
| --- | --- | --- |
| Autenticación | Registro con CAPTCHA, verificación de correo, login con contraseña o Google, emisión de JWT | M1 |
| Usuarios | Perfil, preferencias y cambio de rol | M1 |
| Organización académica | Asignaturas, grupos, asignación de profesorado y matrículas | M2 |
| Tareas y entregas | Tareas, archivos entregados y calificaciones | M3 |
| Pagos | Stripe Checkout y webhook de confirmación | M4 |
| Divisas | Consulta a Frankfurter con caché diaria | M4 |
| Correo | Envío de correos automáticos | Transversal |
| Almacenamiento | Archivos en disco local o S3 | Transversal |

**Servicios externos:** Google Identity (OAuth 2.0 / OIDC), Cloudflare Turnstile, Stripe Checkout (modo pruebas), Frankfurter, servidor SMTP. Todas las llamadas desde el backend.

**Configuración:** todo por variables de entorno, para que la misma base de código funcione en los cinco despliegues.

**Un solo origen.** En todos los despliegues, el frontend y la API se sirven desde el mismo dominio y la API cuelga de `/api`. El frontend llama siempre a rutas relativas (`/api/...`). Así no hace falta CORS para la API y el mismo build de Angular vale para todos los entornos. Lo que cambia entre entornos y necesita el frontend (la clave pública de Turnstile y el modo demo) lo pide al arrancar con `GET /api/config/publica`.

**Archivos.** Con `STORAGE_DRIVER=s3`, el navegador sube y descarga los archivos directamente de S3 con URLs firmadas que da el backend tras comprobar el permiso: los archivos nunca pasan por el backend. Con `STORAGE_DRIVER=local`, las mismas URLs apuntan al backend. El frontend funciona igual en los dos casos (D13, D18).

### Despliegues (todos P1, en este orden)

| # | Despliegue | Frontend | Backend | Base de datos | Archivos | Aporta |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | VPS con Docker Compose y Nginx (AWS EC2, Debian 12) | Nginx en contenedor | NestJS en contenedor | PostgreSQL en contenedor con volumen | Volumen | Base: imágenes, docker-compose y manual. IaaS. **Despliegue principal.** |
| 1b | Variante del 1: Nginx instalado en el sistema | Nginx del sistema (`root`) | NestJS en contenedor, publicado solo en `127.0.0.1:3000` | PostgreSQL en contenedor con volumen | Volumen | Nginx configurado directamente en el VPS Linux como proxy inverso |
| 2 | VPS con Apache y Passenger | Apache (DocumentRoot) | Node.js con Passenger en `/api` | PostgreSQL en el VPS | Disco local | Servidor web clásico, sin contenedores |
| 3 | Híbrido | S3 + CloudFront | NestJS en contenedor (servidor local, expuesto por HTTPS) | PostgreSQL en contenedor (local) | S3 | Local + nube |
| 4 | PaaS con CI/CD | S3 + CloudFront | Contenedor en Elastic Beanstalk (1–3 instancias) | RDS PostgreSQL | S3 | Autoescalado y despliegue automático con GitHub Actions |
| 5 | Serverless | S3 + CloudFront | NestJS en Lambda + API Gateway (HTTP API) | Aurora Serverless v2 con réplica en otra zona | S3 | Alta disponibilidad, pago por uso y estimación de costes (p. ej. 1, 10 y 50 centros) |

Detalles obligatorios:
- **Despliegue 1:** Nginx sirve el build de Angular, redirige las rutas internas a `index.html` y hace de proxy inverso de `/api` hacia NestJS en el puerto 3000. Red interna entre servicios, dependencias definidas, volumen persistente para PostgreSQL y otro para los archivos, solo puertos 80/443 expuestos, HTTPS (Let's Encrypt), necesario para Google y el webhook de Stripe. `client_max_body_size 11m` (Nginx rechaza por defecto los cuerpos de más de 1 MB). Se levanta con `docker compose -f docker-compose.prod.yml --profile nginx-contenedor up -d`.
- **Despliegue 1b:** sobre la misma instancia EC2, Nginx instalado con `apt` sirve el build de Angular desde su `root` (DocumentRoot), redirige las rutas internas a `index.html` y hace de proxy inverso de `/api` hacia `127.0.0.1:3000`, con HTTPS y `client_max_body_size 11m`. Cubre literalmente el requisito «Nginx en un VPS Linux como proxy inverso hacia una API Node.js en el puerto 3000». Se documenta en el mismo manual. Las variantes 1 y 1b **no pueden estar activas a la vez** (las dos usan los puertos 80 y 443): para la 1b se levanta el compose sin el perfil `nginx-contenedor` y con `docker-compose.1b.yml`, que publica el backend solo en `127.0.0.1:3000`.
- **Despliegue 2:** Apache sirve Angular desde el DocumentRoot, publica la API Node.js en `/api` con Passenger y redirige las rutas del frontend a `index.html` para evitar 404 (las peticiones a `/api` quedan fuera de esa redirección). HTTPS con Let's Encrypt. `LimitRequestBody` de al menos 11 MB. Si Passenger entrega las rutas sin el prefijo `/api`, se ajusta con `API_PREFIX` vacío.
- **Despliegues 3, 4 y 5 (CloudFront):** una distribución con dos comportamientos:
  - Por defecto → bucket S3 del frontend (privado, con Origin Access Control). Una CloudFront Function reescribe a `/index.html` las rutas sin extensión. **No** se usan páginas de error personalizadas para 403/404, porque se aplicarían también a la API y romperían sus respuestas de error.
  - `/api/*` → origen del backend, sin caché (`CachingDisabled`), con todos los métodos HTTP y la política de reenvío `AllViewerExceptHostHeader` (pasa `Authorization`, las cookies, la query string y el cuerpo, pero no la cabecera `Host`, con la que API Gateway rechazaría la petición). Protocolo hacia el origen: solo HTTPS.
- **Despliegue 3:** el servidor local publica el backend por HTTPS en un dominio propio (DNS dinámico, puerto 443 abierto y Let's Encrypt), que es el origen de `/api/*` en CloudFront. Sin HTTPS no funcionan ni el navegador (contenido mixto) ni Google ni el webhook de Stripe.
- **Despliegue 4:** GitHub Actions ejecuta las pruebas, aplica las migraciones (`prisma migrate deploy`) y despliega al integrar en la rama principal. Autoescalado de 1 a 3 instancias detrás del balanceador, con comprobación de salud en `GET /api/salud`. El balanceador escucha por HTTPS con un certificado de AWS Certificate Manager para un subdominio propio, y CloudFront se conecta a él por HTTPS.
- **Despliegue 5:**
  - Alta disponibilidad: Lambda en al menos dos subredes de zonas de disponibilidad distintas; Aurora Serverless v2 con una instancia de escritura y una réplica de lectura en otra zona, para la conmutación automática.
  - Salida a internet: la Lambda está en una VPC (para llegar a Aurora) y necesita una NAT Gateway para llamar a Google, Stripe, Turnstile, Frankfurter y el SMTP. S3 se alcanza con un endpoint de puerta de enlace de VPC (gratuito). La NAT Gateway tiene coste por hora y entra en la estimación.
  - API Gateway HTTP API con el stage `$default`, para que la ruta llegue con `/api` sin prefijos añadidos.
  - Prisma con el binario para Lambda (`binaryTargets`) y `connection_limit=1` por instancia de Lambda.
  - Los archivos nunca pasan por Lambda (límite de 6 MB por petición y respuesta): se suben y descargan con URLs firmadas de S3.
  - El webhook de Stripe necesita el cuerpo sin procesar también a través del adaptador de Lambda: se prueba antes de dar el despliegue por bueno.

**Dominio.** HTTPS con Let's Encrypt y los certificados de AWS Certificate Manager necesitan un dominio propio (unos 10 € al año) con un subdominio por entorno, p. ej. `vps.<dominio>`, `apache.<dominio>`, `local.<dominio>`, `api-eb.<dominio>`. Los despliegues con CloudFront pueden usar su dominio `*.cloudfront.net`, que ya tiene HTTPS.

**Correo en AWS.** EC2 bloquea por defecto el puerto 25: el SMTP del proveedor se usa por el puerto 587.

**Configuración de servicios externos en cada despliegue.** Cada entorno tiene su dominio, así que en cada uno hay que:
- Añadir la URL de callback (`https://<dominio>/api/auth/google/callback`) y el origen en la consola de Google.
- Crear el endpoint del webhook (`https://<dominio>/api/pagos/webhook`) en Stripe y poner su secreto en `STRIPE_WEBHOOK_SECRET`.
- Añadir el dominio a la lista de dominios del widget de Turnstile.
- Poner `FRONTEND_URL` con el dominio del entorno.
- Con S3: bucket privado, con CORS que permita `PUT` y `GET` desde el dominio del entorno.

**Valoración de infraestructuras:** con datos reales de los cinco despliegues (coste, rendimiento y esfuerzo), comparar la nube pública con el despliegue local y un VPS en OVH según requisitos legales (RGPD, datos de menores, ubicación en la UE), seguridad y confidencialidad, coste de computación y transferencia, requisitos tecnológicos e integración con otras infraestructuras.

## 8. Modelo de datos

Según el diagrama entidad-relación (figura 3 del documento de análisis). `•` = obligatorio.

| Entidad | Atributos | Notas |
| --- | --- | --- |
| ROL | • id_rol serial PK · • nombre varchar UNIQUE · descripcion varchar | administrador, profesor, alumno |
| USUARIO | • id_usuario uuid PK · • id_rol FK · • nombre · • apellidos · • email UNIQUE · password_hash (NULL si solo Google) · google_id (UNIQUE, NULL) · • email_verificado boolean · • idioma (es/en) · • zona_horaria · • moneda_preferida char(3) (EUR/USD/GBP) · • estado · • fecha_registro timestamptz | Rol 1:N Usuario |
| TOKEN_VERIFICACION | • id_token uuid PK · • id_usuario FK · • token_hash UNIQUE · • fecha_expiracion · fecha_uso | Enlace de un solo uso |
| ASIGNATURA | • id_asignatura serial PK · • nombre · descripcion text · creditos int | 1:N Grupo |
| GRUPO | • id_grupo serial PK · • id_asignatura FK · • nombre · curso · periodo | |
| PROFESOR_GRUPO | • id_profesor uuid PK FK · • id_grupo PK FK · • fecha_asignacion | N:M profesor–grupo |
| MATRICULA | • id_alumno uuid PK FK · • id_grupo PK FK · • fecha_matricula · • estado (activa/baja) | N:M alumno–grupo |
| TAREA | • id_tarea serial PK · • id_grupo FK · • id_profesor FK · • titulo · • enunciado text · • fecha_publicacion · • fecha_limite timestamptz (UTC) | Grupo 1:N Tarea |
| ENTREGA | • id_entrega serial PK · • id_tarea FK · • id_alumno FK · • nombre_archivo · • ruta_archivo (clave del archivo en disco o S3, D13) · • tipo_mime (PDF/imagen/ZIP) · • tamano_bytes (≤ 10 MB) · • fecha_entrega · UNIQUE (id_tarea, id_alumno) | Una por alumno y tarea |
| CALIFICACION | • id_calificacion serial PK · • id_entrega FK UNIQUE · • nota numeric(4,2) (0–10) · • fecha_calificacion | Entrega 1:0..1 Calificación |
| CONTRATACION | • id_contratacion serial PK · • id_administrador uuid FK · • servicio · • importe_eur numeric(10,2) · • estado (pendiente/activa) · • fecha_creacion | El admin contrata |
| TRANSACCION | • id_transaccion serial PK · • id_contratacion FK · • stripe_session_id UNIQUE · • importe numeric(10,2) · • moneda char(3) · • estado (pendiente/pagada/fallida) · • fecha_creacion · fecha_pago | Contratación 1:N Transacción |
| TIPO_CAMBIO | • moneda char(3) PK · • fecha date PK · • tasa_desde_eur numeric(12,6) | Caché diaria de Frankfurter; `fecha` es el día UTC de la consulta (D21) |

Todas las fechas se guardan en UTC (`timestamptz`).

## 9. Ampliaciones (fuera del P1)

**P2 – Ampliaciones previstas**
- Usuarios y seguridad: recuperación de contraseña por correo, refresh tokens con rotación, invalidación explícita de JWT en servidor (lista negra / Redis), búsqueda y filtrado avanzado de usuarios, activación y desactivación manual de cuentas.
- Organización: cursos escolares, niveles y periodos lectivos, configuración global del centro, matriculación masiva con buscador en tiempo real, historial académico al cambiar de rol, paneles de inicio con resumen por rol.
- Tareas y entregas: entregas fuera de plazo autorizadas, adjuntos en el enunciado, estados detallados de entrega, comentarios de retroalimentación, historial de rectificación de notas, media por asignatura, calendario con festivos (API Nager.Date).
- Evaluación: exámenes online con corrección automática y horarios de grupos.
- Pagos, planes y capacidad: planes escalonados, cuotas de almacenamiento con avisos (p. ej. al 80 %), bloqueo por cuota, caducidad y renovación por curso, historial detallado de transacciones.
- Correos y avisos: al publicar tarea o nota, recordatorio 24 h antes del vencimiento, notificaciones en la aplicación, correos en el idioma del destinatario.
- Calidad: pruebas E2E con Playwright, OpenAPI (Swagger), accesibilidad y Lighthouse.

**P3 – Ampliaciones futuras:** varios centros con separación de datos, autoestudio, biblioteca digital y multimedia, acceso de familias, comunidad y votaciones, suscripciones recurrentes, gestión económica y de personal.

**Opcional final – IA**
- Generador de actividades: el profesor genera un borrador (enunciado, preguntas y solución) a partir de tema, nivel e idioma; lo revisa, lo edita y lo publica como tarea de M3.
- Asistente de dudas para el alumnado por asignatura, con historial y límite mensual de consultas.
- Llamadas al proveedor solo desde el backend; la clave nunca llega al navegador y no se envían datos personales del alumnado.
- **La IA no interviene en la calificación** (el Reglamento europeo de IA considera de alto riesgo los sistemas que evalúan resultados de aprendizaje).

## 10. Trazabilidad de los requisitos mínimos

| Requisito mínimo | Dónde se cubre |
| --- | --- |
| Login | RF03 |
| Perfiles con opciones diferentes | Apartado 4, RF06, RNF05 |
| Conexión con base de datos | RNF08, apartado 8 (PostgreSQL + Prisma) |
| Front en Angular | RNF08 |
| Back con un framework | RNF08 (NestJS) |
| CAPTCHA en el registro | RF01 |
| Login con sistemas externos | RF03 (Google) |
| Pasarela de pago | RF23, RF24 |
| Emails automatizados | RF02, RF25 |
| API REST consumida por el front | RNF09 |
| Internacionalización (2 idiomas, fechas, monedas, zona horaria) | RF26, RF27, RNF06 |
| Contraseñas cifradas con un sistema seguro | RNF01 |
| Verificación del registro por correo | RF02 |
| API externa para enriquecer los datos | RF22 |
| Documentación de análisis y diseño | Apartado 3 |
| Realización de pruebas | RNF13 |
| Manual de usuario | Apartado 3 |
| Despliegue en un servidor | Apartado 7, despliegue 1 |
| Investigación de IAs | Apartado 3 |
| Sostenibilidad (ODS 9, 12 y 13) | RNF14 |
| Registro y login con token en el cliente | RNF02 |
| Control de acceso a rutas y funciones | RF06 |
| Manual técnico de despliegue reproducible en otro VPS | RNF11 |
| Valoración nube frente a local u OVH | Apartado 7 |
| Despliegue híbrido (local + S3, CloudFront) | Apartado 7, despliegue 3 |
| Despliegue en nube pública con máquinas virtuales | Apartado 7, despliegue 1 (EC2) |
| Despliegue PaaS con escalado dinámico y CI/CD | Apartado 7, despliegue 4 |
| Despliegue serverless con estimación de costes | Apartado 7, despliegue 5 |
| Despliegue en VPS con Docker Compose | Apartado 7, despliegue 1 |
| Apache con Passenger, /api e index.html | Apartado 7, despliegue 2 |
| Nginx como proxy inverso al puerto 3000 y /api | Apartado 7, despliegues 1 y 1b |
| Diseño web responsive | RNF04 |
| Framework de diseño | RNF04 (Tailwind CSS) |

## 11. Decisiones y reglas de negocio

Decisiones tomadas para cerrar los puntos que la propuesta y el análisis dejaban abiertos. Todas respetan el alcance P1. Cambiar una decisión obliga a actualizar este apartado y el registro de cambios de `plan.md`.

### Sesión y seguridad

**D01 · Duración y almacenamiento del token.**
- El JWT de acceso caduca a las **2 horas** (`JWT_EXPIRES_IN=2h`) y lleva el id de usuario (`sub`) y el rol.
- En el cliente se guarda en memoria y en `sessionStorage` (estado de la sesión del navegador: se borra al cerrar la pestaña). **Nunca** en `localStorage` ni en cookies persistentes. Así, recargar la página no cierra la sesión.
- Al recibir un 401, el interceptor limpia la sesión y lleva a la pantalla de acceso con el aviso «sesión caducada».
- En P1 no hay refresh tokens (son P2): al caducar, se vuelve a iniciar sesión.

**D02 · Revocación en P1.** No hay lista negra de tokens (P2). En cada petición autenticada, el backend carga el usuario de la base de datos y aplica su rol y estado **actuales**, no los del token. Así, un cambio de rol se aplica al momento. El cierre de sesión borra el token en el cliente.

**D03 · Contraseñas.** Mínimo 8 caracteres, con al menos una letra y un número. Se guardan con Argon2id.

**D04 · Verificación de correo.**
- El enlace vale **24 horas** y solo una vez.
- Se puede pedir un enlace nuevo; al hacerlo, los anteriores sin usar quedan anulados.
- La respuesta es siempre la misma, exista o no el correo, para no revelar qué cuentas existen.

**D05 · Inicio de sesión con Google.**
- Solo se acepta si Google indica que el correo está verificado (`email_verified`).
- Si no existe ninguna cuenta con ese correo, se crea con rol alumno, `google_id` y `email_verificado = true`, sin enviar enlace.
- Si ya existe una cuenta verificada con ese correo, se le asocia el `google_id`.
- Si existe pero **no** estaba verificada, se le asocia el `google_id`, queda verificada y se **borran su contraseña y sus enlaces de verificación pendientes**. Así, alguien que hubiera registrado ese correo sin ser su dueño no puede entrar con la contraseña que puso.
- El parámetro `state` de OAuth se guarda en una cookie firmada, `HttpOnly`, `Secure`, `SameSite=Lax` y de 10 minutos, no en una sesión del servidor (el backend no tiene sesiones).
- Tras el login, el backend redirige al frontend con el token en el fragmento de la URL (`#token=…`), que no se envía a ningún servidor. El frontend lo guarda y borra el fragmento al momento con `history.replaceState`.

**D06 · Cuenta de administrador.** Se crea en el seed de la instalación con `ADMIN_EMAIL` y `ADMIN_PASSWORD`, ya verificada. Su rol no se puede cambiar.

**D07 · Estado del usuario.** `estado` vale `activo` o `inactivo`. En P1 todas las cuentas están activas; la desactivación manual es P2. Una cuenta `inactivo` no puede iniciar sesión.

**D08 · Preferencias iniciales.** Al crear la cuenta: idioma del navegador si es es o en (si no, es); zona horaria del navegador (si no se puede leer, `Europe/Madrid`); moneda EUR.

### Organización académica

**D09 · Cambio de rol.** El admin no puede cambiar su propio rol ni el de otro administrador. Si el usuario tiene asignaciones de profesor o matrículas activas, el cambio se rechaza (409) hasta que el admin las retire. Así no se pierde información (conservar el historial completo al cambiar de rol es P2).

**D10 · Borrado.** No se puede borrar una asignatura con grupos ni un grupo con tareas (409). Al borrar un grupo sin tareas se borran sus asignaciones y matrículas.

**D11 · Matrículas.** Dar de baja cambia la matrícula a `baja`; el alumno deja de ver el grupo y sus tareas, pero sus entregas y notas se conservan. Volver a matricularlo la pone de nuevo en `activa`.

### Tareas, entregas y calificaciones

**D12 · Tareas.** La fecha límite debe ser posterior al momento de crearla. Todos los profesores asignados a un grupo ven y califican todas sus tareas. En P1 las tareas se crean y se consultan; editarlas o borrarlas no forma parte del P1.

**D13 · Archivos permitidos y subida.** PDF (`application/pdf`), imagen JPEG, PNG o WebP y ZIP (`application/zip`), hasta 10 MB. La subida sigue estos pasos, iguales en todos los despliegues:
0. El frontend comprueba tipo y tamaño antes de empezar, para avisar sin esperar al servidor.
1. El alumno pide permiso para subir (`POST /tareas/:id/entrega/subida`) con nombre, tipo y tamaño. El backend comprueba matrícula, plazo, tipo y tamaño, y devuelve una URL firmada que caduca a los **5 minutos** para una clave temporal `pendientes/<uuid>`. Con S3 es una URL `PUT` de S3 firmada con ese tipo; con disco local, una URL del propio backend con un token firmado.
2. El navegador sube el archivo a esa URL.
3. El navegador confirma (`PUT /tareas/:id/entrega`). El backend comprueba que el archivo existe, su tamaño real (una URL `PUT` de S3 no puede limitar el tamaño, así que el límite de 10 MB se garantiza aquí) y su firma (los primeros bytes). Si no es válido, lo borra y responde 400. Si es válido, lo mueve a su clave definitiva, crea o sustituye la entrega y borra el archivo anterior.

La clave definitiva la genera el backend (`entregas/<idTarea>/<idAlumno>/<uuid>.<ext>`), nunca con el nombre que envía el usuario; el nombre original solo se guarda en `nombre_archivo`. Los archivos de `pendientes/` que nadie confirma se borran a las 24 horas: con S3, con una regla de ciclo de vida del bucket; con disco local, con una limpieza diaria del backend.

**D14 · Plazo.** El plazo se comprueba con la hora del servidor (UTC) al pedir la subida: si es posterior a `fecha_limite`, 409. La confirmación se acepta aunque llegue después de la fecha límite si la URL se pidió en plazo y no ha caducado (como mucho 5 minutos). `fecha_entrega` es el momento de la confirmación.

**D15 · Alumno que no entrega.** No se cambia el modelo: la calificación cuelga de la entrega. Si vence el plazo sin entrega, la tarea aparece como **«No entregada»** para el profesor y para el alumno, sin nota. Las entregas fuera de plazo autorizadas son P2.

**D16 · Estados de una tarea para el alumno:** `pendiente` (sin entrega y en plazo), `entregada` (con entrega, sin nota), `calificada` (con nota) y `no_entregada` (sin entrega y plazo vencido).

**D17 · Calificaciones.** Nota de 0 a 10 con hasta 2 decimales. Se puede calificar después de la fecha límite y modificar la nota; la nueva sustituye a la anterior (el historial de rectificaciones es P2).

**D18 · Descarga.** El frontend pide la descarga al backend (`GET /entregas/:id/descarga`), que comprueba el permiso (el profesor, las de sus grupos; el alumno, las suyas) y devuelve una URL firmada que caduca a los **5 minutos**, con el nombre original del archivo en la cabecera `Content-Disposition: attachment` (codificado con `filename*=UTF-8''…` para tildes y eñes). Con S3 es una URL de S3 (el bucket es privado); con disco local, una URL del backend con token firmado. Así el archivo nunca pasa por Lambda.

### Contratación, divisas y pagos

**D19 · Servicio contratado.** Hay un único servicio, **«Ampliación EduHub»**, de pago único. Su precio en euros se configura con `PRECIO_SERVICIO_EUR` (valor de pruebas: `99.00`). Al pagarse, la contratación pasa a `activa`. En P1 no desbloquea ninguna funcionalidad ni caduca (planes, cuotas y caducidad son P2). Con una contratación activa no se puede volver a pagar (409).

**D20 · Moneda de cobro.** Stripe cobra siempre en **EUR**. La conversión a USD o GBP solo es informativa. Si la moneda preferida es EUR, no se muestra conversión.

**D21 · Caché de divisas.** Si no hay tipos en `tipo_cambio` con `fecha` igual al día UTC actual, se consulta Frankfurter (`GET {FRANKFURTER_URL}/latest?symbols=USD,GBP`) y se guardan con `fecha` = **día UTC de la consulta**, con un `upsert` (si llegan dos peticiones a la vez no falla). No se usa la fecha que devuelve Frankfurter, que en fin de semana es la del último día laborable y haría consultar en cada petición. El resto del día se usa la caché. Si Frankfurter falla, se usa el último tipo guardado indicando su fecha; si no hay ninguno, se muestra solo el importe en euros.

**D22 · Checkout y webhook de Stripe.**
- `POST /pagos/checkout` reutiliza la contratación `pendiente` si existe (o la crea), hace caducar en Stripe las sesiones anteriores de esa contratación que sigan abiertas (para que no se pueda pagar dos veces), crea una sesión de Checkout en EUR con caducidad de **30 minutos** (`expires_at`, el mínimo de Stripe) y registra la transacción `pendiente`.
- `success_url`: `{FRONTEND_URL}/admin/pagos/resultado?session_id={CHECKOUT_SESSION_ID}` (Stripe sustituye la variable). `cancel_url`: `{FRONTEND_URL}/admin/pagos/resultado?cancelado=1`.
- El webhook verifica la firma con `STRIPE_WEBHOOK_SECRET` usando el cuerpo sin procesar de la petición.
- `checkout.session.completed` con `payment_status = paid` → transacción `pagada`, `fecha_pago` y contratación `activa`.
- `checkout.session.expired` o `checkout.session.async_payment_failed` → transacción `fallida`.
- Un evento repetido sobre una transacción ya `pagada` o `fallida` se ignora (idempotencia).

**D23 · Correo de pago.** Se envía al administrador cuando la transacción pasa a `pagada` o a `fallida`, con servicio, importe, moneda, estado y fecha, en su idioma.

### Interfaz

**D24 · Enlaces del prototipo.** El enlace «¿Has olvidado la contraseña?» **no aparece** en P1 (la recuperación es P2). Los botones «Demo: Alumno / Profesor / Admin» solo aparecen si `DEMO_MODE=true`, que nunca se activa en producción.

**D25 · Idioma y formato.** `es` usa el formato `es-ES` y `en` usa `en-US`. Los errores de la API llevan un código (`code`) que el frontend traduce; el backend no devuelve textos para mostrar.

## 12. API REST

Prefijo: `/api` (configurable con `API_PREFIX`). Formato JSON salvo las dos rutas de almacenamiento local, que reciben y devuelven el archivo tal cual. Fechas en ISO 8601 UTC. Todas las rutas requieren JWT salvo las marcadas como públicas.

**Formato de error**

```json
{ "statusCode": 409, "code": "PLAZO_VENCIDO", "message": "Deadline has passed" }
```

`message` es solo para depurar. El frontend muestra el texto traducido de `code`.

**Códigos comunes:** 400 `VALIDACION` (DTO no válido) · 401 `NO_AUTENTICADO` · 403 `SIN_PERMISO` · 404 `NO_ENCONTRADO`.

### Autenticación (M1)

| Método | Ruta | Acceso | Entrada | Respuesta | Errores propios | RF |
| --- | --- | --- | --- | --- | --- | --- |
| POST | `/auth/registro` | Pública | `email, password, nombre, apellidos, idioma, zonaHoraria, captchaToken` | 201 | 400 `CAPTCHA_INVALIDO`, 409 `EMAIL_EN_USO` | RF01 |
| POST | `/auth/verificar` | Pública | `token` | 200 | 400 `TOKEN_INVALIDO` | RF02 |
| POST | `/auth/reenviar-verificacion` | Pública | `email` | 202 (siempre) | — | RF02 |
| POST | `/auth/login` | Pública | `email, password` | 200 `{ accessToken, expiresIn, usuario }` | 401 `CREDENCIALES_INVALIDAS`, 403 `EMAIL_NO_VERIFICADO`, 403 `CUENTA_INACTIVA` | RF03 |
| GET | `/auth/google` | Pública | — | 302 a Google | — | RF03 |
| GET | `/auth/google/callback` | Pública | — | 302 a `{FRONTEND_URL}/acceso/google#token=…` | 302 con `#error=GOOGLE_NO_VERIFICADO` | RF01, RF03 |

El cierre de sesión (RF04) es solo del cliente (D01, D02).

### Sistema y almacenamiento

| Método | Ruta | Acceso | Entrada | Respuesta | Errores propios | RF |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/config/publica` | Pública | — | `ConfigPublicaDto` | — | RF01 |
| GET | `/salud` | Pública | — | `{ ok: true }` si la API y la base de datos responden | 503 `SIN_SERVICIO` | — |
| PUT | `/almacenamiento/subidas/:token` | Token firmado (solo `STORAGE_DRIVER=local`) | Archivo como cuerpo (máx. 10 MB) | 204 | 400 `SUBIDA_CADUCADA`, 413 `ARCHIVO_DEMASIADO_GRANDE` | RF15 |
| GET | `/almacenamiento/descargas/:token` | Token firmado (solo `STORAGE_DRIVER=local`) | — | Archivo con su nombre original | 400 `DESCARGA_CADUCADA` | RF18 |

Las dos rutas de almacenamiento no llevan JWT: su permiso es el token firmado, que el backend solo entrega tras comprobar el acceso (D13, D18).

### Usuarios (M1)

| Método | Ruta | Acceso | Entrada | Respuesta | Errores propios | RF |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/usuarios/yo` | Cualquiera | — | Perfil y preferencias | — | RF07 |
| PATCH | `/usuarios/yo` | Cualquiera | `idioma?, zonaHoraria?, monedaPreferida?` | Perfil actualizado | 400 `ZONA_HORARIA_INVALIDA` | RF07 |
| GET | `/usuarios?rol=` | Admin | `rol` opcional (`alumno`, `profesor`) | Lista de usuarios | — | RF05, RF10, RF11 |
| PATCH | `/usuarios/:id/rol` | Admin | `rol` (`alumno`, `profesor`) | Usuario actualizado | 403 `ROL_NO_MODIFICABLE`, 409 `ROL_CON_ASIGNACIONES` | RF05 |

### Organización académica (M2)

| Método | Ruta | Acceso | Entrada | Respuesta | Errores propios | RF |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/asignaturas` | Admin | — | Lista | — | RF08 |
| POST | `/asignaturas` | Admin | `nombre, descripcion?, creditos?` | 201 | — | RF08 |
| PATCH | `/asignaturas/:id` | Admin | Campos a cambiar | 200 | — | RF08 |
| DELETE | `/asignaturas/:id` | Admin | — | 204 | 409 `ASIGNATURA_CON_GRUPOS` | RF08 |
| GET | `/grupos` | Cualquiera | — | Admin: todos · Profesor: asignados · Alumno: matrícula activa | — | RF09, RF12 |
| GET | `/grupos/:id` | Admin o con acceso al grupo | — | Grupo con su asignatura | — | RF12 |
| POST | `/grupos` | Admin | `idAsignatura, nombre, curso?, periodo?` | 201 | — | RF09 |
| PATCH | `/grupos/:id` | Admin | Campos a cambiar | 200 | — | RF09 |
| DELETE | `/grupos/:id` | Admin | — | 204 | 409 `GRUPO_CON_TAREAS` | RF09 |
| GET | `/grupos/:id/profesores` | Admin | — | Lista | — | RF10 |
| POST | `/grupos/:id/profesores` | Admin | `idsProfesor[]` | 201 | 400 `NO_ES_PROFESOR` | RF10 |
| DELETE | `/grupos/:id/profesores/:idProfesor` | Admin | — | 204 | — | RF10 |
| GET | `/grupos/:id/alumnos` | Admin o profesor del grupo | — | Alumnos con matrícula activa | — | RF11, RF17 |
| POST | `/grupos/:id/matriculas` | Admin | `idsAlumno[]` | 201 | 400 `NO_ES_ALUMNO` | RF11 |
| DELETE | `/grupos/:id/matriculas/:idAlumno` | Admin | — | 204 (pasa a `baja`) | — | RF11 |

### Tareas, entregas y calificaciones (M3)

| Método | Ruta | Acceso | Entrada | Respuesta | Errores propios | RF |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/grupos/:id/tareas` | Profesor del grupo o alumno matriculado | — | Tareas; para el alumno, con su estado (D16) y nota | — | RF14 |
| POST | `/grupos/:id/tareas` | Profesor del grupo | `titulo, enunciado, fechaLimite` | 201 | 400 `FECHA_LIMITE_PASADA` | RF13 |
| GET | `/tareas/mias` | Alumno | `estado?` | Todas sus tareas con estado y nota | — | RF14, RF20 |
| GET | `/tareas/:id` | Profesor del grupo o alumno matriculado | — | Detalle; para el alumno, con su entrega | — | RF14 |
| POST | `/tareas/:id/entrega/subida` | Alumno matriculado | `nombreArchivo, tipoMime, tamanoBytes` | URL firmada (D13) | 400 `TIPO_NO_PERMITIDO`, 413 `ARCHIVO_DEMASIADO_GRANDE`, 409 `PLAZO_VENCIDO` | RF15, RF16 |
| PUT | `/tareas/:id/entrega` | Alumno matriculado | `clave` (la devuelta al pedir la subida) | 201 la primera vez, 200 al sustituir | 400 `ARCHIVO_NO_VALIDO`, 400 `SUBIDA_CADUCADA`, 409 `PLAZO_VENCIDO` | RF15, RF16 |
| GET | `/tareas/:id/entregas` | Profesor del grupo | — | Alumnos del grupo con entregado/no entregado, fecha y nota | — | RF17 |
| GET | `/entregas/:id/descarga` | Profesor del grupo o alumno autor | — | URL firmada (D18) | — | RF18 |
| PUT | `/entregas/:id/calificacion` | Profesor del grupo | `nota` | 200 | 400 `NOTA_FUERA_DE_RANGO` | RF19 |

### Contratación, divisas y pagos (M4)

| Método | Ruta | Acceso | Entrada | Respuesta | Errores propios | RF |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/contratacion` | Admin | — | `{ servicio, importeEur, estado, equivalencia? { moneda, importe, tasa, fechaTasa } }` | — | RF21, RF22 |
| GET | `/divisas/tasas` | Cualquiera | — | `{ fecha, tasas: { USD, GBP } }` | 503 `DIVISAS_NO_DISPONIBLES` | RF22 |
| POST | `/pagos/checkout` | Admin | — | `{ url }` de Stripe Checkout | 409 `YA_CONTRATADO` | RF23 |
| POST | `/pagos/webhook` | Pública (firma de Stripe) | Evento de Stripe | 200 | 400 `FIRMA_INVALIDA` | RF24, RF25 |
| GET | `/pagos/transacciones` | Admin | — | Lista de transacciones con estado | — | RF24 |

Tras el pago, Stripe vuelve a la pantalla de resultado (D22), que consulta `GET /contratacion` y `GET /pagos/transacciones`. La fuente de verdad es siempre el webhook: si aún no ha llegado, la pantalla muestra «pendiente» y vuelve a consultar.

### Modelos de respuesta

Nombres de campos en camelCase. Fechas como cadena ISO 8601 en UTC. Importes como número con 2 decimales. Las listas se devuelven como array, sin paginar en P1.

```ts
type Rol = 'administrador' | 'profesor' | 'alumno';

interface UsuarioDto {
  id: string;                 // uuid
  nombre: string;
  apellidos: string;
  email: string;
  rol: Rol;
  idioma: 'es' | 'en';
  zonaHoraria: string;        // IANA, p. ej. "Europe/Madrid"
  monedaPreferida: 'EUR' | 'USD' | 'GBP';
  emailVerificado: boolean;
  estado: 'activo' | 'inactivo';
  conGoogle: boolean;         // tiene google_id
}

interface LoginRespuestaDto { accessToken: string; expiresIn: number; /* segundos */ usuario: UsuarioDto; }

interface AsignaturaDto { id: number; nombre: string; descripcion: string | null; creditos: number | null; }

interface GrupoDto {
  id: number;
  nombre: string;
  curso: string | null;
  periodo: string | null;
  asignatura: { id: number; nombre: string };
}

interface PersonaResumenDto { id: string; nombre: string; apellidos: string; email: string; }

interface TareaDto {
  id: number;
  idGrupo: number;
  titulo: string;
  enunciado: string;
  fechaPublicacion: string;
  fechaLimite: string;
  profesor: { id: string; nombre: string; apellidos: string };
}

type EstadoTareaAlumno = 'pendiente' | 'entregada' | 'calificada' | 'no_entregada'; // D16

interface TareaAlumnoDto extends TareaDto {
  grupo: { id: number; nombre: string; asignatura: string };
  estado: EstadoTareaAlumno;
  entrega: EntregaDto | null;
  nota: number | null;
}

interface EntregaDto { id: number; nombreArchivo: string; tipoMime: string; tamanoBytes: number; fechaEntrega: string; }

interface SeguimientoEntregaDto {      // una fila por alumno con matrícula activa
  alumno: PersonaResumenDto;
  estado: EstadoTareaAlumno;
  entrega: EntregaDto | null;
  nota: number | null;
  fechaCalificacion: string | null;
}

interface ContratacionDto {
  servicio: string;                  // "Ampliación EduHub"
  importeEur: number;
  estado: 'sin_contratar' | 'pendiente' | 'activa';
  equivalencia: { moneda: 'USD' | 'GBP'; importe: number; tasa: number; fechaTasa: string } | null; // null si la moneda preferida es EUR o no hay tasas
}

interface TasasDto { fecha: string; tasas: { USD: number; GBP: number } }

interface SubidaDto {
  url: string;                 // URL firmada (S3 o backend)
  metodo: 'PUT';
  cabeceras: Record<string, string>; // p. ej. { "Content-Type": "application/pdf" }
  clave: string;               // se envía al confirmar
  caduca: string;              // ISO 8601, 5 minutos
}

interface DescargaDto { url: string; caduca: string; }

interface ConfigPublicaDto { turnstileSiteKey: string; demoMode: boolean; }

interface TransaccionDto {
  id: number;
  stripeSessionId: string;
  importe: number;
  moneda: 'EUR';
  estado: 'pendiente' | 'pagada' | 'fallida';
  fechaCreacion: string;
  fechaPago: string | null;
}
```

Qué devuelve cada ruta:

| Ruta | Modelo |
| --- | --- |
| `POST /auth/login` | `LoginRespuestaDto` |
| `GET` y `PATCH /usuarios/yo`, `PATCH /usuarios/:id/rol` | `UsuarioDto` |
| `GET /usuarios` | `UsuarioDto[]` |
| `/asignaturas` | `AsignaturaDto` o `AsignaturaDto[]` |
| `/grupos`, `/grupos/:id` | `GrupoDto` o `GrupoDto[]` |
| `GET /grupos/:id/profesores`, `GET /grupos/:id/alumnos` | `PersonaResumenDto[]` |
| `GET /grupos/:id/tareas`, `GET /tareas/:id` | Profesor: `TareaDto` · Alumno: `TareaAlumnoDto` |
| `POST /grupos/:id/tareas` | `TareaDto` |
| `GET /tareas/mias` | `TareaAlumnoDto[]` |
| `POST /tareas/:id/entrega/subida` | `SubidaDto` |
| `PUT /tareas/:id/entrega` | `EntregaDto` |
| `GET /entregas/:id/descarga` | `DescargaDto` |
| `GET /config/publica` | `ConfigPublicaDto` |
| `GET /salud` | `{ ok: true }` |
| `GET /tareas/:id/entregas` | `SeguimientoEntregaDto[]` |
| `PUT /entregas/:id/calificacion` | `SeguimientoEntregaDto` |
| `GET /contratacion` | `ContratacionDto` |
| `GET /divisas/tasas` | `TasasDto` |
| `POST /pagos/checkout` | `{ url: string }` |
| `GET /pagos/transacciones` | `TransaccionDto[]` |

Las rutas que crean o modifican devuelven el objeto resultante; las que borran devuelven 204 sin cuerpo. Las demás respuestas 201 y 202 de autenticación devuelven `{ ok: true }`.

## 13. Configuración (variables de entorno)

Todas en `.env.example` sin valores reales. Solo `TURNSTILE_SITE_KEY` llega al frontend: es pública por diseño.

| Variable | Uso |
| --- | --- |
| `DATABASE_URL` | Conexión a PostgreSQL (en `.env.test`, la base de datos de pruebas) |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Firma y duración del token (`2h`) |
| `FRONTEND_URL` | Dominio del entorno: redirecciones de Google y Stripe, enlaces de los correos |
| `API_PREFIX` | Prefijo de la API (`api`; vacío si Passenger ya quita `/api`, despliegue 2) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` | Login con Google |
| `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` | CAPTCHA (la segunda solo en el backend) |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Pagos en modo pruebas |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM` | Correo (Mailpit en desarrollo; puerto 587 en AWS) |
| `STORAGE_DRIVER` | `local` o `s3` |
| `STORAGE_LOCAL_PATH` | Carpeta de archivos con `local` (fuera de la carpeta pública del servidor web) |
| `S3_BUCKET`, `AWS_REGION` | Archivos con `s3` (bucket privado). En AWS, las credenciales salen del rol de la instancia o de la Lambda |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Solo donde no hay rol de AWS (desarrollo con S3 y servidor local del despliegue 3): usuario IAM con permiso únicamente sobre el bucket |
| `FRANKFURTER_URL` | `https://api.frankfurter.dev/v1` |
| `PRECIO_SERVICIO_EUR` | Precio de «Ampliación EduHub» (`99.00` en pruebas) |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Cuenta de administrador de la instalación |
| `DEMO_MODE` | `true` solo en desarrollo (D24) |
| `SEED_DEMO_PASSWORD` | Contraseña de los usuarios ficticios del seed de desarrollo (los que usan los botones de demo). En producción no se crean |
