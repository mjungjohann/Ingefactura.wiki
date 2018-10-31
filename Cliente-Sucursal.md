## Antes de enviar una solicitud Htttp debe primero enviar en los headers:

1. Archivo que desea enviar
2. Archivo que desea recibir
3. Token de acceso

Url ********base******** del web service: http://localhost:8080/Rest2/webresources/dto.clientesucursaldto
## Post

Ejemplo xml:
````xml
      <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <clienteSucursalDTO>
          <ciudad>NONE</ciudad>
          <codigo>CASA</codigo>
          <comuna>NONE</comuna>
          <direccion>SIN DIRECCION</direccion>
          <nombre>CASA MATRIZ</nombre>
        </clienteSucursalDTO>  

````

Ejemplo json:
     
````json

     {
            "ciudad": "NONE",
            "codigo": "CASA",
            "comuna": "NONE",
            "direccion": "SIN DIRECCION",
            "nombre": "CASA MATRIZ"
     }

````
Url: http://localhost:8080/Rest2/webresources/dto.clientesucursaldto/Company/{id}/create

{id} = este campo debe ser remplazado por el id de la empresa a la cual desea crearle la sucursal.

Este metodo post creara una sucursal la cual será asociada a la empresa la cual envio por la url.

## Put

Ejemplo xml:
````xml
      <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <clienteSucursalDTO>
          <ciudad>NONE</ciudad>
          <codigo>CASA</codigo>
          <comuna>NONE</comuna>
          <direccion>SIN DIRECCION</direccion>
          <nombre>CASA MATRIZ</nombre>
        </clienteSucursalDTO>  

````

Ejemplo json:
     
````json

     {
            "ciudad": "NONE",
            "codigo": "CASA",
            "comuna": "NONE",
            "direccion": "SIN DIRECCION",
            "nombre": "CASA MATRIZ"
     }

````

Url: http://localhost:8080/Rest2/webresources/dto.clientesucursaldto/Company/{id}/editSucursal/{idSucursal}

{id} = este campo debe ser remplazado por el id de la empresa a la cual desea modificar la sucursal.

{idSucursal} = este campo debe ser remplazado por el id de la sucursal a la cual desea modificar.

Este metodo put modificara la sucursal que se indico en la url.

## Get

Url: http://localhost:8080/Rest2/webresources/dto.clientesucursaldto/Company/{id}/Sucursal/{sucursalID}

{id} = este campo debe ser remplazado por el id de la empresa asociada al id de la sucursal que desea mostrar.

{sucursalID} = este campo debe ser remplazado por el id de la sucursal la cual desea visualizar.

Este metodo get retornara la sucursal que se especifico en la url. 

## Get

Url: http://localhost:8080/Rest2/webresources/dto.clientesucursaldto/Company/{id}

{id} = este campo debe ser remplazado por el id de la empresa asociadas a las sucursales que desea mostrar.

Este metodo get retornara las sucursales asociadas a la empresa asociada.

 
## Get

Url: http://localhost:8080/Rest2/webresources/dto.clientesucursaldto/count

{id} = este campo debe ser remplazado por el id de la empresa asociadas a las sucursales que desea mostrar.

Este metodo get retornara las sucursales asociadas a la empresa asociada.


