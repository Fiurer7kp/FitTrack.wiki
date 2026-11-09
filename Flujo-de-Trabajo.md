# Flujo de trabajo

## Ramas
- `main`: versión estable.
- `develop`: integración.
- `feature/<nombre>`: una por historia o pantalla (por ejemplo `feature/login`).

## Commits convencionales
- `feat:` nueva funcionalidad
- `fix:` corrección
- `docs:` documentación
- `style:` formato o estilos
- `refactor:` cambio interno sin alterar el comportamiento
- `chore:` configuración y mantenimiento

Ejemplo: `feat: agregar formulario de ejercicios (#8)`.

## Issues
Cada historia de usuario tiene un issue con el mismo ID (`HU-01`, `HU-02`...).

**Etiquetas**
- Tipo: `historia-de-usuario`, `tecnica`
- Prioridad: `must`, `should`, `could`
- Épica: `auth`, `dashboard`, `ejercicios`, `rutinas`, `calendario`, `perfil`, `cronometro`, `apariencia`

**Hitos**
0. Base del proyecto
1. Autenticación
2. Dashboard
3. Ejercicios
4. Rutinas
5. Calendario y perfil
6. Cronómetro y apariencia

## Cierre de issues
Al abrir un Pull Request, incluir `Closes #N` en la descripción para que el issue se cierre al hacer merge.

## Definición de terminado
- Cumple todos los criterios de aceptación del issue.
- Se ve bien en móvil y en escritorio.
- Compila sin errores (`ng build`).
- Sin colores ni fuentes fuera de los tokens definidos.
