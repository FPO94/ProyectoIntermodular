# EduHub – Hitos independientes

Trabajo que cada persona (o pareja) hace en paralelo, en su propia rama, una vez cerradas las tareas comunes de las que depende.

**Cada tarea incluye siempre:**
- Backend y frontend de la funcionalidad.
- Textos en `es.json` y `en.json`.
- Pruebas unitarias de la lógica y prueba de integración de los endpoints.
- Su apartado del manual de usuario.
- Un revisor distinto del responsable.

Requisitos y criterios de aceptación: `spec.md`. Orden: `plan.md`.

## Lista

| ID | Tarea | Requisitos | Hito | Depende de | Estado |
| --- | --- | --- | --- | --- | --- |
| HI-01 | Registro con CAPTCHA | RF01, RNF01 | H1 | HC-03 | Pendiente |
| HI-02 | Verificación de correo | RF02 | H1 | HI-01, HC-05 | Pendiente |
| HI-03 | Login con correo y cierre de sesión | RF03, RF04 | H1 | HC-04, HI-02 | Pendiente |
| HI-04 | Login con Google | RF01, RF03 | H1 | HC-04 | Pendiente |
| HI-05 | Perfil y gestión de roles | RF05, RF07 | H1 | HC-04 | Pendiente |
| HI-06 | Asignaturas y grupos | RF08, RF09 | H2 | HC-04 | Pendiente |
| HI-07 | Asignación de profesores y matrícula | RF10, RF11 | H2 | HI-05, HI-06 | Pendiente |
| HI-08 | Consulta de grupos | RF12 | H2 | HI-07 | Pendiente |
| HI-09 | Creación y consulta de tareas | RF13, RF14 | H2 | HI-07 | Pendiente |
| HI-10 | Entregas | RF15, RF16 | H2 | HI-09, HC-05 | Pendiente |
| HI-11 | Seguimiento, descarga y calificación | RF17, RF18, RF19 | H2 | HI-10 | Pendiente |
| HI-12 | Consulta de calificaciones | RF20 | H2 | HI-11 | Pendiente |
| HI-13 | Importes y conversión de divisas | RF21, RF22 | H3 | HC-04, HC-05 | Pendiente |
| HI-14 | Pagos con Stripe y transacciones | RF23, RF24 | H3 | HI-13 | Pendiente |
| HI-15 | Correo de confirmación de pago | RF25 | H3 | HI-14, HC-05 | Pendiente |
| HI-16 | Despliegue 2: Apache y Passenger | Despliegue 2 | H3 | HC-06 | Pendiente |
| HI-17 | Despliegue 3: híbrido | Despliegue 3 | H4 | HC-05, HC-06 | Pendiente |
| HI-18 | Despliegue 4: PaaS con CI/CD | Despliegue 4 | H4 | HI-17 | Pendiente |
| HI-19 | Despliegue 5: serverless | Despliegue 5 | H4 | HI-18 | Pendiente |
| HI-20 | Investigación de IA (registro desde H0) | Investigación de IA | H4 | — | Pendiente |
| HI-21 | Sostenibilidad | RNF14, RNF15 | H4 | — | Pendiente |

Los despliegues están en `spec.md`, apartado 7.

---

## Módulo 1 · Usuarios y seguridad (H1)

### HI-01 · Registro con CAPTCHA

- [ ] `POST /api/auth/registro` con DTO validado (correo, contraseña de mínimo 8 caracteres con letra y número, nombre, apellidos, idioma y zona horaria del navegador) (D03, D08)
- [ ] Verificación del token de Cloudflare Turnstile en el backend
- [ ] Hash con Argon2id
- [ ] Cuenta creada con rol alumno y `email_verificado = false`
- [ ] Pantalla de registro con el widget de Turnstile, responsive

### HI-02 · Verificación de correo

