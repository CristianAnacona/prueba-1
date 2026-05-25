# Historia de Usuario: Inicio de Sesión (Login)

**ID:** HU1  
**Prioridad:** Alta  
**Estimación:** 3 Puntos  

---

## Descripción
**Como** un usuario registrado  
**Quiero** ingresar mis credenciales (correo electrónico y contraseña) en la plataforma  
**Para** acceder de manera segura a mi lista de tareas y configuraciones personales  

---

## Criterios de Aceptación

### Escenario 1: Inicio de sesión exitoso
* **Dado que** estoy en la página de inicio de sesión y tengo una cuenta activa  
* **Cuando** ingreso mi correo electrónico válido y mi contraseña correcta, y hago clic en "Iniciar Sesión"  
* **Entonces** el sistema debe autenticarme y redirigirme a la pantalla principal del gestor de tareas.  

### Escenario 2: Intento con credenciales incorrectas
* **Dado que** estoy en la página de inicio de sesión  
* **Cuando** ingreso un correo o contraseña incorrectos y hago clic en "Iniciar Sesión"  
* **Entonces** el sistema debe mostrar un mensaje de error claro indicando que las credenciales son incorrectas y permanecer en la misma página.  

### Escenario 3: Validación de campos vacíos
* **Dado que** estoy en la página de inicio de sesión  
* **Cuando** intento hacer clic en "Iniciar Sesión" sin haber completado alguno de los campos obligatorios  
* **Entonces** el sistema debe mostrar una validación visual indicando qué campos son requeridos.  

---

## Detalles de Diseño e Implementación
- **Campos del formulario:**
  - Correo electrónico (input tipo `email`, requerido)
  - Contraseña (input tipo `password`, requerido)
- **Seguridad:**
  - Ocultar la contraseña al escribir.
  - Almacenar el token de sesión (como JWT) en `localStorage` o `sessionStorage` para mantener la sesión activa.
