# AGENTS.md – EduHub

Instrucciones para cualquier asistente de IA (Claude Code, Codex, Cursor, Copilot, Gemini…) que trabaje en este repositorio. Es el único archivo de instrucciones para IA: no hay `CLAUDE.md` ni equivalentes por herramienta.

EduHub es una aplicación web para un único centro educativo: asignaturas y grupos, y el ciclo completo de una tarea (publicación, entrega y calificación), con un módulo de pago en modo de pruebas.
Proyecto intermodular de 2º DAW, IES San Vicente, curso 2026-2027.

## Documentos que debes consultar

- `docs/spec.md` → **qué** hace la aplicación: requisitos RF01–RF27 y RNF01–RNF17, permisos, modelo de datos, despliegues, decisiones D01–D25 (apartado 11), contrato de la API (apartado 12) y variables de entorno (apartado 13). Es la fuente de verdad.
- `docs/plan.md` → hitos y su orden.
- `docs/tareas.md` → todas las tareas (T01–T56), repartidas por semanas, con sus pasos.
- `docs/diseno.md` → guía visual sacada del prototipo de Figma: colores, letra, espaciados, componentes y pantallas.

Cuando una tarea cite un requisito (por ejemplo, «RF15»), lee antes su apartado en `docs/spec.md` y cumple todos sus criterios de aceptación.

<!-- COMENTARIO: la IA solo lee el apartado citado y puede no tener en cuenta el resto del proyecto, de modo que unas funcionalidades pisen a otras.
CAMBIAR:
Cuando una tarea cite un requisito (por ejemplo, «RF15»), lee antes su apartado en `docs/spec.md` y cumple todos sus criterios de aceptación.
POR:
Antes de empezar cualquier tarea, lee `docs/spec.md` completo para tener en cuenta todo el proyecto y no romper otras funcionalidades. Después, cumple todos los criterios de aceptación de los requisitos (RF) y las decisiones (D) que cite la tarea.
-->

## Stack

- **Frontend:** Angular, TypeScript, Tailwind CSS, Transloco (es/en), pipes de Angular para fechas y monedas.
<!-- Propuesta de Sergio: no se dice cómo pasar el prototipo de Figma a código. Antes, comprobar si nuestro plan de Figma permite usar Figma MCP.
AÑADIR DESPUÉS DE ESTA LÍNEA:
- **Diseño:** prototipo en Figma. Si tienes acceso a Figma MCP, úsalo para leer las pantallas, componentes y estilos del prototipo al implementar el frontend; si no, pide capturas de las pantallas. Adapta siempre el resultado a Angular y Tailwind.
-->
- **Backend:** Node.js, NestJS, TypeScript, Passport (JWT y Google OAuth), argon2, class-validator.
- **Base de datos:** PostgreSQL con Prisma ORM.
- **Servicios externos:** Google Identity (OAuth 2.0 / OIDC), Cloudflare Turnstile, Stripe Checkout (modo pruebas), Frankfurter, Nodemailer con SMTP (Mailpit en desarrollo).
- **Calidad:** Jest (unitarias e integración), GitHub Actions.
- **Infraestructura:** Docker, Docker Compose, Nginx, Apache con Passenger, AWS.

## Estructura del repositorio

> Si la estructura cambia, actualiza esta sección en el mismo PR.
<!-- Propuesta de Sergio: la IA puede creer que todas estas carpetas ya existen.
CAMBIAR:
> Si la estructura cambia, actualiza esta sección en el mismo PR.
POR:
> Es la estructura objetivo del proyecto: puede que algunas carpetas y archivos todavía no existan. Comprueba qué hay realmente en el repositorio antes de dar nada por hecho. Si tu trabajo crea, mueve o borra carpetas, actualiza esta sección para que refleje cómo queda el repositorio.
-->

