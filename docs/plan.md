# EduHub – Plan del proyecto

Lista de hitos en el orden en que se hacen, con lo que tiene que funcionar para cerrar cada uno.
Las tareas (T01–T56) están en `tareas.md`, repartidas por semanas: cada semana trae como mucho seis, una por persona.

Requisitos (RF, RNF): `spec.md`.

## Reglas

1. **Todo el P1 es obligatorio.** Ninguna funcionalidad P1 puede sustituirse por una P2.
2. **P2 solo empieza cuando el P1 está terminado, probado y desplegado.**
3. **La IA (implementación) es lo último**, después del P2 y del P3 que se decida hacer. No forma parte del cierre. La investigación de IA sí es P1.
4. **Pruebas y documentación son continuas:** cada tarea incluye sus pruebas y su parte del manual de usuario.
5. **Los despliegues se montan pronto** (semanas 3 a 6) con lo que haya, para no acumular problemas de infraestructura al final, y en la semana 8 se vuelven a desplegar con la versión final.
6. **Puntos de integración** al cerrar cada hito, para no depender de una sola persona.

## Hitos

| Hito | Nombre | Qué tiene que funcionar para cerrarlo | Se cierra | Estado |
| --- | --- | --- | --- | --- |
| **H0** | Análisis, diseño y base técnica | Análisis y diseño completos (requisitos, casos de uso, modelo de datos, arquitectura, prototipos y contrato de la API). Repositorio con Docker Compose, CI e i18n funcionando. Cuentas de Google, Stripe, Turnstile y AWS listas, guía visual (`docs/diseno.md`) y base de datos con datos de prueba. | Semana 2 | En curso |
| **H1** | Acceso completo desplegado en el VPS | M1 completo (RF01–RF07) funcionando en el despliegue 1 y en su variante 1b (EC2 con Docker Compose, Nginx y HTTPS). | Semana 5 (T26) | Pendiente |
| **H2** | Ciclo completo de una tarea | M2 y M3 (RF08–RF20): el admin organiza grupos, el profesor crea la tarea, el alumno entrega y el profesor califica. | Semana 7 (T38) | Pendiente |
| **H3** | Funcionalidades P1 completas | M4 (RF21–RF25) con Stripe en modo pruebas y Frankfurter. Despliegue 2 (Apache y Passenger) funcionando. | Semana 7 (T39) | Pendiente |
| **H4** | Todo el P1 desplegado, probado y documentado | Despliegues 3, 4 y 5 (cada uno con su prueba de humo), valoración de infraestructuras, investigación de IA, sostenibilidad, pruebas en CI, manual de usuario y manual técnico. **Criterio de cierre del proyecto.** | Semana 9 | Pendiente |
| **H5** | Entrega y defensa | Corrección final, memoria entregada y presentación ensayada. | Semana 10 (T56) | Pendiente |

Fases de la propuesta incluidas en cada hito:

| Hito | Fases de la propuesta |
| --- | --- |
| H0 | 1. Análisis y diseño · 2. Base técnica |
| H1 | 3. M1 Usuarios y seguridad · 7. Despliegue en VPS con Docker Compose y Nginx |
| H2 | 4. M2 Organización académica · 5. M3 Tareas y calificaciones |
| H3 | 6. M4 Contratación y pagos · 7. Despliegue en VPS con Apache y Passenger |
| H4 | 8. Despliegues cloud y valoración · 9. Pruebas y documentación |
| H5 | 11. Entrega y presentación |

## Después del P1 (no forman parte del cierre)

| Bloque | Cuándo | Contenido |
| --- | --- | --- |
| P2 | Con el P1 terminado, probado y desplegado, sin retrasar H4 | `spec.md`, apartado 9 |
| P3 | Si sobra tiempo tras el P2 | `spec.md`, apartado 9 |
| IA (fase 10) | Lo último, si queda tiempo | Generador de actividades y asistente de dudas |

## Dependencias

