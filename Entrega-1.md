## **Roles** 

#### Administrador

Tendrá acceso total a la aplicación. Pero no podrá:
 * \- Responder una solicitud que requiera la opinión de un profesor.
 * \- No podrá modificar el password de otros usuarios.

#### Usuario

A diferencia de un administrador, no tendra permisos para registrar, modificar, eliminar a un usuario y tampoco podra aprobar o rechazar una solicitud.

#### Profesor

Solo tendra acceso a:
- Las solicitudes donde se requiere su opinion, estas le llegaran por email.
- Lista de solicitudes, donde podra ver si ya dio la opinion y cuales no.
- Una pantalla de perfil donde podra ver y actualizar su nombre, apellido y password.

## **Login/Registro/Usuarios**

Se agregó una pantalla de inicio de sesión al iniciar la aplicación donde se solicita el email y password. En caso de no estar registrado, solo un administrador puede registrar nuevos usuarios y darles permisos. Para ello cuenta con una ventana donde puede visualizar todos usuarios con difentes filtros para poder modificarlos, dar permisos y eliminar. A la hora de registrar un usuario se pedira los datos minimos, como nombre, apellido, email, donde este ultimo es unico y no puede repetirse. El password se genera automaticamente y es enviado por al email del nuevo usuario registrado, el cual va a poder modificar una vez iniciada la sesion.

## **Solicitudes internas y externas**
Existen dos tipos de equivalencias en el sistema: las internas y las externas. Las internas solicitan la equivalencia de una materia dada en cualquier carrera de la Universidad Nacional de Quilmes por una materia dentro de la Tecnicatura o Licenciatura. Las externas, en cambio, piden la equivalencia de una o más materias dadas en alguna universidad por una materia de TPI o LIC. Al formulario de carga de solicitud, se le ha agregado un campo para indicar si las solicitudes a cargar son internas o externas y dependiendo el modo, se visualizará los campos correspondientes. 

## **Visualizar solicitudes**
Con el objetivo de mejorar la experiencia al usuario, agregamos a la vista de la solicitud una manera de visualizar la cantidad de solicitudes del estudiante, el estado (aprobada, rechazada o sin evaluar) de cada una de ellas y un link para acceder a la solicitud correspondiente, de modo que el usuario no tendrá que cambiar de vistas constantemente para analizar las solicitudes de un alumno.

## **Casos de uso**  

![casos de uso entrega 1](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/casos%20de%20uso%20entrega%201.png)

![casos de uso entrega 1 login](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/login1.png)