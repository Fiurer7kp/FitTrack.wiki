# Requisitos no funcionales

## Usabilidad

| ID | Requisito |
|---|---|
| RNF-01 | Modo oscuro por defecto, estilo minimalista y acentos en verde neón. |
| RNF-02 | Las tareas principales (registrar un ejercicio, consultar el dashboard) se completan en pocos pasos. |
| RNF-03 | Los mensajes de error son claros y dicen cómo corregir el problema. |

## Diseño y responsive

| ID | Requisito |
|---|---|
| RNF-04 | Diseño mobile-first, adaptado desde 360 px de ancho. |
| RNF-05 | En móvil la navegación es una barra inferior; en escritorio, un sidebar. |
| RNF-06 | Se respeta la identidad visual: paleta definida y tipografías Poppins (títulos) e Inter (cuerpo). |

## Accesibilidad

| ID | Requisito |
|---|---|
| RNF-07 | Contraste de texto y fondo según WCAG 2.1 nivel AA (mínimo 4.5:1 en texto normal). |
| RNF-08 | Todos los campos tienen `label`; todo es operable con teclado y con foco visible. |
| RNF-09 | Modales y paneles se cierran con Esc y usan atributos ARIA adecuados. |
| RNF-10 | Íconos y gráficas tienen alternativa de texto. |

## Rendimiento

| ID | Requisito |
|---|---|
| RNF-11 | La carga inicial tarda menos de 3 segundos en una conexión estándar. |
| RNF-12 | Las pantallas se cargan de forma diferida (lazy loading) por ruta. |
| RNF-13 | Las interacciones responden en menos de 100 ms. |

## Compatibilidad

| ID | Requisito |
|---|---|
| RNF-14 | Funciona en las últimas dos versiones de Chrome, Firefox, Edge y Safari. |

## Mantenibilidad

| ID | Requisito |
|---|---|
| RNF-15 | Angular 22 con componentes standalone y TypeScript en modo estricto. |
| RNF-16 | Una carpeta por componente y modelos en `models/`. |
| RNF-17 | Colores y fuentes definidos una sola vez como tokens de Tailwind. |
| RNF-18 | Commits convencionales (`feat:`, `fix:`, `docs:`) y ramas `main`, `develop` y `feature/*`. |

## Seguridad y datos

| ID | Requisito |
|---|---|
| RNF-19 | La contraseña no se muestra en texto plano ni se guarda sin protección. |
| RNF-20 | Todos los datos de formularios se validan antes de guardarse. |
| RNF-21 | Los datos se guardan en `localStorage` y deben poder migrarse a una API sin reescribir las pantallas. |

> El login de esta versión es simulado porque no hay backend. La seguridad real de la autenticación se resolverá cuando exista una API.