```text
H0 ──► H1 ──► H2 ──► H3 ──► H4 ──► H5
        │                    ▲
        └─ despliegue 1 ─────┘  (los despliegues 2–5 reutilizan el 1)

Despliegues cloud, en orden: 3 híbrido ──► 4 PaaS con CI/CD ──► 5 serverless
```

- H1 necesita el repositorio, el esquema de base de datos y la base técnica (H0).
- M2, M3 y M4 necesitan la autenticación y los guards de rol (T14 y T15).
- M3 necesita grupos, profesores asignados y alumnos matriculados (M2).
- Los despliegues 3, 4 y 5 necesitan el almacenamiento en S3 (T09) y se hacen en orden, porque cada uno reutiliza lo del anterior.
- La valoración de infraestructuras necesita los datos reales de los cinco despliegues.

## Riesgos

| Riesgo | Qué hacemos |
| --- | --- |
| Un retraso en M1 bloquea a todos | La autenticación (T14 y T15) va en la semana 3; mientras, y siempre que falte algo de otra parte, se trabaja con los datos de prueba del seed (T08). |
| Una sola persona sabe hacer una parte | Cada tarea tiene un revisor distinto del responsable. |
| Se acaba el presupuesto de un Learner Lab (la cuenta se desactiva y se pierde todo) | Repartir los despliegues entre varios Learner Lab (T05), apagar los recursos al terminar cada sesión y borrar los que cobran por horas (balanceador, RDS, Aurora y NAT Gateway) en cuanto se hayan medido; se vuelven a levantar con el manual. |
| Límites de los planes gratuitos (Stripe test, Turnstile, SMTP) | Usar Mailpit en desarrollo y los modos de prueba de cada servicio. |
| El P2 o la IA quitan tiempo al P1 | Reglas 2 y 3: no se empiezan antes de tiempo. |

## Registro de cambios

| Cambio | Motivo |
| --- | --- |
| Versión inicial | — |
| Decisiones D01–D25, contrato de la API y variables de entorno en `spec.md` (apartados 11–13) | Cerrar los puntos abiertos del análisis antes de H1 |
| Subida y descarga con URLs firmadas (D13, D14, D18), mismo dominio para frontend y API, configuración de CloudFront, límites de tamaño en Nginx y Apache, variante 1b con Nginx del sistema, alta disponibilidad en serverless, prueba de humo por despliegue y registro de uso de IA | Corregir fallos de despliegue y cubrir literalmente todos los requisitos mínimos |
| Seguridad del login con Google (D05), caché de divisas en fin de semana (D21), Checkout con caducidad y URLs de vuelta (D22), limpieza de subidas sin confirmar (D13), dominio y certificados, HTTPS hasta el balanceador, NAT Gateway en serverless, puerto 587 para el correo, archivos de docker-compose, seed de demo y orden de rutas en NestJS | Revisión completa para evitar fallos al programar y desplegar |
| Se elimina `CLAUDE.md`: `AGENTS.md` es el único archivo de instrucciones para todas las IA | Un solo archivo que mantener |
| Flujo de ramas: `develop` para el trabajo diario y `main` solo para versiones terminadas | Es como trabaja el equipo en GitHub |
| Cada persona trabaja en su rama personal, creada desde `develop`; un Pull Request por tarea hacia `develop` | Forma de trabajo elegida por el equipo |
| La IA no hace commits, subidas ni Pull Request; solo modifica archivos. Una persona encargada pasa `develop` a `main` | Forma de trabajo del equipo |
| `hitos-comunes.md` y `hitos-independientes.md` se juntan en `tareas.md`, con las tareas numeradas T01–T32 por etapa | Leer las tareas en orden, en un solo archivo |
| `tareas.md` se reorganiza por semanas (T01–T56): como mucho seis tareas por semana, una por persona; se quitan «Entre todos», «Una persona» y «Depende de»; se añaden las tareas de cuentas, guía visual, esqueleto de documentación, revisiones y redespliegue final | Repartir el trabajo cada semana sin esperas entre personas |
