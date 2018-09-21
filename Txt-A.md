# Archivo de texto A
````java
33|805|2017-06-09|0|2|0|2|2017-07-30}
76518460-6|SERVICIOS INTEGRALES DE SEGURIDAD PRIVADA LIMITADA|GIRO|749221|||VICTORIA|SANTIAGO CENTRO|SANTIAGO||}
88888888-8||EMPRESA DE PRUEBA|GIRO|1|LOS LIBERTADORES 1233|COMUNA|SANTIAGO}
|||||}
291840|0|19|55450|347290|2015-08-21T18:41:00|}
~
|SET ATALANTA M/CORTA ROJO/BLANCO M||         14.000000|UND|       7090.000000|||99260|213206RM|}
|SET ARGENTINA CELESTE/NEGRO L||         10.000000|UND|       9990.000000|||99900|214009IL|}
|SET ARGENTINA CELESTE/NEGRO XL||          4.000000|UND|       9990.000000|||39960|214009IXL|}
|SET ATALANTA M/CORTA VERDE/BLANCO M||          6.000000|UND|       7090.000000|||42540|2132066M|}
|SET ATALANTA M/CORTA VERDE/BLANCO L||          1.000000|UND|       7090.000000|||7090|2132066L|}
|SET ATALANTA M/CORTA VERDE/BLANCO XL||          1.000000|UND|       7090.000000|||7090|2132066XL|}
|MEDIA POLYESTER "LISTADO" VERDE/BLANCO||          8.000000|UND|       1420.000000|||11360|655060|}
~
D|DESCUENTO|$|15360|0|}
~
802||004112|2015-08-10||PEDIDO CLIENTE||}
802||004209|2015-08-10||PEDIDO CLIENTE||}
801||525423532|2015-08-10||ORDEN DE COMPRA||}
~
|||||||||||||}
~
\

````

El siguiente txt sera explicado campo por campo desde izquierda a derecha. Los campos están separados por el caracter | , antes y después de este caracter debe haber un dato.

## Campos

## linea 1 (datos del documento)
****Tipo de documento:****  En este campo debe ir el tipo de documento que se desea enviar.(Largo Max 3)

****Folio del documento:**** En este campo debe ir el folio del documento.(Largo Max 10)

****Emisión contable :**** Fecha de emisión del documento. Formato de la fecha:  YYYY-MM-DD(año-mes-dia).(Largo Max 10)

****Indicador de No Rebaja:**** Sólo para Notas de Crédito que no tienen derecho a Rebaja del Débito.(Largo Max 1)

****Tipo de despacho:**** Indica si el despacho acompaña bienes/productos y si el despacho es por cuenta del vendedor o del comprador.(Largo Max 1)

****Indicador de traslado:**** Incluido en las guías de despacho para especificar el traslado de productos.(Largo Max 1)

****Forma de pago:**** Indica en que forma se pagara.(Largo Max 1)

****Fecha de vencimiento:**** Fecha de vencimiento del documento.  Formato de la fecha:  YYYY-MM-DD(año-mes-dia).(Largo Max 10)


## Linea 2 (datos emisor)

****Rut emisor:**** En este campo va el Rut del emisor. Debe ir sin puntos y con guión.(Largo Max 10)

****Razón Social:**** Nombre por el cual se le conoce publicamente a la empresa.(Largo Max 100)

****Giro del negocio**** Clasificación en a cual se clasifica su empresa de acuerdo a la actividad.(Largo Max 80)

****Código de actividad económica del emisor**** Código de actividad económica dado por el SII.(Largo Max 6)

****Sucursal:**** Sucursal donde se esta emitiendo el documento.(Largo Max 20)

****Código sucursal:**** En este campo va el código de la sucursal inscrita en el SII.(Largo Max 9)

****Dirección origen de la sucursal:**** Direccion donde se esta emitiendo el documento.(Largo Max 60)

****Comuna origen:**** Análogo de dirección origen de la comuna.(Largo Max 20)

