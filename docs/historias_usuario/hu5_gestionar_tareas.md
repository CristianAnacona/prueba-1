# Historia de Usuario: Modificar y Eliminar Tareas

**ID:** HU5  
**Prioridad:** Alta  
**Estimación:** 3 Puntos  

---

## Descripción
**Como** un usuario autenticado  
**Quiero** poder editar los detalles de una tarea existente o eliminarla permanentemente  
**Para** mantener mi lista de tareas actualizada y libre de elementos innecesarios  

---

## Criterios de Aceptación

### Escenario 1: Marcar tarea como completada rápidamente
* **Dado que** veo una tarea en mi lista  
* **Cuando** hago clic en la casilla de verificación (checkbox) al lado del título  
* **Entonces** el sistema debe alternar el estado de la tarea (de "Pendiente" a "Completada" o viceversa) y actualizar la vista de forma inmediata.  

### Escenario 2: Modificar los detalles de una tarea
* **Dado que** veo una tarea en mi lista y hago clic en "Editar"  
* **Cuando** cambio el título, descripción o fecha límite y presiono "Guardar Cambios"  
* **Entonces** el sistema debe actualizar la información en la base de datos y reflejar los cambios en la lista.  

### Escenario 3: Eliminar una tarea con confirmación
* **Dado que** quiero borrar una tarea de mi lista y hago clic en "Eliminar"  
* **Cuando** el sistema me pide confirmar la eliminación y selecciono "Sí, eliminar"  
* **Entonces** la tarea debe ser removida de la base de datos y de la pantalla de forma permanente.  

---

## Detalles de Diseño e Implementación
- **Flujos:**
  - **Edición:** Puede ser mediante un modal o una vista dedicada que reutilice el formulario de creación de tareas.
  - **Eliminación:** Mostrar un cuadro de diálogo de confirmación para evitar borrados accidentales.
