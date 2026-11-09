# FitTrack

> Tu progreso, tu mejor versión.

FitTrack es una aplicación web tipo dashboard (SPA) que centraliza el registro y seguimiento del entrenamiento físico. Permite registrar ejercicios, armar rutinas, ver el calendario de entrenamientos y visualizar el progreso de forma simple y motivadora.

**Público objetivo:** jóvenes de 18 a 35 años que entrenan en gimnasio o en casa, de 3 a 5 veces por semana.

## Contenido de la wiki

- [Historias de usuario](Historias-de-Usuario)
- [Requisitos funcionales](Requisitos-Funcionales)
- [Requisitos no funcionales](Requisitos-No-Funcionales)
- [Identidad visual y UX](Identidad-Visual-y-UX)
- [Estructura del proyecto](Estructura-del-Proyecto)
- [Flujo de trabajo](Flujo-de-Trabajo)

## Tecnologías

| Área | Tecnología |
|---|---|
| Framework | Angular 22 (componentes standalone, signals) |
| Estilos | Tailwind CSS v4 + SCSS |
| Datos | `localStorage` (sin backend en esta versión) |
| Control de versiones | Git y GitHub (Issues, hitos y wiki) |

## Alcance de esta versión

Frontend con datos de ejemplo y persistencia local. El login es simulado. Quedan fuera: backend, base de datos, app móvil nativa, funciones sociales e integración con dispositivos.

## Pantallas

1. Login y registro
2. Dashboard
3. Ejercicios (CRUD)
4. Rutinas
5. Calendario
6. Perfil
7. Cronómetro y temporizador de descanso
