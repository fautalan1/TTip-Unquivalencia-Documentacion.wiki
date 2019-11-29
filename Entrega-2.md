## **Nuevas solicitudes**

Para facilitar el trabajo de agregar todas los expedientes y solicitudes al sistema, se proveerá un pantalla donde solo se cargarán expedientes de a uno. Y el la pantalla donde se visualizan se proveerá un acceso a la creación de una solicitud para dicho expediente.
La carga de expedientes contará con las siguientes validaciones:
- El número de expediente, el año de la nota y el nombre y apellido del alumno son campos obligatorios.

Y la carga de una solicitud contará con los siguientes campos obligatorios:
- Universidad de origen, carrera de origen, año del plan de la materia origen, nombre de la materia.
- Carrera y nombre de la materia perteneciente a la Universidad Nacional de Quilmes.

## **Acceso a las otras solicitudes de un expediente**

La ventana donde se muestra la visualización para la toma de desiciones sobre una solicitud, contará con un stepper el cual permitirá el cambio de solicitud del mismo expediente para agilizar el proceso y también poder visualizar en cada icono del stepper el estado de cada una.

## **Ayudas y recomendaciones sobre una solicitud**

Para facilitar la resolución sobre una solicitud, se mostrarán las siguientes sugerencias y detalles según el historial:
- Existe una solicitud idéntica aprobada a la actual.
- Existe una solicitud idéntica aprobada pero varía el año del plan de origen.
- Existe una solicitud aprobada dónde requiere otras materias para que sea idéntica a una dada.
- Existe una solicitud aprobada dónde requiere otras materias para que sea idéntica a una dada pero varía el año del plan de origen
- Se muestran las solicitudes negadas o giradas (por ejemplo a idiomas) que sean idénticas o se aproximan a la solicitada.

## **Vista de usuarios**

Todos los administradores tendrán acceso a una pantalla donde podrán visualizar en un listado a todos los usuarios registrados en el sistema donde también podrán agregar nuevos especificando nombre, apellido, email y rol. Donde al nuevo usuario le estará llegando el correo de bienvenida a la aplicación con su password para poder ingresar.
Los usuarios (rol) solo van a poder visualizar la lista pero no agregar nuevos usuarios.
Los profesores no tendrán acceso a dicha pantalla.

## **Validaciones en el log in**

A la hora de loguiarse al sistema, se mostrarán los siguientes mensajes en caso de error en los campos de email y/o contraseña:
- Email invalido: Cuando el email ingresado no cumple con un dominio válido.
- Email inexistente: Cuando no existe el email en la base de datos.
- Password invalido: Debe tener al menos ocho carácteres.
- Password incorrecto: La contraseña ingresada no coincide con la almacenada para el email ingresado.

## **Log out**

Al desloguiarse de la aplicación quedarán automáticamente todas las sesiones desabilitadas del mismo o cualquier dispositivo, por lo que requerirá loguiarse para volver acceder.
En caso de que una sesión esté activa durante el lapso de diez horas, solo quedará invalido dicha sesión.

## **Casos de uso**  

![casos de uso entrega 2](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/casos%20de%20uso%20entrega%202.png)

![casos de uso entrega 2 login](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/login2.png)