```text
/
├── AGENTS.md · README.md
├── docker-compose.yml       # desarrollo: PostgreSQL, PostgreSQL de pruebas y Mailpit
├── docker-compose.prod.yml  # producción (despliegues 1, 1b y 3)
├── docker-compose.1b.yml    # variante 1b: backend solo en 127.0.0.1:3000
├── .env.example
├── docs/                    # spec, plan, tareas, manuales
├── frontend/                # Angular
│   └── src/
│       ├── app/core/        # auth, interceptor, guards
│       ├── app/shared/      # componentes y pipes comunes
│       ├── app/features/    # acceso, administracion, profesorado, alumnado, perfil (lazy)
│       └── assets/i18n/     # es.json, en.json
└── backend/                 # NestJS
    ├── src/
    │   ├── auth/            # M1: registro, verificación, login, Google, JWT
    │   ├── usuarios/        # M1: perfil, preferencias, cambio de rol
    │   ├── organizacion/    # M2: asignaturas, grupos, profesorado, matrículas
    │   ├── tareas/          # M3: tareas, entregas, calificaciones
    │   ├── pagos/           # M4: Stripe Checkout y webhook
    │   ├── divisas/         # M4: Frankfurter con caché diaria
    │   ├── correo/          # transversal: Nodemailer
    │   └── almacenamiento/  # transversal: disco local o S3
    ├── prisma/              # schema.prisma, migraciones, seed
    └── test/                # pruebas de integración
```

## Comandos

> Si cambian los scripts de `package.json`, actualiza esta lista en el mismo PR.

| Acción | Comando |
| --- | --- |
| Levantar servicios de desarrollo (BD, BD de pruebas, Mailpit) | `docker compose up -d` |
| Backend en desarrollo | `cd backend && npm run start:dev` |
| Frontend en desarrollo | `cd frontend && npm start` |
| Pruebas unitarias backend | `cd backend && npm test` |
| Pruebas de integración backend (el script carga `.env.test`) | `cd backend && npm run test:e2e` |
| Pruebas frontend | `cd frontend && npm test` |
| Lint | `npm run lint` (en `frontend/` y en `backend/`) |
| Nueva migración | `cd backend && npx prisma migrate dev --name <nombre>` |
| Regenerar cliente Prisma | `cd backend && npx prisma generate` |
| Datos de prueba | `cd backend && npx prisma db seed` |
| Webhooks de Stripe en desarrollo | `stripe listen --forward-to localhost:3000/api/pagos/webhook` |

## Alcance: qué puedes implementar

- Implementa **solo P1** (`docs/spec.md`, apartado 2) salvo que te pidan expresamente otra cosa.
- **No** implementes P2, P3 ni IA por iniciativa propia, aunque parezcan mejoras pequeñas. Ejemplos de P2 que **no** van en P1: recuperación de contraseña, refresh tokens, planes y cuotas, entregas fuera de plazo, comentarios de retroalimentación, Swagger, Playwright.
- Si algo no está definido en `docs/spec.md`, pregunta antes de decidir. No cambies una decisión D01–D25 por tu cuenta.
- Los endpoints, sus rutas y sus códigos de error son los del apartado 12 de `docs/spec.md`. No inventes rutas nuevas.
- Antes de un cambio que toque varios módulos o el `schema.prisma`, propón un plan breve y espera confirmación.

<!-- Propuesta de Sergio: «ni IA» puede entenderse como que no se pueden usar asistentes de IA para programar.
CAMBIAR:
- **No** implementes P2, P3 ni IA por iniciativa propia, aunque parezcan mejoras pequeñas.
POR:
- **No** implementes P2, P3 ni funciones de IA dentro de EduHub (generador de actividades, asistente de dudas) por iniciativa propia, aunque parezcan mejoras pequeñas. Usar asistentes de IA para programar, probar y documentar sí está permitido.
(El resto de la línea, desde «Ejemplos de P2», se queda igual.)
-->

## Nombres

- Conceptos del dominio en español, igual que en `docs/spec.md`: `Usuario`, `Tarea`, `Entrega`, `fechaLimite`, `monedaPreferida`.
- Sufijos técnicos del framework en inglés: `TareasController`, `TareasService`, `CrearTareaDto`, `JwtAuthGuard`.
- Prisma: modelos en PascalCase singular (`Tarea`) y campos en camelCase (`fechaLimite`), mapeados a tablas y columnas en snake_case del modelo E/R con `@@map` y `@map` (`tarea`, `fecha_limite`).
- JSON de la API en camelCase, con los modelos de `docs/spec.md`, apartado 12.
- Rutas de la API en español y en minúsculas, como en el apartado 12.
- En los controladores, declara las rutas fijas antes que las de parámetros (`/tareas/mias` antes que `/tareas/:id`); si no, NestJS trata «mias» como un id.
- Claves de traducción por área: `acceso.login.titulo`, `errores.PLAZO_VENCIDO`.
- Archivos de Angular y NestJS en kebab-case: `tareas.service.ts`, `mis-tareas.component.ts`.

## Reglas obligatorias

