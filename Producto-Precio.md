## Antes de enviar una solicitud Htttp debe primero enviar en los headers:

1. Archivo que desea enviar
2. Archivo que desea recibir
3. Token de acceso

Url ********base******** del web service: http://localhost:8080/Rest2/webresources/dto.clientedto

# Post

Ejemplo xml:
````xml
       <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <productoPrecio>
            <precio>840.336134</precio>
        </productoPrecio>
````

Ejemplo json:

````json
        {
            "precio": 840.336134
        }
````

Url: http://localhost:8080/Rest2/webresources/dto.clientedto/List/{id}/Variante/{idVariante}

{id} = este campo debe ser remplazado por el id del la lista a la cual quiere asociar con el producto precio que se creara.

{idVariante} = este campo debe ser remplazado por el id del la variante a la cual desea asociar con con el producto precio que se creara.

En el metodo post se debe enviar el id de la variante y el de la lista ya que estos campos son requeridos para la creacion de producto precio.

# Put

Ejemplo xml:
````xml
       <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <productoPrecio>
            <precio>840.336134</precio>
        </productoPrecio>
````

Ejemplo json:

````json
        {
            "precio": 840.336134
        }
````

Url: http://localhost:8080/Rest2/webresources/dto.clientedto/List/{idList}/ProdPrec/{id}

{idList} = este campo debe ser remplazado por el id del la lista la cual esta asociada con el producto precio.

{id} = este campo debe ser remplazado por el id del precio producto que se desea modificar. 

En el metodo put se debe enviar el id de la lista y el precio producto para hacer la modificación de este.

## Get(single)

Url: http://localhost:8080/Rest2/webresources/dto.clientedto/List/{id}/single/{idPrecioP}

{idList} = este campo debe ser remplazado por el id del la lista la cual esta asociada con el producto precio que se desea mostrar.

{id} = este campo debe ser remplazado por el id del precio producto que se desea mostrar. 

Este metodo get retornara la lista de precio indicada en la url sin variantes.

## Get(full)

Url: http://localhost:8080/Rest2/webresources/dto.clientedto/List/{id}/full/{idPrecioP}

{id} = este campo debe ser remplazado por el id del la lista la cual esta asociada con el producto precio que se desea mostrar.

{idPrecioP} = este campo debe ser remplazado por el id del precio producto que se desea mostrar.

Este metodo get retornara la lista de precios indicada en la url con variantes.

## Get(Count)

Url: http://localhost:8080/Rest2/webresources/dto.clientedto/count

Este metodo get retornara la cantidad de productos precio asociados a su empresa.