****Ciudad Origen:**** Análogo de dirección origen de la comuna.(Largo Max 20)

****Código del vendedor:**** En este campo va el nombre del usuario.(Largo Max 60)


## Linea 3 (Datos del receptor)

****Rut Receptor:**** En este campo va el Rut del receptor, Recuerde que debe ir sin puntos y con guión.(Largo Max 10)

****Código interno del Receptor:**** En este campo va el código interno del cliente.(Largo Max 20)

****Razón social:**** Razón social del receptor.(Largo Max 100)

****Giro del Receptor**** Cantidad de caracteres soportados: 40.(Largo Max 40)

****Contacto:**** Correo del receptor.(Largo Max 80)

****Dirección Comercial Receptor:**** Dirección comercial.(Largo Max 70)

****Comuna Comercial Receptor:**** Comuna Receptor.(Largo Max 20)

****Ciudad Comercial Receptor:**** Ciudad Receptor.(Largo Max 20)

## Linea 4 (Datos de transporte)(No valido para Boleta)

****Patente:**** Patente del vehículo donde se transportara los productos.(Largo Max 8)

****Rut del transportista:**** Rut de la persona encargada de transportar el vehículo junto con los productos.(Largo Max 10)

****Dirección de destino:**** Dirección donde se deben ser transportados los productos.(Largo Max 70)

****Comuna de destino:**** Comuna donde se deben ser transportados los productos.(Largo Max 20)

****Ciudad de destino:**** Ciudad de destino, análogo a dirección de destino.(Largo Max 20)

##  Linea 5 (Datos Totales)

****Monto neto:**** En este campo va: La sumatoria de ítems afectos - descuentos globales + recargos globales (asignados a ítems afectos)(Largo Max 18)

****Monto Exento:**** En este campo va: Sumatoria de ítems no afectos o exentos - descuentos globales + recargos globales (asignado a ítems no afectados).(Largo Max 18)

****Tasa de IVA:**** Tasa de iva 19.00, nunca va en cero.(Largo Max 5)

****IVA:**** En este campo va el 19% del monto neto .(Largo Max 18)

****Monto Total:**** Si el documento es exento.(Largo Max 18)

****Timestamp:**** Hora y fecha de generación del documento.**** En caso de que no se incluya, el sistema lo asignara automáticamente.****

****Código tipo impuesto adicional 1:**** En este campo debe ir el código de impuesto adicional o retención (ségun tabla SII).(Largo Max 3)

****Tasa Impuesto adicional 1:**** En ese campo se debe colocar la tasa de impuesto adicional.(Largo Max 5)

****Monto impuesto adicional 1:**** Monto del impuesto adicional.(Largo Max 18)

****Código tipo impuesto adicional 2:**** En este campo debe ir el código de impuesto adicional o retención (ségun tabla SII).(Largo Max 3)

****Tasa Impuesto adicional 2:**** En ese campo se debe colocar la tasa de impuesto adicional.(Largo Max 5)

****Monto impuesto adicional 2:**** Monto del impuesto adicional.(Largo Max 18)

****Código tipo impuesto adicional 3:**** En este campo debe ir el código de impuesto adicional o retención (ségun tabla SII).(Largo Max 3)

****Tasa Impuesto adicional 3:**** En ese campo se debe colocar la tasa de impuesto adicional.(Largo Max 5)

****Monto impuesto adicional 3:**** Monto del impuesto adicional.(Largo Max 18)

****IVA no retenido:**** Solo para Facturas de Compra en que hay retención de IVA para el Emisor y NC/ND que referencian Facturas de Compra el igual a 0.(Largo Max 18)

****Monto no facturable:**** En este campo van el monto no facturable.(Largo Max 18)

# Separador de seccion ~ en la sexta linea.

## linea 7

****indicador de exención:**** En este campo va la exención.(Largo Max 1)

****Nombre del Ítem:**** Nombre del del producto.(Largo Max 80)

