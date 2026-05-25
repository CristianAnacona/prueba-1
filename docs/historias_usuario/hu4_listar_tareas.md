# Historia de Usuario: Visualizar y Filtrar Tareas

**ID:** HU4  
**Prioridad:** Alta  
**Estimación:** 3 Puntos  

---

## Descripción
**Como** un usuario autenticado  
**Quiero** ver una lista de todas mis tareas creadas, pudiendo filtrarlas por su estado (Todas, Pendientes, Completadas)  
**Para** tener una visión clara de mis actividades pendientes y realizadas  

---

## Criterios de Aceptación

### Escenario 1: Visualización de lista vacía
* **Dado que** he iniciado sesión y no tengo tareas creadas en mi cuenta  
* **Cuando** ingreso a la pantalla principal  
* **Entonces** el sistema debe mostrar un mensaje amigable indicando que aún no tengo tareas (ej. "¡No tienes tareas pendientes! Crea una para empezar.").  

### Escenario 2: Listar tareas existentes
* **Dado que** tengo tareas guardadas en mi cuenta  
* **Cuando** ingreso a la pantalla principal  
* **Entonces** el sistema debe listar todas mis tareas mostrando su título, fecha límite y estado.  

### Escenario 3: Filtrar tareas por estado
* **Dado que** tengo una mezcla de tareas completadas y pendientes  
* **Cuando** selecciono el filtro "Pendientes" o "Completadas"  
* **Entonces** la lista debe actualizarse para mostrar únicamente las tareas que correspondan al estado seleccionado.  

---

## Detalles de Diseño e Implementación
- **UI Componentes:**
  - Barra de filtros: Botones o pestañas para "Todas", "Pendientes", "Completadas".
  - Tarjeta de tarea (Task Card):
    - Título tachado o con estilo opaco si está completada.
    - Indicador visual si la fecha límite está vencida (ej. color rojo).
