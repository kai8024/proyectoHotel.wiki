# Casos de uso

| Codigo | Nombre Corto | Prioridad |
| ----- | ----------- | ----------- |
| [CU01](https://github.com/kai8024/proyectoHotel/wiki/CU01) | Registrar Usuario | Media|
| CU02 | Iniciar Sesión | Media |
| CU03 | Cerrar Sesión | Media |

***

***
### Requerimiento 2
## iniciar sesion

| Campo | Información |
| ----- | ----------- |
| Autor | @Kai8024 - 09/09/2024 |
| Nombre | Iniciar Sesión |
| Descripción | Permite a un usuario registrado acceder al sistema mediante la autenticación con su nombre de usuario y contraseña. |
| Datos salida | Confirmación de inicio de sesión, acceso a la interfaz principal |
| Actor | Usuario registrado |
| Requerimiento base | REQ-002 |
| Precondiciones | El usuario debe estar registrado en el sistema y tener credenciales válidas. |
| Postcondiciones | El usuario queda autenticado y accede a la interfaz principal del sistema. |
| Mockup | [Imagen de referencia](URL-de-la-imagen) |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. El usuario accede a la página de inicio de sesión. | |
| | 2. El sistema muestra el formulario de inicio de sesión. |
| 3. El usuario ingresa su nombre de usuario y contraseña. | |
| | 4. El sistema valida las credenciales ingresadas. |
| 5. El usuario envía el formulario de inicio de sesión. | |
| | 6. El sistema verifica que las credenciales sean correctas. |
| | 7. El sistema autentica al usuario y establece una sesión. |
| | 8. El sistema redirige al usuario a la interfaz principal del sistema. |
| 9. El usuario accede a la interfaz principal del sistema. | |
| | 10. El sistema muestra la interfaz principal con las opciones disponibles para el usuario. |

## Excepciones

| Paso | Solución |
| ----- | -------- |
| 2.1. El usuario ingresa un nombre de usuario que no existe. | El sistema muestra un mensaje de error indicando que el nombre de usuario no está registrado y solicita verificar las credenciales. |
| 2.2. El usuario ingresa una contraseña incorrecta. | El sistema muestra un mensaje de error indicando que la contraseña es incorrecta y solicita intentar nuevamente. |
| 3.1. El sistema encuentra un error al autenticar al usuario. | El sistema muestra un mensaje de error indicando que hubo un problema al iniciar sesión y solicita intentar nuevamente más tarde. |

***
### Requerimiento 3
## cerrar sesion

| Campo | Información |
| ----- | ----------- |
| Autor | @Kai8024 - 09/09/2024 |
| Nombre | Cerrar Sesión |
| Descripción | Permite a un usuario autenticado cerrar su sesión en el sistema, terminando su acceso y asegurando que su información esté protegida. |
| Datos salida | Confirmación de cierre de sesión, redirección a la página de inicio |
| Actor | Usuario autenticado |
| Requerimiento base | REQ-003 |
| Precondiciones | El usuario debe estar autenticado y tener una sesión activa. |
| Postcondiciones | La sesión del usuario queda cerrada y el usuario es redirigido a la página de inicio. |
| Mockup | [Imagen de referencia](URL-de-la-imagen) |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. El usuario selecciona la opción para cerrar sesión en la interfaz del sistema. | |
| | 1. El sistema muestra una confirmación de cierre de sesión (opcional). |
| 2. El usuario confirma su intención de cerrar sesión (si aplica). | |
| | 2. El sistema termina la sesión del usuario y elimina cualquier información de sesión activa. |
| | 3. El sistema redirige al usuario a la página de inicio o de inicio de sesión. |
| 3. El usuario es redirigido a la página de inicio o de inicio de sesión. | |
| | 4. El sistema muestra la página de inicio o de inicio de sesión, confirmando que la sesión ha sido cerrada. |

## Excepciones

| Paso | Solución |
| ----- | -------- |
| 1.1. El usuario intenta cerrar sesión pero el sistema no responde. | El sistema muestra un mensaje de error indicando que hubo un problema al cerrar la sesión y sugiere intentar nuevamente más tarde. |
| 2.1. El sistema encuentra un error al finalizar la sesión del usuario. | El sistema muestra un mensaje de error indicando que hubo un problema al cerrar la sesión y solicita intentar nuevamente más tarde. |