- [ ] Generar token de un solo uso; guardar solo su hash, con caducidad de 24 horas (D04)
- [ ] Enviar correo con el enlace, en el idioma del usuario (Mailpit en desarrollo)
- [ ] `POST /api/auth/verificar`: marca `email_verificado`, rellena `fecha_uso` y rechaza tokens usados o caducados
- [ ] `POST /api/auth/reenviar-verificacion`: anula los enlaces anteriores y responde siempre igual (D04)
- [ ] Pantalla de resultado de la verificación, con opción de pedir un enlace nuevo

### HI-03 · Login con correo y cierre de sesión

- [ ] `POST /api/auth/login`; rechazar si no está verificado o la cuenta está inactiva (D07)
- [ ] Devolver el JWT y guardarlo con el servicio de sesión (HC-04)
- [ ] Redirigir al panel principal según el rol
- [ ] Cierre de sesión: limpiar el estado y volver a la pantalla de acceso

### HI-04 · Login con Google

- [ ] Estrategia Google OAuth 2.0 / OpenID Connect con Passport
- [ ] Rechazar si Google no indica el correo como verificado (D05)
- [ ] Si la cuenta no existe, crearla con rol alumno, `google_id` y `email_verificado = true`; si existe, asociar el `google_id`; si existía sin verificar, borrar además su contraseña y sus enlaces pendientes (D05)
- [ ] Parámetro `state` en una cookie firmada y `HttpOnly` de 10 minutos, sin sesión en el servidor (D05)
- [ ] Redirigir al frontend con el token en el fragmento `#token=…`; el frontend lo guarda y borra el fragmento (D05)
- [ ] Botón «Continuar con Google» en la pantalla de acceso

### HI-05 · Perfil y gestión de roles

- [ ] Pantalla de perfil: idioma (es/en), zona horaria y moneda preferida (EUR/USD/GBP)
- [ ] Al guardar, la interfaz cambia de idioma y de formato al momento
- [ ] Pantalla de administración de usuarios: cambiar rol entre alumno y profesor, solo para el admin
- [ ] Rechazar el cambio si el usuario es administrador o tiene asignaciones o matrículas activas, explicando qué retirar (D09)

## Módulo 2 · Organización académica (H2)

### HI-06 · Asignaturas y grupos

- [ ] CRUD de asignaturas (solo admin)
- [ ] CRUD de grupos asociados a una asignatura (solo admin)
- [ ] No permitir borrar asignaturas con grupos ni grupos con tareas (D10)
- [ ] Pantallas de gestión académica

### HI-07 · Asignación de profesores y matrícula

- [ ] Asignar y retirar uno o varios profesores de un grupo (solo usuarios con rol profesor)
- [ ] Matricular alumnos de forma individual o seleccionándolos de una lista, y darlos de baja (estado `baja`, conservando entregas y notas) (D11)
- [ ] Pantallas dentro de gestión académica

### HI-08 · Consulta de grupos

- [ ] Profesor: lista de sus grupos asignados («Mis grupos»)
- [ ] Alumno: lista de los grupos en los que está matriculado
- [ ] Nadie ve grupos ajenos

## Módulo 3 · Tareas, entregas y calificaciones (H2)

### HI-09 · Creación y consulta de tareas

- [ ] Profesor: crear tarea en uno de sus grupos con título, enunciado y fecha límite futura (D12)
- [ ] Fecha límite guardada en UTC y mostrada en la zona del usuario
- [ ] Alumno: «Mis tareas» con los estados pendiente, entregada, calificada y no entregada, y detalle de la tarea (D16)

### HI-10 · Entregas

- [ ] `POST /api/tareas/:id/entrega/subida`: comprobar matrícula, plazo, tipo (PDF, JPEG, PNG, WebP o ZIP) y tamaño (≤ 10 MB) y devolver la URL firmada de 5 minutos del módulo `almacenamiento` (D13, D14)
- [ ] Frontend: comprobar tipo y tamaño antes de pedir la subida y subir el archivo directamente a la URL con barra de progreso
- [ ] `PUT /api/tareas/:id/entrega`: comprobar que el archivo existe, su tamaño real y su firma; si no es válido, borrarlo y responder 400 (D13)
- [ ] Mover el archivo de `pendientes/` a su clave definitiva y crear o sustituir la entrega (una por alumno y tarea), borrando el archivo anterior
- [ ] Probar con `STORAGE_DRIVER=local` y con `STORAGE_DRIVER=s3`, con archivos de 9 MB y de 11 MB, y con un archivo renombrado de otro tipo