****Descripción adicional del ítem:**** Descripción de item. Maximo 1000 caracteres.(Largo Max 1000)

****Cantidad del ítem:**** Cantidad del item recién nombrado.(Largo Max 18)

****Unidad de medida:**** Unidad de medida del producto. Maximo de 4 caracteres.(Largo Max 4)

****Precio unitario del ítem en pesos:**** Precio del producto unitariamente(1 producto) en pesos, no puede ser 0.(Largo Max 18)

****Porcentaje de descuento:**** Porcentaje del producto.(Largo Max 5)

****Monto de descuento:**** monto de descuento del producto.(Largo Max 18)

****Monto ítem:**** monto por línea de detalle.(Largo Max 18)

****Valor del código interno del producto:**** valor del código.(Largo Max 35)

****Código de impuesto adicional:**** Código de impuesto adicional es para los productos los cuales poseen impuestos adicionales, como ejemplo: Diesel, Gasolina, margen de comercialización e "IVA anticipado faenamiento carne.

### ******Dependiendo de la cantidad de productos el separador de sección ~ , se ubicara debajo del ultimo producto. Los siguientes separadores tambien cumplen con esta regla.******

### ******En este caso el separador esta en la linea 14.******

## Linea 15 (Descuentos y/o Recargos)

****Tipo Movimiento:**** El valor deber ser igual a "D" Descuento o "R" Recargo.(Largo Max 1)

****Glosa:**** Especificación de Descuento o Recargo.(Largo Max 45)

****Tipo de valor:**** En este campo se especifica si el descuento o recargo es por un porcentaje o por un monto.(Largo Max 1)

****Valor:****  Monto del descuento o recargo global.(Largo Max 18)

****Indicador de facturación/ extensión:**** En este campo se indica si el descuento o recargo afecta a ítems/productos exentos o no afectos.(Largo Max 10)(Largo Max 1)

### ******En este caso el separador ~ esta en la linea  14.******

## Linea 17 (Referencias)

****Tipo de documento:**** Tipo de documento al cual se esta referenciando.(Largo Max 3)

****Indicador global de referencia:**** Se utiliza si la nota de créd. o déb. no hace referencia a ningún documento, sino que al cliente en si.  En este caso, el folio de ref = 0, y este indicado se coloca en 1.(Largo Max 1)

****Folio del documento:**** folio del documento al cual esta referenciando.(Largo Max 18)

****Fecha de Emisión del Dcto de referencia.****(Largo Max 10)

****Código de referencia:****  ****Este campo es obligatorio en notas de crédito-débito.****(Largo Max 1)

****Glosa referencia:**** razón por la cual esta referenciando el documento. (Largo Max 60)

****Rut otro contribuyente:**** En este campo se agrega el Rut de otro contribuyente, solo es aplicable para facturas de compra electrónica: solo si el tipo de referencia es de tipo tributario y fue emitido por otro contribuyente.(Largo Max 10)

### ******En este caso el separador ~ esta en la linea  20.******

## Linea 21 (Datos adjuntos) 

****Dato adjunto 1:**** Dato adjunto 1 (Este dato se imprime en zona del receptor del documento).

****Dato adjunto 2:**** Dato adjunto 2 (Este dato se imprime en zona del receptor del documento).

****Dato adjunto 3:**** Dato adjunto 3 (Este dato se imprime en zona del receptor del documento).

****Observación:**** Este dato se visualizara en la factura en la parte inferior izquierda donde dice observación.

****Mail receptor:**** Este campo es requerido para mail por mandato.

****Mail emisor:**** Mail del emisor del documento(Casilla administrada por el cliente).

****Subject:**** Este campo es requerido para mail por mandato. El campo opcionalmente puede ser definido por el cliente. Por defecto se despliega la siguiente glosa "Nombre del documento" de "Nombre Empresa".

****Dato Adicionales que no se imprimen 1:**** Dato adicional que no se imprime(valido para adicionales o personalizaciones).

