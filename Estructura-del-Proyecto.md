# Estructura del proyecto

Angular 22, una carpeta por componente (estilo de la clase) y modelos aparte.

```
src/app/
├── login/
├── layout/            (header + sidebar + barra inferior móvil)
├── dashboard/
├── exercises/
├── routines/
├── calendar/
├── profile/
├── timer/
├── metric-card/
├── models/
│   ├── exercise.ts
│   ├── routine.ts
│   ├── workout.ts
│   └── user.ts
├── app.config.ts
├── app.routes.ts
├── app.html
├── app.scss
└── app.ts
```

## Cuándo crear un componente

Solo si cumple al menos una de estas condiciones:
1. Es una pantalla con su propia ruta.
2. Se repite en dos o más lugares.
3. Tiene su propia lógica o estado.

Un botón o una card son solo HTML con clases de Tailwind y no necesitan componente.

## Posibles ampliaciones
- `exercise-form`: formulario de crear/editar, cuando se implemente el CRUD.
- Servicios: `auth`, `exercises`, `routines` y `theme`.
