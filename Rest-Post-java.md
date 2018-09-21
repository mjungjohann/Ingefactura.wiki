
# Comenzando a utilizar API Rest

## Seguridad

Para poder comunicarse con el web service es necesario el uso de un token, el cual estará en la cabecera de la petición.El token lo debe solicitar a nuestro equipo de Ingefactura (soporte@ingefactura.cl).

## Enviar una request  
Las peticiones son HTTPS Rest. El web service al ser de tipo Rest debe indicar el método que se utilizará .

* GET: Para obtener información del web service.
* POST: para enviar información/archivo y recibir una respuesta.
* PUT: para modificar un recurso.
* DELETE: para eliminar un recurso.


## Envio de archivo Post en Java

````java
package test;

import java.io.DataOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.InputStream;
import java.io.StringWriter;
import java.net.URL;
import java.security.SecureRandom;
import java.security.Security;
import java.security.cert.CertificateException;
import java.security.cert.X509Certificate;
import javax.net.ssl.HostnameVerifier;
import javax.net.ssl.HttpsURLConnection;
import javax.net.ssl.SSLContext;
import javax.net.ssl.SSLSession;
import javax.net.ssl.TrustManager;
import javax.net.ssl.X509TrustManager;
import org.apache.commons.io.IOUtils;

public class TestPost {

    public static void main(String[] args) {
        
       try{
                //se selecciona el archivo
                File file = new File("UrlArchivo");
                // 
                InputStream input = new FileInputStream(file);
                //documento convertido a string
                String archivo = FileUtils.readFileToString(file);
                //url del web service
                HttpsURLConnection connection = (HttpsURLConnection) new URL("https://develop.ingefactura.cl/wsRest/web/com/dte").openConnection(); 
                                   
                //parametros de envio
                connection.setDoOutput(true);
                connection.setDoInput(true);
                //metodo de envio
                connection.setRequestMethod("POST");
                connection.addRequestProperty("Content-Type", "application/xml");
                connection.addRequestProperty("rut", "Rut Empresa");
                //envio del token
                connection.addRequestProperty("Authorization","Bearer "+"Token");
                //tipo de archivo a enviar
                connection.addRequestProperty("tipo", "Tipo de archivo");
                DataOutputStream os = new DataOutputStream(connection.getOutputStream());
                os.writeBytes(archivo);
                os.close();
                 
                //respuesta del web service , este archivo es un xml el cual se debe des-marshalizar
                InputStream salida = connection.getInputStream();
                String xmlRespuesta = IOUtils.toString(salida,"UTF-8");
                System.out.println(xmlRespuesta);
       
       } catch (FileNotFoundException ex) {
            ex.printStackTrace();
       } catch (Exception ex) {
            ex.printStackTrace();
        }
       
    }
    

````