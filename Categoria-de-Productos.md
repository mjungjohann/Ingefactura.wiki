## Antes de enviar una solicitud Htttp debe primero enviar en los headers:

1. Archivo que desea enviar
2. Archivo que desea recibir
3. Token de acceso

Url ********base******** del web service: http://localhost:8080/Rest2/webresources/dto.productocatdto

# Post

Ejemplo xml:
````xml
      <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <productoCatDTO>
          <descripcion>SIN CATEGORIA</descripcion>
          <icono>array de el icono</icono>
        </productoCatDTO>
````

Ejemplo json:

````json
        {
            "descripcion": "SIN CATEGORIA",
            "icono": "array con el icono"
        }
````

Url: http://localhost:8080/Rest2/webresources/dto.productocatdto

En el metodo post se debe enviar una categoría la cual desea crear.
  
# Put

Ejemplo xml:
````xml
      <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <productoCatDTO>
          <descripcion>SIN CATEGORIA</descripcion>
          <icono>array de bytes con el icono</icono>
        </productoCatDTO>
````

Ejemplo json:

````json
        {
            "descripcion": "SIN CATEGORIA",
            "icono": "array de bytes con el icono"
        }
````
Url: http://localhost:8080/Rest2/webresources/dto.productocatdto/{id}

{id} = este campo debe ser remplazado por el id de la categoría que desea modificar.

En el metodo put se debe enviar una categoria la cual desea modificar.

## Get({id})

Url: http://localhost:8080/Rest2/webresources/dto.productocatdto/{id}

{id} = este campo debe ser remplazado por el id de la categoria que desea visualizar.

Este metodo get retornara la categoria que señalo en la url.

## Get

Url: http://localhost:8080/Rest2/webresources/dto.productocatdto

Este metodo get retornara todas las categorías pertenecientes a la empresa.
 