**Seguridad**
- Contraseñas siempre con Argon2id. Nunca en claro ni en logs.
- JWT en la cabecera `Authorization: Bearer <token>` mediante el interceptor de Angular. En el cliente, en memoria y en `sessionStorage`; **nunca** en `localStorage` (D01).
- El rol y el estado del usuario se leen de la base de datos en cada petición, no del token (D02).
- Todo endpoint protegido lleva guard de autenticación y, si aplica, decorador de rol.
- Comprueba en el servicio que el usuario tiene acceso al grupo o la tarea que pide, no solo su rol.
- Toda entrada del backend se valida con DTO y class-validator.
- Verifica en el servidor el token de Turnstile y la firma del webhook de Stripe. El webhook necesita el cuerpo sin procesar (raw body) para verificar la firma.
- Entregas: solo PDF, JPEG, PNG, WebP o ZIP, máximo 10 MB, validando extensión, tipo MIME y firma del archivo en el backend (D13).
- Los controladores de tareas y entregas **nunca** reciben ni devuelven archivos: solo dan URLs firmadas del módulo `almacenamiento` (D13, D18). Con S3 el archivo va directo del navegador a S3; con disco local, solo pasa por las dos rutas de `almacenamiento`. Con Lambda, un archivo de más de 6 MB que pase por el backend falla.
- Claves de archivo generadas por el backend; nunca uses el nombre que envía el usuario como ruta.
- Las claves de Google, Stripe, Turnstile y SMTP solo en variables de entorno del backend. Nunca en el código, en el frontend ni en commits. Añade cada variable nueva a `.env.example` sin valor real.
- En AWS, el acceso a S3 va por el rol de la instancia o de la Lambda. Solo donde no hay rol (desarrollo y servidor local del despliegue 3) se usan `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`, de un usuario IAM limitado al bucket.

**Datos**
- Solo datos ficticios en seeds, pruebas y capturas. Nunca datos reales de alumnado.
- Fechas en UTC (`timestamptz`) en la base de datos; se convierten a la zona horaria del usuario solo en la interfaz.
- Cambios en `schema.prisma` siempre con su migración en el mismo PR.

**Interfaz**
- Ningún texto visible escrito a mano en las plantillas: todo en `es.json` y `en.json`, con las mismas claves en los dos.
- Los errores de la API llevan un `code` (por ejemplo, `PLAZO_VENCIDO`) que el frontend traduce; el backend no devuelve textos para mostrar (D25).
- Fechas, números y monedas con los pipes de Angular según el idioma (es-ES / en-US).
- Diseño responsive con Tailwind (móvil, tableta y escritorio).
- Rutas de cada área con carga diferida.

**Configuración**
- Todo lo que cambia entre entornos va en variables de entorno (lista en `docs/spec.md`, apartado 13): la misma base de código debe funcionar en los cinco despliegues.
- El backend no guarda estado de sesión. Todo acceso a archivos pasa por el módulo `almacenamiento` (disco local o S3), nunca con rutas de disco directas.
- El frontend llama siempre a rutas relativas `/api/...`: no hay URL de la API en el código ni en `environment.ts`. Lo que cambia por entorno lo pide a `GET /api/config/publica`.
- No añadas CORS para la API: frontend y API comparten dominio en todos los despliegues (`docs/spec.md`, apartado 7).

## Git

Los commits, las subidas y los Pull Request los hacen las personas del equipo, no la IA.

- **No hagas** `git commit`, `git push`, `git merge` ni cambies de rama. Tu trabajo es modificar archivos; la persona revisa los cambios y hace el commit.
- Trabaja sobre la rama en la que esté el proyecto cuando te abran (la rama personal de quien te usa).
- Si te piden un mensaje de commit, propónlo con Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`) citando la tarea o el requisito: `feat(tareas): entrega de archivos (T32)`.
- No modifiques archivos ajenos a la tarea.

Para tu contexto, así trabaja el equipo: cada persona tiene su rama, creada desde `develop`; al terminar cada tarea abre un Pull Request hacia `develop`; y una persona encargada pasa `develop` a `main` al cerrar cada etapa del plan.

## Definición de terminado

Una tarea está terminada cuando:
1. Cumple todos los criterios de aceptación de sus requisitos en `docs/spec.md`.
2. Tiene pruebas de la lógica nueva y pasan `npm test` y `npm run lint`.
3. Los textos están en español e inglés.
4. Funciona en móvil y escritorio.
5. Si cambia un requisito, un endpoint o el modelo de datos, `docs/spec.md` está actualizado en el mismo PR.
6. Las casillas de la tarea en `docs/tareas.md` están marcadas y su estado es «Hecho».
