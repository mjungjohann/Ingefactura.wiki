# wsDte (SOAP)
## getListaDoc
Este metodo del webservice wsDte tiene la finalidad de mostrar una lista de los documentos que no se han sido requeridos o descargados por clientes externos. Los parametros que solicita este web service son los siguientes:
```xml
<ser:getListaDoc>
   <rut></rut> <!–Rut de la empresa o cliente ingefactura ->
   <dv></dv> <!–Digito Verificador de la empresa o cliente ingefactura->
   <token></token> <!–Token proporcionado por el Ingefactura ->
   <compra_venta></compra_venta> <!– "compra" o "venta", parametro de peticion de documentos de compra o de venta ->
</ser:getListaDoc>
```  
La respuesta de este web service es la siguiente
 

```xml
<?xml version="1.0" encoding="ISO-8859-1" standalone="yes"?>
<listaDatosDocs>
    <IgfDoc>
        <idDoc>1236127</idDoc>
        <rutEmisor>76494269-8</rutEmisor>
        <tipodte>52</tipodte>
        <folio>473</folio>
    </IgfDoc>
    <IgfDoc>
        <idDoc>1236704</idDoc>
        <rutEmisor>76494269-8</rutEmisor>
        <tipodte>52</tipodte>
        <folio>474</folio>
    </IgfDoc>
</listaDatosDocs>
```
* **idDoc:** identificador del documento, sirve para solicitar el documento en otro webservice getDocbyId
* **rutEmisor:** rut emisor del documento
* **tipodte:** tipo de documento segun tabla (i.e: 33, 34,61,52,...)
* **folio:** folio del documento