# Comenzando a utilizar API SOAP
## Seguridad

Para poder acceder al web service SOAP es necesaria el uso de una contraseña la cual debe ser pedida al equipo de soporte de ingefactura (soporte@ingefactura.cl).

## Enviar request

Los web service utilizan la comunicación por xml.

Las peticiones son HTTPS SAOP. El web service al ser de tipo SOAP posee una ruta WSDL ejemplo:

````java
String url = "https://develop.ingefactura.cl/wsDte/igf?wsdl";
````

1. ver ejemplo en [java](https://github.com/mjungjohann/Ingefactura/wiki/SOAP-POST-java).







