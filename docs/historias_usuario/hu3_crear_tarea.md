# Historia de Usuario: Crear una Nueva Tarea

**ID:** HU3  
**Prioridad:** Alta  
**Estimación:** 2 Puntos  

---

## Descripción
**Como** un usuario autenticado  
**Quiero** agregar una nueva tarea especificando un título, una descripción opcional y una fecha límite  
**Para** organizar mis actividades y tener un seguimiento de mis pendientes  

---

## Criterios de Aceptación

### Escenario 1: Creación exitosa de tarea
* **Dado que** he iniciado sesión y estoy en la pantalla principal  
* **Cuando** hago clic en "Nueva Tarea", completo el título de forma obligatoria y presiono "Guardar"  
* **Entonces** el sistema debe agregar la tarea a mi lista y mostrar un mensaje de confirmación de creación exitosa.  

### Escenario 2: Intentar crear una tarea sin título
* **Dado que** estoy en el formulario de creación de tarea  
* **Cuando** dejo el campo "Título" vacío e intento guardar la tarea  
* **Entonces** el sistema debe impedir el guardado y mostrar una advertencia indicando que el título es obligatorio.  

### Escenario 3: Cancelar la creación de tarea
* **Dado que** estoy en el formulario de creación de tarea  
* **Cuando** hago clic en el botón "Cancelar"  
* **Entonces** el sistema debe cerrar el formulario o volver a la pantalla principal sin guardar ningún dato.  

---

## Detalles de Diseño e Implementación
- **Campos del formulario:**
  - Título (input tipo `text`, requerido, máx 100 caracteres)
  - Descripción (textarea, opcional, máx 500 caracteres)
  - Fecha límite (input tipo `date`, opcional, no debe permitir fechas pasadas)
  - Estado inicial: Por defecto, toda tarea nueva inicia en estado "Pendiente".
