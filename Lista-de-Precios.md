## Antes de enviar una solicitud Htttp debe primero enviar en los headers:

1. Archivo que desea enviar
2. Archivo que desea recibir
3. Token de acceso

Url ********base******** del web service: http://localhost:8080/Rest2/webresources/dto.listaprecio

# Post

Ejemplo xml:
````xml
      <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <listaPrecio>
          <nombre>Lista Base</nombre>
        </listaPrecio>
````

Ejemplo json:

````json
     {
         "nombre": "Lista Base"
     } 
````

Url: http://localhost:8080/Rest2/webresources/dto.listaprecio 

El metodo post creara una lista de precios asociada a su empresa.

# Put

Ejemplo xml:
````xml
      <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <listaPrecio>
          <nombre>Lista Base</nombre>
        </listaPrecio>
````

Ejemplo json:

````json
     {
         "nombre": "Lista Base"
     } 
````
Url: http://localhost:8080/Rest2/webresources/dto.listaprecio/{id}

{id} = este campo debe ser remplazado por el id del la lista de precios que desea modificar.

El metodo put actualizara una lista de precios asociada a su empresa.

## Get(Full/{id})

Url:  http://localhost:8080/Rest2/webresources/dto.listaprecio/full/{id}

{id} = este campo debe ser remplazado por el id del la lista de precios que desea visualizar.

Este metodo get retornara la lista de precios con sus productos asociados.

## Get(Single/{id})

Url:  http://localhost:8080/Rest2/webresources/dto.listaprecio/single/{id}

{id} = este campo debe ser remplazado por el id del la lista de precios que desea visualizar.

Este metodo get retornara la lista de precio sin sus productos.

## Get(Single)

Url:  http://localhost:8080/Rest2/webresources/dto.listaprecio/single

Este metodo get retornara a todos las listas de precios sin sus productos.

## Get(Full)

Url:  http://localhost:8080/Rest2/webresources/dto.listaprecio/full

Este metodo get retornara a todos las listas de precios sin sus productos.

## Get(Count)

Url:  http://localhost:8080/Rest2/webresources/dto.listaprecio/count

Este metodo get retornara la cantidad de listas que están asociadas a su cuenta


