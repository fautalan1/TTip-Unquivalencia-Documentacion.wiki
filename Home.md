# **UNQuivalencias**

![Logo-UNQuivalencias](https://raw.githubusercontent.com/fautalan1/TTip-Unquivalencia-Documentacion/master/logo.jpeg)

## **Motivacion**

El proyecto empezó con la idea de que sea utilizado en la universidad, nuestra directora Gabriela Arevalo nos facilitó nuestro deseo, solicitandonos una aplicación con la que se pueda administrar las solicitudes de equivalencia de materias.

## **Objetivo** 
Tiene como objetivo principal, gestionar las solicitudes equivalencias internas y externas de nuestra carrera.

## **A futuro**
Extender la utilización del sistema a las demás carreras de nuestra universidad.

## **Alcance**
 * \+ La aplicación se encarga de facilitar el ingreso de datos por alumno.
 * \+ La aplicación se encarga de facilitar la comparación de los datos de cada solicitud.
 * \+ La aplicación se encarga de facilitar la comunicación entre el administrador y los profesores.
 * \- La aplicación no esta destinada para el uso del alumnado.
 * \- La aplicación no finaliza el proceso completo de la otorgación de la equivalencia.

## **Casos de Uso principales**

### **Realizar una solicitud de equivalencia**
  1. El usuario administrativo se loguea.
  2. Selecciona "nueva solicitud".
  3. Selecciona si la solicitud es interna o externa.
  4. El usuario sube un archivo con los datos del alumno y las materias. 
  5. Clickea confirmar.<br/>
     5.1. La carga del archivo falla (el archivo no es del formato esperado,etc), muestra mensaje de error.
 
  6. Se notifica que la carga ha sido realizada con éxito.  

### **Aprobar una solicitud de equivalencia**
  1. El usuario administrativo se loguea.
  2. Selecciona "Solicitudes".
  3. Selecciona una solicitud de un alumno de la lista/tabla de solicitudes.
  4. Visualiza los datos del alumno de la solicitud.
  5. Aprobar solicitud.
  6. Rechazar solicitud.
  7. Consultar al profesor.<br/>
       7.1. Envía un email al profesor de la materia correspondiente para solicitar opinión.

### **Respuesta del profesor sobre una solicitud**
  1. El usuario profesor entra al link en el email recibido.
  2. Visualiza los contenidos minimos y los programas de las materias en comparación.
  3. Respuesta positiva sobre la solicitud.
  4. Respuesta negativa sobre la solicitud.

## **Arquitectura**
Cliente-Servidor

## **Repositorios** 
  * [back-end](https://github.com/pasqualegabriel/TTip-Unquivalencia-BackEnd)
  * [front-end](https://github.com/CamilaCintioli/ttip-unquivalencia-frontend)

## **Metodologías de trabajo** 
  * Kanban
  * Pull Request/FeatureBranch
  
## **Tecnología**
  * [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)
  * [NodeJs](https://nodejs.org/es/docs/)
  * [React Js]()
  * [Git](https://git-scm.com/doc)

## **Trello**
  * [UNQuivalencias](https://trello.com/b/AMlxjFNL/tip)








