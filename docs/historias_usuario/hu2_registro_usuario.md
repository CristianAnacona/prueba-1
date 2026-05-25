# Historia de Usuario: Registro de Nuevo Usuario

**ID:** HU2  
**Prioridad:** Alta  
**Estimación:** 3 Puntos  

---

## Descripción
**Como** un visitante del sitio  
**Quiero** crear una cuenta nueva proporcionando mi nombre, correo electrónico y una contraseña segura  
**Para** poder registrar mis propias tareas y guardar mi información en el sistema  

---

## Criterios de Aceptación

### Escenario 1: Registro exitoso
* **Dado que** estoy en la página de registro  
* **Cuando** completo todos los campos obligatorios con datos válidos y hago clic en "Registrarse"  
* **Entonces** el sistema debe crear mi cuenta, mostrar un mensaje de éxito y redirigirme a la pantalla de inicio de sesión o iniciar sesión automáticamente.  

### Escenario 2: Correo electrónico ya registrado
* **Dado que** estoy en la página de registro  
* **Cuando** intento registrarme con un correo electrónico que ya existe en el sistema  
* **Entonces** el sistema debe mostrar un mensaje de error indicando que el correo ya está en uso y sugerir iniciar sesión.  

### Escenario 3: Contraseña no cumple con los requisitos de seguridad
* **Dado que** estoy en la página de registro  
* **Cuando** ingreso una contraseña que no cumple con el formato requerido (ej. menos de 8 caracteres o sin números)  
* **Entonces** el sistema debe mostrar un mensaje de error específico indicando los requisitos de seguridad necesarios.  

---

## Detalles de Diseño e Implementación
- **Campos del formulario:**
  - Nombre completo (input tipo `text`, requerido)
  - Correo electrónico (input tipo `email`, requerido)
  - Contraseña (input tipo `password`, requerido)
  - Confirmar contraseña (input tipo `password`, requerido)
- **Requisitos de la contraseña:**
  - Mínimo 8 caracteres, al menos una letra mayúscula, una minúscula y un número.
