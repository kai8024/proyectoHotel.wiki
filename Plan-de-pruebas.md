# Plan de Pruebas para la Aplicación de Reserva y Gestión de un Hotel

## 1. Objetivo del Plan de Pruebas
El objetivo de este plan de pruebas es validar que la aplicación de reserva y gestión de habitaciones de hotel funcione correctamente de acuerdo con los requisitos funcionales y no funcionales. Las pruebas cubrirán todas las funcionalidades principales, como registro de usuarios, inicio/cierre de sesión, búsqueda de disponibilidad, gestión de reservas, pagos, y visualización de atracciones cercanas.

## 2. Alcance de las Pruebas
El plan de pruebas abarca las siguientes funcionalidades de la aplicación:
- Registro de usuario
- Inicio y cierre de sesión
- Búsqueda de disponibilidad de habitaciones
- Aplicación de filtros en la búsqueda
- Creación, modificación y cancelación de reservas
- Gestión de pagos
- Visualización de sitios turísticos cercanos
- Seguridad y pruebas de estrés

## 3. Tipos de Pruebas
- **Pruebas Funcionales**: Verificar que todas las características de la aplicación funcionen según lo esperado.
- **Pruebas de UI**: Comprobar que la interfaz gráfica de usuario (GUI) sea amigable y funcional.
- **Pruebas de Rendimiento**: Asegurar que el sistema maneje múltiples usuarios simultáneamente sin degradación del rendimiento.
- **Pruebas de Seguridad**: Verificar que la aplicación proteja adecuadamente la información del usuario.
- **Pruebas de Integración**: Asegurar que los módulos se integren correctamente y funcionen bien juntos.
- **Pruebas de Regresión**: Comprobar que los cambios no rompan funcionalidades existentes.

---

## 4. Casos de Prueba

### 4.1 Registro de Usuario (RQ-01)
- **ID**: TC-01
- **Descripción**: Verificar que un usuario pueda registrarse correctamente con su nombre, correo electrónico y contraseña.
- **Precondición**: La página de registro está accesible.
- **Entradas**: Nombre, correo electrónico, contraseña.
- **Pasos**:
  1. Navegar a la pantalla de registro.
  2. Ingresar datos válidos en los campos de nombre, correo electrónico y contraseña.
  3. Hacer clic en el botón de "Registrarse".
- **Resultado Esperado**: El usuario se registra con éxito, y su información se almacena en la base de datos.
- **Resultado Alternativo**: Si los datos son inválidos o el correo ya está registrado, se muestra un mensaje de error apropiado.

### 4.2 Inicio de Sesión (RQ-02)
- **ID**: TC-02
- **Descripción**: Verificar que un usuario registrado pueda iniciar sesión correctamente con su correo electrónico y contraseña.
- **Precondición**: El usuario ya está registrado.
- **Entradas**: Correo electrónico, contraseña.
- **Pasos**:
  1. Navegar a la pantalla de inicio de sesión.
  2. Ingresar el correo electrónico y la contraseña correctos.
  3. Hacer clic en "Iniciar sesión".
- **Resultado Esperado**: El usuario accede al sistema con éxito.
- **Resultado Alternativo**: Si las credenciales son incorrectas, se muestra un mensaje de error.

### 4.3 Cierre de Sesión (RQ-03)
- **ID**: TC-03
- **Descripción**: Verificar que un usuario pueda cerrar sesión correctamente.
- **Precondición**: El usuario está autenticado.
- **Pasos**:
  1. Hacer clic en el botón de "Cerrar sesión" en la pantalla principal.
- **Resultado Esperado**: El usuario es redirigido a la pantalla de inicio de sesión.

### 4.4 Búsqueda de Disponibilidad de Habitaciones (RQ-04)
- **ID**: TC-04
- **Descripción**: Verificar que los usuarios puedan buscar habitaciones disponibles para un rango de fechas.
- **Precondición**: La base de datos tiene habitaciones disponibles para reservar.
- **Entradas**: Fechas de entrada y salida.
- **Pasos**:
  1. Navegar a la pantalla de búsqueda de disponibilidad.
  2. Ingresar las fechas de entrada y salida.
  3. Hacer clic en "Buscar".