### HI-11 · Seguimiento, descarga y calificación

- [ ] Profesor: lista del grupo para cada tarea con quién ha entregado y quién no; vencido el plazo, «No entregada» (D15)
- [ ] `GET /api/entregas/:id/descarga`: comprobar el permiso y devolver la URL firmada con el nombre original (D18); probar con los dos `STORAGE_DRIVER` y con un nombre con tildes
- [ ] Calificar con nota de 0 a 10 con hasta 2 decimales, también después del plazo, y poder modificarla (D17)

### HI-12 · Consulta de calificaciones

- [ ] Alumno: «Mis calificaciones» con la nota y el estado de cada tarea

## Módulo 4 · Contratación, divisas y pagos (H3)

### HI-13 · Importes y conversión de divisas

- [ ] Mostrar el importe de «Ampliación EduHub» (`PRECIO_SERVICIO_EUR`) en euros con el formato del idioma activo (D19)
- [ ] Consultar Frankfurter desde el backend y guardar el tipo en `tipo_cambio` con la fecha UTC de la consulta (caché de un día, con `upsert`); si falla, usar el último guardado con su fecha (D21)
- [ ] Prueba: en sábado y domingo solo se llama a Frankfurter una vez al día
- [ ] Mostrar el equivalente en la moneda preferida del usuario (USD o GBP); con EUR, sin conversión (D20)

### HI-14 · Pagos con Stripe y transacciones

- [ ] `POST /api/pagos/checkout`: reutilizar o crear la contratación `pendiente` e iniciar Stripe Checkout en modo pruebas, en EUR, con caducidad de 30 minutos, haciendo caducar antes las sesiones abiertas de esa contratación, y con las URLs de vuelta de D22 (solo admin; 409 si ya está activa) (D19, D20, D22)
- [ ] Webhook con verificación de firma: `checkout.session.completed` pagado → `pagada` y contratación `activa`; `checkout.session.expired` o `checkout.session.async_payment_failed` → `fallida`; eventos repetidos se ignoran (D22)
- [ ] Pantalla de resultado del pago (pagado, pendiente o cancelado, volviendo a consultar mientras esté pendiente) y estado de las transacciones
- [ ] En desarrollo, reenviar los webhooks con la CLI de Stripe

### HI-15 · Correo de confirmación de pago

- [ ] Cuando la transacción pasa a `pagada` o `fallida`, enviar al admin un correo con servicio, importe, moneda, estado y fecha, en su idioma (D23)

## Despliegues (H3 y H4)

Cada despliegue incluye la configuración de servicios externos de `spec.md`, apartado 7: callback de Google, webhook de Stripe, dominio en Turnstile, `FRONTEND_URL` y, si usa S3, CORS del bucket. **Un despliegue está hecho cuando pasa la prueba de humo:** registro con correo recibido, login con correo y con Google, subida y descarga de una entrega de 9 MB, pago de prueba confirmado por webhook y recarga de una ruta interna sin 404.

### HI-16 · Despliegue 2: Apache y Passenger

- [ ] VPS con Apache sirviendo Angular desde el DocumentRoot
- [ ] API Node.js publicada en `/api` con Passenger; comprobar si Passenger entrega la ruta con o sin `/api` y ajustar `API_PREFIX`
- [ ] Rutas del frontend redirigidas a `index.html` (sin 404), excluyendo `/api`
- [ ] HTTPS con Let's Encrypt y `LimitRequestBody` de al menos 11 MB
- [ ] PostgreSQL en el VPS; archivos en disco local fuera del DocumentRoot
- [ ] Prueba de humo y guía en el manual técnico

### HI-17 · Despliegue 3: híbrido

