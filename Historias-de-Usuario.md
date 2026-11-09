# Historias de usuario

Prioridad según MoSCoW: **Must** (imprescindible), **Should** (importante), **Could** (deseable). Cada historia tiene su issue en el repositorio, con la misma numeración.

## Resumen

| ID | Historia | Épica | Prioridad | Sprint |
|---|---|---|---|---|
| HU-01 | Registrarme | Autenticación | Must | 1 |
| HU-02 | Iniciar sesión | Autenticación | Must | 1 |
| HU-03 | Cerrar sesión | Autenticación | Must | 1 |
| HU-04 | Ver mis métricas de la semana | Dashboard | Must | 2 |
| HU-05 | Ver mi progreso en una gráfica | Dashboard | Should | 2 |
| HU-06 | Ver mis últimos entrenamientos | Dashboard | Must | 2 |
| HU-07 | Ver mi lista de ejercicios | Ejercicios | Must | 3 |
| HU-08 | Crear un ejercicio | Ejercicios | Must | 3 |
| HU-09 | Editar un ejercicio | Ejercicios | Must | 3 |
| HU-10 | Eliminar un ejercicio | Ejercicios | Must | 3 |
| HU-11 | Buscar y filtrar ejercicios | Ejercicios | Should | 3 |
| HU-12 | Ver mis rutinas por día | Rutinas | Must | 4 |
| HU-13 | Crear una rutina | Rutinas | Must | 4 |
| HU-14 | Ver el detalle de una rutina | Rutinas | Should | 4 |
| HU-15 | Editar o eliminar una rutina | Rutinas | Should | 4 |
| HU-16 | Ver mi calendario mensual | Calendario | Should | 5 |
| HU-17 | Ver el detalle de un día | Calendario | Should | 5 |
| HU-18 | Ver y editar mi perfil | Perfil | Should | 5 |
| HU-19 | Ver mis estadísticas generales | Perfil | Could | 5 |
| HU-20 | Usar un cronómetro | Cronómetro | Should | 6 |
| HU-21 | Usar un temporizador de descanso | Cronómetro | Should | 6 |
| HU-22 | Cambiar entre modo oscuro y claro | Apariencia | Could | 6 |

## Épica: Autenticación

### HU-01: Registrarme
**Como** visitante, **quiero** crear una cuenta con mi nombre, correo y contraseña, **para** guardar mi progreso.

Criterios de aceptación:
- Se validan los campos obligatorios y el formato del correo
- La contraseña exige mínimo 8 caracteres
- Los errores se muestran junto a cada campo
- Al registrarme entro al dashboard

Prioridad: Must · Requisitos: RF-01, RF-09

### HU-02: Iniciar sesión
**Como** usuario, **quiero** iniciar sesión con mi correo y contraseña, **para** acceder a mis datos.

Criterios de aceptación:
- Con credenciales válidas voy al dashboard
- Con credenciales inválidas veo un mensaje claro de error
- Las rutas internas no son accesibles sin sesión

Prioridad: Must · Requisitos: RF-02, RF-03

### HU-03: Cerrar sesión
**Como** usuario, **quiero** cerrar sesión, **para** proteger mi cuenta en un equipo compartido.

Criterios de aceptación:
- Al cerrar sesión vuelvo al login
- Tras cerrar sesión no puedo volver con el botón Atrás

Prioridad: Must · Requisitos: RF-02

## Épica: Dashboard

### HU-04: Ver mis métricas de la semana
**Como** usuario, **quiero** ver cuántos entrenamientos hice esta semana, mis calorías quemadas y mi racha de días, **para** saber cómo voy.

Criterios de aceptación:
- Se muestran tres tarjetas: entrenamientos, calorías y racha
- La tarjeta de entrenamientos indica el avance frente a la meta semanal

Prioridad: Must · Requisitos: RF-04

### HU-05: Ver mi progreso en una gráfica
**Como** usuario, **quiero** ver una gráfica del peso levantado por fecha, **para** comprobar si estoy mejorando.

Criterios de aceptación:
- La gráfica muestra el peso levantado en el tiempo
- Puedo cambiar el rango (30 o 90 días)
- Sin datos, aparece un mensaje que me invita a registrar un entrenamiento

Prioridad: Should · Requisitos: RF-05

### HU-06: Ver mis últimos entrenamientos
**Como** usuario, **quiero** ver una lista con mis entrenamientos recientes, **para** recordar lo que hice.

Criterios de aceptación:
- Cada elemento muestra nombre, fecha, duración y volumen total
- Se muestran los 5 más recientes

Prioridad: Must · Requisitos: RF-06

## Épica: Ejercicios

### HU-07: Ver mi lista de ejercicios
**Como** usuario, **quiero** ver mis ejercicios en una tabla (o cards en móvil), **para** consultarlos rápido.

Criterios de aceptación:
- Cada ejercicio muestra nombre, grupo muscular, series × reps y peso
- Sin ejercicios, se muestra un estado vacío con la acción "Nuevo ejercicio"
- En móvil se muestran como cards

Prioridad: Must · Requisitos: RF-07, RF-21

### HU-08: Crear un ejercicio
**Como** usuario, **quiero** crear un ejercicio con nombre, grupo muscular, series, repeticiones, peso y notas, **para** tenerlo disponible en mis rutinas.

