# Matriz de pruebas funcionales — Urban Scooter

Muestra reconstruida para el portafolio a partir de los temas trabajados. Estado de todos los casos: no ejecutado en esta revisión. No constituye evidencia original.

| ID | Escenario | Pasos resumidos | Resultado esperado |
|---|---|---|---|
| MOB-01 | Login válido | Introducir usuario válido y contraseña de cuatro dígitos; iniciar sesión | Acceso permitido |
| MOB-02 | Usuario de un carácter | Introducir usuario de un carácter y contraseña válida | Acceso rechazado |
| MOB-03 | Usuario de once caracteres | Introducir once letras y contraseña válida | Acceso rechazado |
| MOB-04 | Contraseña de tres dígitos | Introducir usuario válido y tres dígitos | Acceso rechazado |
| MOB-05 | Contraseña de cinco dígitos | Introducir usuario válido y cinco dígitos | Acceso rechazado |
| MOB-06 | Contraseña alfabética | Introducir usuario válido y cuatro letras | Acceso rechazado |
| MOB-07 | Pérdida de conexión | Desactivar red y pulsar un elemento activo | Aparece aviso de falta de Internet |
| MOB-08 | Cierre del aviso | Pulsar Aceptar | Se cierra el aviso |
| MOB-09 | Reaparición del aviso | Sin restablecer red, pulsar otro elemento activo | El aviso reaparece |
| MOB-10 | Notificación | Preparar pedido de prueba y alcanzar el momento previsto de aviso | Se recibe la notificación |
| MOB-11 | Navegación desde notificación | Pulsar notificación recibida | Se abre Mis pedidos |

## Técnicas
Clases de equivalencia, análisis de valores límite y pruebas de transición de estado.

## Registro de defectos
Documentar título, entorno, precondiciones, pasos, resultado esperado, resultado actual, severidad y evidencia real. No asignar estado aprobado o fallido sin ejecución verificable.
