# EduHub

Plataforma educativa para gestionar tareas, entregas y calificaciones. Proyecto intermodular de 2º DAW, IES San Vicente, curso 2026-2027.

## 1. Los documentos

- `AGENTS.md`: normas para la IA; la IA lo lee sola.
- `docs/spec.md`: cómo funciona la aplicación.
- `docs/plan.md`: las etapas del proyecto en orden.
- `docs/hitos-comunes.md`: tareas que hacemos entre todos.
- `docs/hitos-independientes.md`: tareas de cada uno.

## 2. Cómo se conectan

El plan lleva a las tareas, cada tarea indica qué cumplir de `spec.md`, y la IA entra por `AGENTS.md`.

```text
   Personas                          IA
      │                              │
      ▼                              ▼
 docs/plan.md                    AGENTS.md
      │ divide cada etapa en tareas   │
      ▼                              │
 docs/hitos-*.md  ◄──── consulta ────┤
      │ cada tarea remite a sus apartados
      ▼                              │
 docs/spec.md     ◄──── consulta ────┘
```

## 3. Para empezar (una vez)

1. Cada uno lee los documentos y apunta sus dudas.
2. Nos reunimos, resolvemos las dudas y nos repartimos las tareas.
3. Cada uno crea su propia rama en GitHub, a partir de `develop`.

## 4. En cada tarea

1. Elige una tarea de los archivos de hitos y avisa al equipo de que la coges.
2. Antes de empezar, actualiza tu rama con lo último que haya en `develop`.
3. Pídele a la IA que haga la tarea («Haz la tarea HI-10 según docs/spec.md») y revisa lo que haga.
4. Cuando funcione, marca la tarea como hecha en su archivo de hitos.
5. Sube los cambios a tu rama.
6. Pide en GitHub que tu rama se una a `develop` (Pull Request).
7. Un compañero lo revisa y, si está bien, lo une.
8. Al terminar cada etapa del plan, la persona encargada pasa `develop` a `main`.