****Datos adicionales que no se imprimen 2:**** Dato adicional que no se imprime(valido para adicionales o personalizaciones).

****Datos adicionales que no se imprimen 3:**** Dato adicional que no se imprime(valido para adicionales o personalizaciones).

****Nombre de impresora:**** Se debe indicar en este campo el nombre de la impresora en Windows(la impresora recién nombrada debe estar en RED y visible desde el servidor en el que se ejecuta WinDTEService).

****Numero de Copias:**** Cantidad de copias que se imprimirán.

### ******En este caso el separador ~ esta en la linea  22.******

# **Al terminar el documento txt A es necesario Terminarlo con el caracter /**




````java
ejmeplo boleta
````

## linea 1 (datos del documento)
****Tipo de documento:****  En este campo debe ir el tipo de documento que se desea enviar.(Largo Max 3)

****Folio del documento:**** En este campo debe ir el folio del documento.(Largo Max 10)

****Emisión contable :**** Fecha de emisión del documento. Formato de la fecha:  YYYY-MM-DD(año-mes-dia).(Largo Max 10)

****Indicador Servicio:**** El objetivo del indicador es identificar el tipo de transacción.(Largo Max 1)

****Indicador de Montos Netos:**** Este indicador se utiliza para expresar que el precio unitario y el valor de todas las líneas de detalles corresponden a Montos netos, es decir no incluyen el IVA. Sólo se aplica para empresas que tienen autorización para emitir las boletas desglosando el IVA.
No aplica en boleta exenta.

****Periodo Desde:**** Se usa para servicios periódicos
(Fecha inicial del servicio facturado).(Largo Max 10)

****Periodo Hasta:**** Se usa para servicios periódicos.(Largo Max 10)

****Fecha de vencimiento:**** Fecha de vencimiento del documento.  Formato de la fecha:  YYYY-MM-DD(año-mes-dia).(Largo Max 10)


## Linea 2 (datos emisor)

****Rut emisor:**** En este campo va el Rut del emisor. Debe ir sin puntos y con guión.(Largo Max 10)

****Razón Social:**** Nombre por el cual se le conoce publicamente a la empresa.(Largo Max 100)

****Giro del negocio**** Clasificación en a cual se clasifica su empresa de acuerdo a la actividad.(Largo Max 80)

****Código Sucursal**** Código de la sucursal inscrita en el SII. Si no hay sucursales se puede omitir.(Largo Max 9)

****Dirección Origen de la sucursal:**** Datos opcional, Dirección de sucursal desde donde se despachan bienes o de sucursal que emite el documento si no hay despacho de documentos.(Largo Max 70)

****Código sucursal:**** En este campo va el código de la sucursal inscrita en el SII.(Largo Max 9)

****Dirección origen de la sucursal:**** Dirección donde se esta emitiendo el documento.(Largo Max 60)

****Comuna Origen**** Análogo de dirección origen de la comuna.(Largo Max 20)

****Ciudad Origen**** Análogo de dirección origen de la comuna.(Largo Max 20)


## Linea 3 (Datos del receptor)

****Rut Receptor:**** En este campo va el Rut del receptor, Recuerde que debe ir sin puntos y con guión.(Largo Max 10)

****Código interno del Receptor:**** En este campo va el código interno del cliente.(Largo Max 20)

****Razón social:**** Razón social del receptor.(Largo Max 100)

****Contacto:**** Glosa con nombre y telefono de contacto.(Largo Max 80)

****Dirección Comercial Receptor:**** Dirección comercial.(Largo Max 70)

****Comuna Comercial Receptor:**** Comuna Receptor.(Largo Max 20)

****Ciudad Comercial Receptor:**** Ciudad Receptor.(Largo Max 20)

##  Linea 4 (Datos Totales)

****Monto Exento:**** En este campo va: Sumatoria de ítems no afectos o exentos - descuentos globales + recargos globales (asignado a ítems no afectados).(Largo Max 18)

****Monto Total:****  (Largo Max 18)

