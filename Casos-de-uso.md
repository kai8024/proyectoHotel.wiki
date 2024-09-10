# Casos de uso

***

### Almacenar un destino de viaje
## Identificación
| Campo | Información |
| ----- | ----------- |
| Autor | @Kai8024 - 09/09/2024 |
| Nombre | Registrar Usuario |
| Descripción | Permite a un nuevo usuario registrarse en el sistema proporcionando información personal y de autenticación. |
| Datos salida | Confirmación de registro, datos del usuario |
| Actor | Usuario final |
| Requerimiento base | REQ-001 |
| Precondiciones | El usuario debe tener acceso a una interfaz de registro y a Internet. |
| Postcondiciones | El usuario queda registrado en el sistema y recibe una confirmación de registro. |
| Mockup | [Imagen de referencia](URL-de-la-imagen) |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. El usuario accede a la página de registro. | |
| | 1. El sistema muestra el formulario de registro. |
| 2. El usuario completa el formulario con su nombre, correo electrónico y contraseña. | |
| | 2. El sistema valida la información ingresada. |
| 3. El usuario envía el formulario de registro. | |
| | 3. El sistema verifica que la dirección de correo electrónico no esté ya registrada. |
| | 4. El sistema almacena la información del usuario en la base de datos. |
| | 5. El sistema envía un correo de confirmación al usuario con un enlace para verificar su dirección de correo electrónico. |
| 4. El usuario recibe el correo de confirmación y hace clic en el enlace para verificar su cuenta. | |
| | 6. El sistema valida el enlace de confirmación y activa la cuenta del usuario. |
| | 7. El sistema muestra una página de confirmación y redirige al usuario a la página de inicio de sesión. |

## Excepciones

| Paso | Solución |
| ----- | -------- |
| 2.1. El usuario ingresa un correo electrónico que ya está registrado. | El sistema muestra un mensaje de error indicando que el correo electrónico ya está en uso y solicita una dirección diferente. |
| 2.2. El usuario ingresa una contraseña que no cumple con los requisitos de seguridad. | El sistema muestra un mensaje de error indicando los requisitos de la contraseña y solicita que el usuario ingrese una nueva contraseña que cumpla con los requisitos. |
| 3.1. El sistema encuentra un error al guardar la información en la base de datos. | El sistema muestra un mensaje de error y solicita al usuario que intente nuevamente más tarde. |