- **Resultado Esperado**: La aplicación muestra las habitaciones disponibles, ordenadas por precio.
- **Resultado Alternativo**: Si no hay habitaciones disponibles, se muestra un mensaje indicando que no hay resultados.

### 4.5 Filtros en Búsqueda de Habitaciones (RQ-05)
- **ID**: TC-05
- **Descripción**: Verificar que los filtros funcionen correctamente en la búsqueda de habitaciones.
- **Precondición**: La búsqueda básica de disponibilidad ya fue realizada.
- **Entradas**: Filtros de personas y ubicación.
- **Pasos**:
  1. Aplicar los filtros de número de personas y ubicación del hotel.
  2. Hacer clic en "Filtrar".
- **Resultado Esperado**: Las habitaciones filtradas se muestran según los criterios seleccionados.

### 4.6 Creación de Reservas (RQ-06)
- **ID**: TC-06
- **Descripción**: Verificar que los usuarios puedan crear reservas correctamente.
- **Precondición**: El usuario está autenticado, hay habitaciones disponibles.
- **Entradas**: Selección de habitación, fecha de reserva, datos adicionales del usuario.
- **Pasos**:
  1. Seleccionar una habitación disponible.
  2. Ingresar la fecha de la reserva y datos adicionales.
  3. Hacer clic en "Reservar".
- **Resultado Esperado**: La reserva se crea con éxito, y el estado de la habitación cambia a "Ocupada".

### 4.7 Modificación de Reservas (RQ-08)
- **ID**: TC-07
- **Descripción**: Verificar que los usuarios puedan modificar reservas existentes.
- **Precondición**: El usuario tiene una reserva activa.
- **Entradas**: Nuevos datos para la reserva.
- **Pasos**:
  1. Navegar a "Mis Reservas".
  2. Seleccionar la reserva a modificar.
  3. Ingresar los nuevos datos.
  4. Hacer clic en "Guardar cambios".
- **Resultado Esperado**: La reserva se actualiza correctamente.

### 4.8 Cancelación de Reservas (RQ-08)
- **ID**: TC-08
- **Descripción**: Verificar que los usuarios puedan cancelar reservas activas.
- **Precondición**: El usuario tiene una reserva activa.
- **Entradas**: Ninguna.
- **Pasos**:
  1. Navegar a "Mis Reservas".
  2. Seleccionar la reserva a cancelar.
  3. Hacer clic en "Cancelar".
- **Resultado Esperado**: La reserva es cancelada y el estado de la habitación cambia a "Disponible".

### 4.9 Gestión de Pagos (RQ-09)
- **ID**: TC-09
- **Descripción**: Verificar que el sistema registre correctamente los pagos de una reserva.
- **Precondición**: El usuario tiene una reserva activa.
- **Entradas**: Monto del pago.
- **Pasos**:
  1. Realizar una reserva.
  2. Pagar la tarifa correspondiente.
  3. Verificar que el pago esté registrado.
- **Resultado Esperado**: El sistema registra el pago como "Completado".

### 4.10 Visualización de Atracciones Cercanas (RQ-09)
- **ID**: TC-10
- **Descripción**: Verificar que el sistema muestre las atracciones cercanas a un hotel seleccionado.
- **Precondición**: El hotel tiene atracciones registradas.
- **Pasos**:
  1. Seleccionar un hotel.
  2. Ver la lista de atracciones cercanas.
- **Resultado Esperado**: Las atracciones cercanas al hotel se muestran correctamente.

---

## 5. Criterios de Aceptación
- Todas las pruebas funcionales deben pasar sin errores.
- Las pruebas de seguridad deben validar que no hay vulnerabilidades críticas.
- La interfaz debe ser intuitiva y funcional.
- El rendimiento debe mantenerse dentro de parámetros aceptables incluso con múltiples usuarios.

## 6. Requisitos de Configuración
- **Plataforma**: La aplicación debe estar desplegada en un servidor de pruebas.
- **Base de datos**: Se requiere una base de datos para pruebas de registro, reservas, y pagos.
- **Herramientas de pruebas**: Selenium (para pruebas de UI automatizadas), JUnit (para pruebas unitarias).

