# Archivo de texto F
````java
1~33
2~2
3~2018-05-15
6~2
7~2018-06-14
9~76518460-6
10~LOGISTICA GOURMET SPA.
11~TRANSPORTE CONSIGNACIONES
12~602300
13~HERNANDO DE AGUIRRE # 201 ; OF 1301
14~PROVIDENCIA
15~SANTIAGO
16~
17~
18~
19~88888888-8
20~ECO RIO CLARO SPA
21~EXPLOTACIONES MIXTAS
22~VIRGINIA SUBERCASEAUX 2450, PIRQUE
23~PIRQUE
24~CORDILLERA
25~apm@ingemax.com
26~
27~
28~
29~
30~
31~
32~
33~
34~
35~503892
36~0
37~19
38~95739
39~599631
40~
41~
42~
43~1~~FROSCH LAVALOZA LIQUIDO 750ML~~24~~1923~~~46152~~~~EAN13~9001531163333
43~2~~FROSCH LAVALOZA BALSAMO LIMON 500ML~~24~~1714~~~41136~~~~EAN13~4001499131189
43~3~~FROSCH LAVALOZA BALSAMO GRANADA 500ML~~24~~1714~~~41136~~~~EAN13~4001499115233
43~4~~FROSCH CREMA LIMPIEZA LAVANDA 500ML~~24~~1558~~~37392~~~~EAN13~4001499183102
43~5~~FROSCH ANTIGRASA POMELO 500ML~~24~~1923~~~46152~~~~EAN13~4001499112942
43~6~~FROSCH DETERGENTE BEBE 1,5L~~24~~5205~~~124920~~~~EAN13~4009175913609
43~7~~FROSCH DETERGENTE ALOE CONC. 1,5L~~20~~5205~~~104100~~~~EAN13~4001499159510
43~8~~FROSCH LIMPIA Y LUSTRA MUEBLES - 750ML~- POR CUENTA DEL CONSIGNANTE: ASESORIA Y COMERCIALIZADORA DP LTDA. ~24~~2621~~~62904~~~~EAN13~4001499921629
47~apm@ingemax.com
48~58264

````
El siguiente documento sera explicado desde la linea 1(No confundir con el primer numero de la izquierda).


****Línea 1:**** Tipo de documento.(Largo Max 3)

****Línea 2:**** Numero de folio.(Largo Max 10)

****Línea 3:**** Fecha de emisión.(Largo Max 10)

****Línea 4:**** Forma de pago.(Largo Max 1)

****Línea 5:****  Fecha de Vencimiento.(Largo Max 10)

****Línea 6:**** Rut Emisor.(Largo Max 10)

****Línea 7:**** Razón Social.(Largo Max 100)

****Línea 8:**** Giro Emisor.(Largo Max 80)

****Línea 9:**** Acteto.(Largo Max 80)

****Línea 10:**** Dirección Origen.(Largo Max 60)

****Línea 11:**** Comuna Origen.(Largo Max 20)

****Línea 12:****  Ciudad Origen.(Largo Max 20)

****Desde la línea 13 a la 15:**** Sin Datos.

****Línea 16:**** Rut receptor.(Largo Max 10)

****Línea 17:**** Razón social receptor.(Largo Max 100)

****Línea 18:**** Giro Receptor.(Largo Max 40)

****Línea 19:**** Dirección Receptor.(Largo Max 70)

****Línea 20:**** Comuna Receptor.(Largo Max 20)

****Línea 21:**** Ciudad Receptor.(Largo Max 20)

****Línea 22:**** Correo Receptor.(Largo Max 80)

****Línea 23:**** Código interno receptor.(Largo Max 20)

****Desde la línea 24 a la 31:**** (Sin datos).

****Línea 32:**** Monto neto.(Largo Max 18)

****Línea 33:**** Monto no afecto o Exento.(Largo Max 18)

****Línea 34:**** Tasa IVA.(Largo Max 5)

****Línea 35:**** IVA.(Largo Max 18)

****Línea 36:**** Monto Total.(Largo Max 18)

****Desde la línea 37 a la 39:**** Sin dato.

## Desde la linea 40 el documento cambia
###Linea Numero 43
El 43 esta reservado para detalles,cada detalle debe estar separado por el carácter ~ donde el orden de los datos seria el siguiente:

****1**** Numero Línea detalle (desde 1, va en aumento).

****3**** Nombre del ítem.(Largo Max 80)

****4**** Descripción del ítem.(Largo Max 1000)

****5**** Cantidad del ítem.(Largo Max 18)

****7**** Precio del ítem.(Largo Max 10)

****8**** Descuento del producto.(5)

****9**** Descuento del monto.(Largo Max 18)

****10**** Monto ítem.(Largo Max 18)

****14**** Tipo código.(Largo Max 10)

****15**** Valor Código.(Largo Max 35)

****16**** código Impuesto adicional.(Largo Max 3)

## Linea Numero 47

Con el numero 47 podrá agrega un correo de receptor. Al igual que en detalle después del carácter ~se ingresa el correo receptor

## Linea Numero 48

En la linea 48 se agregan observaciones. Al igual que detalle después del carácter ~ se ingresa la observación
