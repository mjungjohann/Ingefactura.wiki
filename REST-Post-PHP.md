# Ejemplo POST Rest en php

````php
<?php
     $url='https://api.ingefactura.cl/wsRest/web/com/dte';
     //token de acceso (Se debe pedir a soporte de ingefactura)
     $token='asd12eqwewef1easdad12e';
     // se toma la ruta del archivo
     $file_name = realpath('/Users/admin/Desktop/pruebas.xml');
     //toma la información del archivo 
     $fichero = file_get_contents($file_name);     

     $ch = curl_init();

     curl_setopt($ch, CURLOPT_URL, $url);
     curl_setopt($ch, CURLOPT_POST, true);
     curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
     curl_setopt($ch, CURLOPT_POSTFIELDS, $fichero);
     curl_setopt($ch, CURLOPT_HTTPHEADER, array('Authorization:  Bearer ' . $token ,
                                                     'Content-Type: application/xml' ,
                                                            'rut: ' . '11111111-1'   ,
                                                                 'tipo: xml'));       
     //se ejecuta y trae respuesta 
     $response = curl_exec($ch);
     //se cierra 
     curl_close($ch);

     //se toma la respuesta 
     $data = htmlentities($response);
     //se imprime 
     echo $data;
?>
````