****Monto no Facturable:**** Corresponde a la suma de montos de bienes o servicios con Indicador exención = 2.(Largo Max 18)

****Monto Período:**** Monto Total + Monto no Facutrable.(Largo Max 18)

****Saldo Anterior:**** Se incluye solo con fines de ilustrar con claridad el cobro.(Largo Max 18)

****Valor a pagar**** Valor cobrado. Boletas= Valor total + Saldo anterior.(Largo Max 18)

# Separador de seccion ~ en la sexta linea.


## linea 6

****Comienzo tabla Codigo Item:**** Soporta una ocurrencia del par codigo - valor.

****Tipo de codigo:**** Tipo de codificación utilizada standard, hasta 5 tipos de codigo.(Largo Max 10)

****Codigo:**** Codigo del producto de acuerdo al tipo de codificación indicada en campo anterior(Largo Max 35)

****Indicador de Exencion:**** Indica si el servicio es exento o no afecto a impuesto o de monto no debe ser facturado.(Largo Max 1)

****Nombre del Item:**** Nombre del producto o servicio.(Largo Max 80)

****Descripción adicional del ítem:**** Descripción adicional del producto o servicio. Se utiliza para pack, servicios con detalle .(Largo Max 1000)

****Cantidad del Item:**** Se debe indicar en el caso de ventas de mercaderias o productos.(Largo Max 12 incluye 6 fracción)

****Unidad de Medida:**** Glosa con unidad de medida.(Largo Max 4)

****Precio Unitario del Item en Pesos:**** Este precio es bruto con iva, excepto cuando el indicador montos netos = 2 ,  se debe indicar en el caso de ventas de mercaderias o productos.(Largo Max 12 incluye 6 fracción)

****Porcentaje de Descuento:**** Porcentaje (%) de Descuento, de 3 enteros y 2 decimales.

****Monto de Descuento:**** Correspondiente al anterior. Totaliza el descuento aplicado al item. Este monto es bruto con IVA, excepto cuando el Indicador Montos Netos tiene el valor 2.(Largo Max 18)

****Monto por Linea de Detalle:**** (Precio Unitario * Cantidad) - Monto Descuento + Monto Recargo
Este valor es bruto (con IVA), excepto cuando el campo Indicador Montos Netos tiene el valor 2.(Largo Max 18)


### ******Dependiendo de la cantidad de productos el separador de sección ~ , se ubicara debajo del ultimo producto. Los siguientes separadores tambien cumplen con esta regla.******


## Linea 21 (Datos adjuntos) 

****Dato Adjunto 1:**** Dato Adjunto 1 (Dato se imprime en Zona del Recpetor del documento).

****Dato Adjunto 2:**** Dato Adjunto 2 (Dato se imprime en Zona del Recpetor del documento).

****Dato Adjunto 3:**** Dato Adjunto 3 (Dato se imprime en Zona del Recpetor del documento).

****Observación:**** Este dato se visualizara en la factura en la parte inferior izquierdo donde dice Observación.

****mail receptor**** Esta información es utilizada para el envío de correo por mandato del cliente. En este caso, los tres campos son obligatorios
 
****mail receptor**** Esta información es utilizada para el envío de correo por mandato del cliente. En este caso, los tres campos son obligatorios

****mail receptor**** Esta información es utilizada para el envío de correo por mandato del cliente. En este caso, los tres campos son obligatorios

