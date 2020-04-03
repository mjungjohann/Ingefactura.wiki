Se ha dispuesto esta API, de forma de REST, permitiendo acceder a métodos los cuales están orientados a facilitar la integración desde y hacia la plataforma de Ingefactura.
El rest puede funcionar con formato XML o JSON, cualquiera de los dos es aceptado por la api de ingefactura.
Para realizar cambios entre Json y Xml puedes utilizar el softeare 

# Generalidades del Rest de Ingefactura
Las peticiones son Http Rest por lo que se debe especificar el método que se va a utilizar, los cuales pueden ser los siguiuentes

**GET** -->para obtener información de un recurso.  
**POST**--> para crear un recurso.  
**PUT**--> para modificar un recurso.  
**DELETE**-->para eliminar un recurso.  

A lo anterior se debe sumar las siguientes cabeceras, las cuales son necesarías para realizar la petición:
```curl
store-code:"tuCodigoDeTienda"
Authorization:"tuCodigoDeAutorizacion"
```
# Endpoint General
[https://www.develop.ingefactura.cl/wsRest/igf/{NombreEndpoint}](https://www.develop.ingefactura.cl/wsRest/igf/)

El url y su endpoint es el siguiente
[https://www.develop.ingefactura.cl/wsRest/igf/emision](https://www.develop.ingefactura.cl/wsRest/igf/emision)  
_Proximamente "emision" será reeemplazado por notapedido o preventa_

Se debe tener 


# Notas de Pedido
## Estructura de una Nota de Pedido

La estructura es similar a la de un documento de Ingefactura, pero la diferenciamos debido a que esta tiene un foliaje realizado por ingefactura y no entregado por el Sii. 

```json
{
  "dteDocumento": {
    "Encabezado": {
      "IdDoc": {
        "TipoDTE": "802",
        "Folio": "68",
        "FchEmis": "2020-04-03"
      },
      "Emisor": {
        "RUTEmisor": "76494269-8",
        "RznSoc": "INGEFACTURA  LIMITADA",
        "GiroEmis": "ACTIVIDADES DE CONSULTORIA DE INFORMATICA Y DE GESTION",
        "Acteco": "620200",
        "sucursal": "CASA MATRIZ",
        "DirOrigen": "Santiago centro",
        "CmnaOrigen": "Alto Biobío",
        "CiudadOrigen": "Biobío",
        "CdgVendedor": "Usuario Test"
      },
      "Receptor": {
        "RUTRecep": "88888888-8",
        "RznSocRecep": "EMPRESA PRUABAS A ASOCIADOA",
        "GiroRecep": "VENTA AL POR MAYOR DE PRODUCTOS DE CONFI",
        "DirRecep": "Direccion Receptor",
        "CmnaRecep": "SANTIAGO",
        "CiudadRecep": "SANTIAGO"
      },
      "Totales": {
        "MntNeto": "840.0",
        "MntExe": "0.0",
        "TasaIVA": "19.0",
        "IVA": "160",
        "MntTotal": "1000"
      }
    },
    "Detalle": {
      "NroLinDet": "1",
      "TpoCodigo": "EAN",
      "VlrCodigo": "codigo",
      "IndExe": "0",
      "NmbItem": "Producto Prueba",
      "QtyItem": "1.0",
      "UnmdItem": "UNID",
      "PrcItem": "840.336134",
      "DescuentoPct": "0.0",
      "DescuentoMonto": "0.0",
      "MontoItem": "840.336134"
    },
    "idSucursal": { "idSucursal": "497" }
  }
}
```
