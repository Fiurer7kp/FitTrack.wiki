# Identidad visual y UX

## Logo
Una mancuerna cuyo mango se convierte en una línea de gráfica ascendente.

## Paleta

| Color | Hex | Uso |
|---|---|---|
| Negro principal | `#0F0F0F` | Fondo de la app, campos de formulario |
| Verde neón | `#39FF14` | Acento: botón principal, elemento activo, gráfica, días con entrenamiento |
| Gris oscuro | `#1A1A1A` | Cards, sidebar, paneles |
| Gris medio | `#2D2D2D` | Bordes, divisores, barras de progreso |
| Blanco | `#FFFFFF` | Texto principal |
| Rojo alerta | `#FF3B30` | Errores y acciones destructivas |

## Tipografía
- **Poppins** (500, 600, 700): títulos y cifras.
- **Inter** (400, 500, 600): cuerpo, formularios y tablas.

## Componentes reutilizables

| Componente | Descripción |
|---|---|
| Botón principal | Fondo verde neón, texto negro, esquinas redondeadas |
| Botón secundario | Borde gris medio, texto claro |
| Card | Fondo `#1A1A1A`, borde `#2D2D2D` |
| Input | Fondo negro, borde gris; en foco, borde verde neón |
| Panel lateral / modal | Se cierra con Esc, fondo oscurecido |
| Badge | Grupo muscular, fondo verde neón al 10 % |
| Tarjeta de métrica | Cifra grande + etiqueta + dato de contexto |

## Recomendaciones de UX

**Jerarquía visual**
- Un solo botón verde neón por pantalla (la acción principal).
- Las cifras clave van en Poppins grande; las etiquetas, en gris claro.
- El verde neón se reserva para lo que importa: progreso, acción principal y estado activo.

**Espaciado**
- Escala de múltiplos de 4 px (Tailwind: 4, 6, 8).
- Cards con padding de 20 px; separación de 16 a 24 px entre cards.

**Accesibilidad**
- Contraste mínimo 4.5:1; el verde neón sobre negro lo cumple de sobra.
- No depender solo del color: los errores llevan texto, no solo rojo.
- Foco visible en todos los elementos interactivos; `label` en cada campo.

**Responsive (mobile-first)**
- Móvil: barra de navegación inferior, tabla de ejercicios convertida en cards.
- Escritorio (a partir de `lg`): sidebar fijo de 240 px.
- Métricas: 1 columna en móvil, 3 en pantallas `sm` o mayores.

## Maqueta
El archivo `fittrack-maqueta.html` contiene la maqueta navegable de Login, Dashboard y Ejercicios.