- [ ] Backend y base de datos en un servidor local con el docker-compose del despliegue 1
- [ ] Backend publicado por HTTPS en un subdominio propio (DNS dinámico, puerto 443 y Let's Encrypt), con el Nginx del perfil `nginx-contenedor` como proxy de `/api`
- [ ] Frontend en un bucket S3 privado; distribución CloudFront con el comportamiento por defecto hacia S3 (Origin Access Control y CloudFront Function para `index.html`) y `/api/*` hacia el servidor local, sin caché y con `AllViewerExceptHostHeader` (sin páginas de error personalizadas)
- [ ] Archivos de las entregas en S3, en un bucket privado con CORS para el dominio de CloudFront y regla de ciclo de vida para `pendientes/`
- [ ] El servidor local accede a S3 con un usuario IAM limitado al bucket (`AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`)
- [ ] Prueba de humo y guía en el manual técnico

### HI-18 · Despliegue 4: PaaS con CI/CD

- [ ] Backend en contenedor en Elastic Beanstalk con autoescalado de 1 a 3 instancias y comprobación de salud en `/api/salud`
- [ ] Base de datos en RDS PostgreSQL; archivos en S3 con permisos dados por el rol de la instancia
- [ ] Balanceador con escucha HTTPS y certificado de AWS Certificate Manager para un subdominio propio
- [ ] Frontend en S3 + CloudFront, con `/api/*` hacia el balanceador por HTTPS (misma configuración que el despliegue 3)
- [ ] GitHub Actions al integrar en `main` (al cerrar una etapa): pruebas, `prisma migrate deploy`, despliegue del backend y subida del frontend a S3 con invalidación de CloudFront
- [ ] Probar el autoescalado con una prueba de carga y registrar cuántas instancias se levantan
- [ ] Prueba de humo y guía en el manual técnico

### HI-19 · Despliegue 5: serverless

- [ ] Backend NestJS con adaptador para AWS Lambda detrás de API Gateway HTTP API (stage `$default`)
- [ ] Alta disponibilidad: Lambda en dos subredes de zonas distintas; Aurora Serverless v2 con escritura y réplica de lectura en otra zona; probar una conmutación por error y anotar cuánto tarda
- [ ] Prisma con `binaryTargets` para Lambda y `connection_limit=1`
- [ ] NAT Gateway para que la Lambda llegue a Google, Stripe, Turnstile, Frankfurter y el SMTP; endpoint de puerta de enlace de VPC para S3
- [ ] Archivos en S3 con URLs firmadas (nunca a través de Lambda); frontend en S3 + CloudFront con `/api/*` hacia API Gateway
- [ ] Comprobar que el webhook de Stripe verifica la firma a través del adaptador (cuerpo sin procesar)
- [ ] Estimación de costes con crecimiento progresivo (por ejemplo, 1, 10 y 50 centros), incluidas la réplica de Aurora y la NAT Gateway
- [ ] Prueba de humo y guía en el manual técnico

## Investigación y sostenibilidad (H4)

### HI-20 · Investigación de IA

El requisito pide investigar la IA **para la realización del proyecto**, así que el registro de uso empieza desde H0 y se cierra en H4.

- [ ] Registro de uso de asistentes de IA durante el desarrollo en `docs/investigacion-ia/registro.md`: fecha, herramienta, tarea, qué se pidió, resultado, errores detectados y correcciones
- [ ] Documentar el uso de `AGENTS.md` como forma de dar el mismo contexto a todos los asistentes, con ejemplos reales del proyecto
- [ ] Comparar asistentes de IA para el desarrollo (programación, pruebas y documentación) con los datos del registro
- [ ] Comparar proveedores para la plataforma (OpenAI, Google Gemini, Anthropic Claude): calidad en español, coste, límites y privacidad
- [ ] Conclusiones: qué ayudó, qué no, riesgos (código incorrecto, privacidad, dependencia) y buenas prácticas
- [ ] Es documental: no obliga a implementar la IA en la aplicación

### HI-21 · Sostenibilidad

- [ ] Comprobar y documentar las medidas: carga diferida de rutas, imágenes optimizadas, compresión en Nginx, caché diaria de divisas, índices, imágenes de contenedor ligeras e instancias dimensionadas
- [ ] Relacionar cada medida con los ODS 9, 12 y 13
