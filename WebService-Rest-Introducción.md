# Comenzando a utilizar API Rest

## Seguridad

Para poder comunicarse con el web service es necesario el uso de un token, el cual estará en la cabecera de la petición.El token lo debe solicitar a nuestro equipo de Ingefactura (soporte@ingefactura.cl).

## Enviar una request  
Las peticiones son HTTPS Rest. El web service al ser de tipo Rest debe indicar el método que se utilizará .

* GET: Para obtener información del web service.
* POST: para enviar información/archivo y recibir una respuesta.
* PUT: para modificar un recurso.
* DELETE: para eliminar un recurso.

Ejemplo en java:
````java
connection.setRequestMethod("POST");
connection.addRequestProperty("Authorization","Bearer "+Token);
````