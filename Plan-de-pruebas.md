# Caso de Prueba para la Historia de Usuario
## Aplicación de Software

**Tester:**  
**Versión de lanzamiento:** 1.0  
**Fecha:**  

## Información de Prueba
- **Caso de uso:**  
- **Pre-requisitos:**  
- **Código:**  
- **Dependencias:**  

## Escenarios de Pruebas

### Escenario No.1: Registrar Usuario
- **Descripción:** Verificar que un nuevo usuario puede registrarse correctamente en el sistema.
- **Precondiciones:** El usuario no debe estar registrado previamente en el sistema.
- **Pasos de la prueba:**
  1. Ir a la página de registro de usuarios.
  2. Ingresar los datos requeridos (correo electrónico, contraseña).
  3. Presionar el botón "Registrar".
- **Resultado esperado:** El sistema crea la cuenta del usuario y lo redirige a la página de inicio de sesión o al dashboard principal con un mensaje de confirmación.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.2: Iniciar Sesión
- **Descripción:** Verificar que un usuario registrado puede iniciar sesión exitosamente.
- **Precondiciones:** El usuario debe estar registrado en el sistema.
- **Pasos de la prueba:**
  1. Ir a la página de inicio de sesión.
  2. Ingresar el nombre de usuario y contraseña válidos.
  3. Presionar el botón "Iniciar sesión".
- **Resultado esperado:** El usuario es redirigido al dashboard principal.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.3: Cerrar Sesión
- **Descripción:** Verificar que un usuario puede cerrar sesión.
- **Precondiciones:** El usuario debe estar autenticado en el sistema.
- **Pasos de la prueba:**
  1. Iniciar sesión con un usuario válido.
  2. Ir al menú de usuario y seleccionar "Cerrar sesión".
  3. Confirmar la acción.
- **Resultado esperado:** El sistema cierra la sesión y redirige a la página de inicio.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.4: Buscar disponibilidad de habitaciones
- **Descripción:** Verificar la funcionalidad de búsqueda de habitaciones disponibles.
- **Precondiciones:** Deben existir habitaciones disponibles en la base de datos.
- **Pasos de la prueba:**
  1. Ir a la sección de búsqueda de habitaciones.
  2. Ingresar fechas de entrada y salida.
  3. Presionar "Buscar".
- **Resultado esperado:** El sistema muestra las habitaciones disponibles para las fechas seleccionadas.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.5: Aplicar filtros adicionales en búsqueda de habitaciones
- **Descripción:** Verificar que los filtros de búsqueda se aplican correctamente.
- **Precondiciones:** Deben existir habitaciones con diferentes características.
- **Pasos de la prueba:**
  1. Iniciar una búsqueda de habitaciones.
  2. Aplicar filtros (e.g., precio, tipo de cama).
  3. Presionar "Aplicar filtros".
- **Resultado esperado:** El sistema muestra solo las habitaciones que cumplen con los filtros seleccionados.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.6: Realizar reservas
- **Descripción:** Verificar que el usuario puede realizar una reserva.
- **Precondiciones:** El usuario debe estar autenticado y debe haber habitaciones disponibles.
- **Pasos de la prueba:**
  1. Iniciar sesión en el sistema.
  2. Buscar disponibilidad de habitaciones.
  3. Seleccionar una habitación y proceder a la reserva.
  4. Completar los datos de la reserva.
- **Resultado esperado:**  
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.7: Ingresar datos adicionales en una reserva
- **Descripción:** Verificar que el usuario puede ingresar datos adicionales durante la reserva.
- **Precondiciones:** El usuario debe estar autenticado y en proceso de realizar una reserva.
- **Pasos de la prueba:**
  1. Durante el proceso de reserva, ingresar datos adicionales (e.g., preferencias de cama, hora de llegada).
  2. Completar la reserva.
- **Resultado esperado:** Los datos adicionales se guardan correctamente junto con la reserva.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.8: Gestionar reservas existentes
- **Descripción:** Verificar que el usuario puede visualizar y modificar sus reservas.
- **Precondiciones:** El usuario debe haber realizado reservas previamente.
- **Pasos de la prueba:**
  1. Iniciar sesión en el sistema.
  2. Ir a la sección de "Mis Reservas".
  3. Seleccionar una reserva existente y modificarla.
- **Resultado esperado:** El sistema muestra las reservas existentes y permite realizar modificaciones.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  

---

### Escenario No.9: Listar sitios y atracciones cercanas
- **Descripción:** Verificar que el sistema muestra correctamente sitios y atracciones cercanas a la ubicación del hotel.
- **Precondiciones:** La ubicación del hotel debe estar registrada en el sistema.
- **Pasos de la prueba:**
  1. Ir a la página de detalles de una reserva.
  2. Seleccionar "Sitios cercanos".
- **Resultado esperado:** El sistema muestra una lista de sitios y atracciones cercanas al hotel.
- **Resultado obtenido:**  
- **Calificación:**  
- **Observaciones:**  
