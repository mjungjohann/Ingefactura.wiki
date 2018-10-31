## Antes de enviar una solicitud Htttp debe primero enviar en los headers:

1. Archivo que desea enviar
2. Archivo que desea recibir
3. Token de acceso

Url ********base******** del web service: http://localhost:8080/Rest2/webresources/dto.sucursalproductodto

# Post

Ejemplo xml:
````xml
       <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
        <sucursalProductoDTO>
          <qtyAct>32.0</qtyAct>
          <qtyRes>1.0</qtyRes>
          <qtyDisp>31.0</qtyDisp>
          <qtyCrit>0.0</qtyCrit>
          <qtyIng>0.0</qtyIng>
          <disponible>true</disponible>
        </sucursalProductoDTO>
````

Ejemplo json:

````json
        {
            "qtyAct": 32.0,
            "qtyRes": 1.0,
            "qtyDisp": 31.0,
            "qtyCrit": 0.0,
            "qtyIng": 0.0,
            "disponible": true
        }
````
Url: http://localhost:8080/Rest2/webresources/dto.sucursalproductodto/variant/{id}/sucursal/{idSucursal}

{id} = este campo debe ser remplazado por el id de la variante que desea asociar al producto sucursal .

{idSucursal} = este campo debe ser remplazado por el id de la sucursal que desea asociar al producto sucursal.


En el metodo post se debe enviar el nuevo cliente sucursal junto con la variante y la sucursal para poder asociarlas

# Put

Ejemplo xml:
````xml
     
````

Ejemplo json:

````json
       
````