****Nombre Impresora:**** Se debe indicar el nombre que posee la impresora en Windows (Esta impresora debe estar en RED y visible desde el Servidor en el que se ejecuta WinDTEService.

****Número de Copias:**** Cantidad de copias que se requiere imprimir.(Largo Max 1)



## (Descuentos y/o Recargos)

****Numero de línea o secuencial :**** Opcional, si se incluye esta línea debe haber al menos 1 dato y debe ir el dato de numero de línea(Largo Max 3)

****Tipo de movimiento:**** Indica Descuento o Recargo Global.(Largo Max 1)

****Glosa:**** Especificación del descuento o recargo.(Largo Max 45)

****Tipo de valor:**** El tipo de valor debe ser en % o en $.(Largo Max 1)

****Valor:**** Valor del descuento en 16 enteros y 2 decimales.(Largo Max 16 incluye 2 fracción)

****Indicador exención:**** Opcional si afecta a Items exentos o no afectos a IVA. Ej; Cobro de ventas o servicios de otras empresas que ya pagaron el IVA.(Largo Max 1)


````java
ejemplo
````

## (datos del documento)

****Tipo de documento:**** 39: Boleta Electrónica 41: Boleta No Afecta o Exenta Electrónica(Largo Max 2)

****Folio del Documento:**** Folio autorizado por SII.(Largo Max 10)

****Emisión Contable:**** Fecha de Emisión.(Largo Max 10)

****Indicador Servicio:**** El objetivo del indicador es identificar el tipo de transacción.(Largo Max 1)

****Indicador de Montos Netos:**** Este indicador se utiliza para expresar que el precio unitario y el valor de todas las líneas de detalles corresponden a Montos netos, es decir no incluyen el IVA. Sólo se aplica para empresas que tienen autorización para emitir las boletas desglosando el IVA.
No aplica en boleta exenta.(Largo Max 1)

****Periodo Desde**** Se usa para servicios periódicos (Fecha inicial del servicio facturado).(Largo Max 10)

****Periodo Hasta:**** Se usa para servicios periódicos (Fecha final del servicio facturado).(Largo Max 10)

****Fecha de Vencimiento**** Fecha Vencimiento del Documento, uso para pago.(Largo Max 10)


## (datos emisor)


****Rut Emisor**** Con guion y digito verificador.(Largo Max 10)

****Razón Social**** Razon social del emisor.(Largo Max 100)

****Giro del Negocio**** Debe indicar el giro del emisor. No es preciso registrar todos los giros, solo el que corresponde a la transacción..(Largo Max 80)

****Código Sucursal**** Código de la sucursal inscrita en el SII. Si no hay sucursales se puede omitir.(Largo Max 9)

****Dirección Origen de la sucursal**** Datos opcional, Direción de sucursal desde donde se despachan bienes o de sucursal que emite el documento si no hay despacho de documentos.(Largo Max 70)

****Comuna Origen**** Dato opcional.(Largo Max 20)

****Ciudad Origen**** Dato opcional.(Largo Max 20)


## (Datos del receptor)

****Rut Receptor**** Rut del receptor.(Largo Max 10)

****Código interno del receptor**** Para identificación adicional interna del Receptor.(Largo Max 20)

****Razon Social**** Obligatorio En Boletas si Indicador Servicio=3 Y RUT =0.(Largo Max 40)

****Contacto**** Glosa con nombre y telefono de contacto .(Largo Max 80)

****Direccion Comercial Receptor**** Dirección Comercial.(Largo Max 70)

****Comuna Comercial Receptor**** Comuna Receptor.(Largo Max 20)

****Ciudad Comercial Receptor**** Ciudad Receptor.(Largo Max 20)


## (Datos Totales)

****Monto Exento**** Sumatoria de ítemes no afectos o exentos - descuentos globales + recargos globales (asignados a ítemes no afectos).(Largo Max 18)

****Monto Total**** " a) Si no esta presente el indicador Montos Netos se calcula como:
Suma de valor por línea de detalle - Descuentos + Recargos (De los items que no tienen Indicador de exención = 2)
b) Si el Indicador Montos Netos  = 2 se calcula como Monto Neto + Iva + Monto Exento.".(Largo Max 18)

****Monto no Facturable**** Corresponde a la suma de montos de bienes o servicios con Indicador exención = 2.(Largo Max 18)

****Monto Período**** Monto Total + Monto no Facutrable.(Largo Max 18)

****Saldo Anterior**** Se incluye solo con fines de ilustrar con claridad el cobro.(Largo Max 18)

