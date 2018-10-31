## Antes de enviar una solicitud Htttp debe primero enviar en los headers:
1. Archivo que desea enviar
2. Archivo que desea recibir
3. Token de acceso

Url base del web service: http://localhost:8080/Rest2/webresources/dto.clientegirodto

## Post

Ejemplo xml:
````xml
       <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <clienteGiroDTO>
          <acteco>513910</acteco>
          <giro>VENTA AL POR MAYOR DE MUEBLES</giro>
        </clienteGiroDTO>
````

Ejemplo json:

````json
        {
            "acteco": 513910,
            "giro": "VENTA AL POR MAYOR DE MUEBLES"
        }
````
Url: http://localhost:8080/Rest2/webresources/dto.clientegirodto/NuevoGiroCliente/{id}

{id} = este campo debe ser remplazado por el id del cliente al cual desea agregarle el nuevo giro.

En el metodo post se debe enviar el giro el cual desea crear ademas de el id del cliente al cual desea asignarle ese giro.

## Put

Ejemplo xml:
````xml
       <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <clienteGiroDTO>
          <acteco>513910</acteco>
          <giro>VENTA AL POR MAYOR DE MUEBLES</giro>
        </clienteGiroDTO>
````

Ejemplo json:

````json
        {
            "acteco": 513910,
            "giro": "VENTA AL POR MAYOR DE MUEBLES"
        }
````   

Url: http://localhost:8080/Rest2/webresources/dto.clientegirodto/CambiarGiro/{id}/cliente/{idCliente}

{id} = este campo debe ser remplazado por el id del giro el cual desea modificar.

{idCliente} = este campo debe ser remplazado por el id del cliente del giro el cual desea modificar.

En este metodo put se debe enviar el giro el cual desea modificar,por lo cual en la url debe enviar tanto el id del cliente al cual pertenece el giro ademas del id del giro.

## Get(Especifico)

Url: http://localhost:8080/Rest2/webresources/dto.clientegirodto/Client/{id}/giro/{idGiro}

{id} = este campo debe ser remplazado por el id del cliente del giro.

{idGiro} = este campo debe ser remplazado por el id del giro el cual desea visualizar.

En este metodo get se retornara el giro con el id enviado por lo cual en la url debe enviar tanto el id del cliente al cual pertenece el giro ademas del id del giro.

## Get(General de 1 id)

Url: http://localhost:8080/Rest2/webresources/dto.clientegirodto/Client/{id}/giro

{id} = este campo debe ser remplazado por el id del cliente de los giros que desea ver.


En este metodo get se retornaran los giros con el id enviado por lo cual en la url debe enviar el id del cliente del cual se desean visualizar sus giros.