Criterios de aceptación:
- El formulario se abre en un panel lateral
- Nombre, grupo, series y repeticiones son obligatorios
- Series y repeticiones son enteros mayores que 0
- Al guardar, el ejercicio aparece en la lista

Prioridad: Must · Requisitos: RF-07, RF-08, RF-09

### HU-09: Editar un ejercicio
**Como** usuario, **quiero** modificar un ejercicio existente, **para** corregir o actualizar sus datos.

Criterios de aceptación:
- El panel se abre con los datos actuales
- Al guardar, la lista se actualiza

Prioridad: Must · Requisitos: RF-07, RF-09

### HU-10: Eliminar un ejercicio
**Como** usuario, **quiero** eliminar un ejercicio, **para** mantener mi lista ordenada.

Criterios de aceptación:
- Se pide confirmación antes de borrar
- Si el ejercicio está en una rutina, se avisa

Prioridad: Must · Requisitos: RF-07, RF-20

### HU-11: Buscar y filtrar ejercicios
**Como** usuario, **quiero** buscar por nombre y filtrar por grupo muscular, **para** encontrar un ejercicio sin recorrer toda la lista.

Criterios de aceptación:
- La lista se actualiza mientras escribo
- Puedo combinar búsqueda y filtro

Prioridad: Should · Requisitos: RF-10

## Épica: Rutinas

### HU-12: Ver mis rutinas por día
**Como** usuario, **quiero** ver mis rutinas organizadas por día de la semana, **para** saber qué me toca entrenar.

Criterios de aceptación:
- Se muestra una card por rutina con su día y cantidad de ejercicios
- Sin rutinas, se muestra un estado vacío

Prioridad: Must · Requisitos: RF-11, RF-21

### HU-13: Crear una rutina
**Como** usuario, **quiero** crear una rutina asignándole un día y varios ejercicios, **para** planificar mi semana.

Criterios de aceptación:
- El nombre y el día son obligatorios
- Debe tener al menos un ejercicio

Prioridad: Must · Requisitos: RF-11, RF-12

### HU-14: Ver el detalle de una rutina
**Como** usuario, **quiero** abrir una rutina y ver sus ejercicios, **para** seguirla durante el entrenamiento.

Criterios de aceptación:
- Se listan los ejercicios con series, repeticiones y peso

Prioridad: Should · Requisitos: RF-11

### HU-15: Editar o eliminar una rutina
**Como** usuario, **quiero** modificar o borrar una rutina, **para** adaptarla a mi plan actual.

Criterios de aceptación:
- Puedo editar nombre, día y ejercicios
- Se pide confirmación antes de eliminar

Prioridad: Should · Requisitos: RF-11, RF-20

## Épica: Calendario

### HU-16: Ver mi calendario mensual
**Como** usuario, **quiero** ver un calendario del mes con los días que entrené, **para** ver mi constancia.

Criterios de aceptación:
- Los días con entrenamiento se marcan en verde neón
- Puedo cambiar de mes

Prioridad: Should · Requisitos: RF-13

### HU-17: Ver el detalle de un día
**Como** usuario, **quiero** seleccionar un día y ver lo que entrené, **para** revisar mi historial.

Criterios de aceptación:
- Un panel lateral muestra los entrenamientos del día
- Si no hubo entrenamiento, el panel lo indica

Prioridad: Should · Requisitos: RF-14

## Épica: Perfil

### HU-18: Ver y editar mi perfil
**Como** usuario, **quiero** ver y editar mi nombre, peso, altura y objetivo, **para** mantener mis datos al día.

Criterios de aceptación:
- El perfil se muestra en modo lectura con un botón "Editar"
- Peso y altura aceptan solo valores positivos

Prioridad: Should · Requisitos: RF-15

### HU-19: Ver mis estadísticas generales
**Como** usuario, **quiero** ver mis estadísticas acumuladas (total de entrenamientos, mejor racha, volumen total), **para** sentir que avanzo.

Criterios de aceptación:
- Se muestran total de entrenamientos, mejor racha y volumen total

Prioridad: Could · Requisitos: RF-16

## Épica: Cronómetro

### HU-20: Usar un cronómetro
**Como** usuario, **quiero** un cronómetro con iniciar, pausar y reiniciar, **para** medir la duración de mi entrenamiento.

Criterios de aceptación:
- El cronómetro muestra horas, minutos y segundos en tamaño grande
- Los botones iniciar, pausar y reiniciar funcionan

Prioridad: Should · Requisitos: RF-17

### HU-21: Usar un temporizador de descanso
**Como** usuario, **quiero** un temporizador de descanso entre series con tiempo configurable, **para** respetar mis pausas.

Criterios de aceptación:
- Puedo elegir la duración del descanso
- Al terminar hay un aviso visual (y sonoro opcional)

Prioridad: Should · Requisitos: RF-18

## Épica: Apariencia

### HU-22: Cambiar entre modo oscuro y claro
**Como** usuario, **quiero** alternar entre modo oscuro y claro, **para** usar la app cómodamente en distintos entornos.

Criterios de aceptación:
- El modo oscuro es el predeterminado
- Mi elección se recuerda al volver

Prioridad: Could · Requisitos: RF-19
