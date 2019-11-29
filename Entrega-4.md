## **Expedientes**
La vista donde se visualizaban los expedientes cargados en el sistema, ahora incluye un buscador de expedientes que permite buscar por los siguientes campos:
- Número de expediente
- Número de legajo
- Nombre
- Apellido
- Mail
- DNI
- Año de la nota
- Si tienen solicitudes por resolver o estan resueltas todas las solicitudes del expediente

**Generación de carta**  
Se agregó la funcionalidad de descargar un .odt que incluye la información del expediente y de cada solicitud perteneciente a el. Se escogió este formato para permitir la edición sobre el archivo y sólo puede generarse cuando el expediente ya esta cerrado, es decir, no tiene solicitudes sin resolver.

**Duplicar expediente**  
Se agregó la funcionalidad de poder duplicar un expediente, que implica realizar una copia del expediente seleccionado incluyendo sus solicitudes, modificando el número del expediente por el mismo con una R al final para indicar que es un doble. El proposito de duplicar un expediente es para el tramite de "reapertura" de un expediente, que realiza el alumno pidiendo las mismas materias pero con algún cambio en particular.  
**Eliminación de expedientes**  
Se agregó la posibilidad al administrador para que elimine expedientes y las solicitudes pertenecientes al mismo.

## **Solicitudes**

**Carga de solicitudes**  
En el formulario de cargar la solicitud, se agregó una vista para poder obtener los detalles de las materias seleccionadas, como las horas totales y semanales y la modalidad de las mismas.

**Buscador de solicitudes**  
Así como se agregó un buscador de expedientes, se ha agregado un buscador de solicitudes. Las solicitudes pueden ser filtradas por los siguientes campos:
- Universidad de origen
- Carrera de origen
- Año del plan de la materia origen
- Materia origen
- Carrera de la Universidad Nacional de Quilmes
- Materia de la Unviersidad Nacional de Quilmes
- El tipo de la solicitud: interna o externa

**Eliminación de solicitudes**  
Se agregó la posibilidad al administrador para que elimine solicitudes.

## **Evaluación de solicitud**  
En la vista donde una solicitud es evaluada, se muestra información adicional de las materias que estan siendo evaluadas, como las horas semanales y totales. 

**Respuesta del profesor a una consulta**  
Los profesor al aprobar o rechazar una materia en la que fueron consultados, ahora envía un email a los administradores de la aplicación alertandolos de su respuesta.

## **Usuario**   
Se agregó al sistema la funcionalidad de cambiar la contraseña una vez logueado a la aplicación y la de recuperar la contraseña, en caso de olvido de la misma.

**Eliminar/actualizar usuarios**  
Un administrador puede eliminar usuarios y actualizar su información dentro del sistema.


## **Casos de uso** 

![casos de uso entrega 4](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/casos%20de%20uso%20entrega%204.png)

![casos de uso entrega 4 login](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/login4.png)