****Valor a pagar**** "Valor cobrado. Boletas= Valor total + Saldo anterior".(Largo Max 18)

# Separador de sección ~ .



# (Detalle de producto o servicio)

****Comienzo tabla Codigo Item**** Soporta una ocurrencia del par codigo - valor.(Largo Max 18)

****Tipo de codigo**** Tipo de codificación utilizada standard, hasta 5 tipos de codigo.(Largo Max 10)

****Codigor**** Codigo del producto de acuerdo al tipo de codificación indicada en campo anterior.(Largo Max 35)

****Indicador de Exencion**** Indica si el servicio es exento o no afecto a impuesto o de monto no debe ser facturado..(Largo Max 1)

****Nombre del Item**** Nombre del producto o servicio.(Largo Max 80)

****Descripción adicional del ítem**** "Descripción adicional del producto o servicio. Se utiliza para pack, servicios con detalle ".(Largo Max 1000)

****Cantidad del Item**** Cantidad del Item.(Largo Max "12 incluye 6 fracción")

****Unidad de Medida**** Glosa con unidad de medida.(Largo Max 4)

****Precio Unitario del Item en Pesos**** Este precio es bruto con iva, excepto cuando el indicador montos netos = 2 ,  se debe indicar en el caso de ventas de mercaderias o productos.(Largo Max  "12 incluye 6 fracción")

****Porcentaje de Descuento**** Porcentaje (%) de Descuento, de 3 enteros y 2 decimales.

****Monto de Descuento**** Correspondiente al anterior. Totaliza el descuento aplicado al item. Este monto es bruto con IVA, excepto cuando el Indicador Montos Netos tiene el valor 2.

****Monto por Linea de Detalle. **** "(Precio Unitario * Cantidad) - Monto Descuento + Monto Recargo
Este valor es bruto (con IVA), excepto cuando el campo Indicador Montos Netos tiene el valor 2."(Largo Max 18)

# Separador de sección ~ .


## (Datos adjuntos) 

****Dato Adjunto 1**** Dato Adjunto 1 (Dato se imprime en Zona del Recpetor del documento).

****Dato Adjunto 2**** Dato Adjunto 2 (Dato se imprime en Zona del Recpetor del documento).

****Dato Adjunto 3**** Dato Adjunto 3 (Dato se imprime en Zona del Recpetor del documento).

****Observación**** Este dato se visualizara en la factura en la parte inferior izquierdo donde dice Observación.

****mail receptor**** Esta información es utilizada para el envío de correo por mandato del cliente. En este caso, los tres campos son obligatorios.

****mail emisor**** Esta información es utilizada para el envío de correo por mandato del cliente. En este caso, los tres campos son obligatorios.

****subject**** Esta información es utilizada para el envío de correo por mandato del cliente. En este caso, los tres campos son obligatorios.

****Nombre Impresora**** Se debe indicar el nombre que posee la impresora en Windows (Esta impresora debe estar en RED y visible desde el Servidor en el que se ejecuta WinDTEService.

****Número de Copias**** Cantidad de copias que se requiere imprimir .(Largo Max 1)

# Separador de sección ~ .

## (Descuentos y recargos globales) 

****Numero de línea o secuencial **** Opcional, si se incluye esta línea debe haber al menos 1 dato y debe ir el dato de numero de línea.(Largo Max 3)

****Tipo de movimiento**** Indica Descuento o Recargo Global.(Largo Max 1)

****Glosa**** Especificación del descuento o recargo.(Largo Max 45)

****Tipo de valor**** El tipo de valor debe ser en % o en $.(Largo Max 1)

****Valor**** Valor del descuento en 16 enteros y 2 decimales.(Largo Max 16 incluye 2 fracción)

****Indicador exención**** Opcional si afecta a Items exentos o no afectos a IVA. Ej; Cobro de ventas o servicios de otras empresas que ya pagaron el IVA.(Largo Max 1)

