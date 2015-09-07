# Requisitos del fichero .csv
Versión 1.0 2013

## 1. Información del documento
Este documento tiene como objetivo poner en conocimiento el formato requerido del fichero enviado por TECHNOactivity
para realizar el envío de SMS a usuarios.

## 2. Formato del fichero
El formato del fichero estará dado por una serie de características que enumeraremos a continuación:

* **CABECERAS**:

![](https://cloud.githubusercontent.com/assets/13959217/9518853/7b301d1c-4cba-11e5-906a-b039c869a8ac.png) 
* **FORMATO**:
    * **Fecha**:  
       **dd MM yyyy HH:mm** _ejemplo_: **08 Aug 2015 17:30**  
    * **Campaña**:  
       El nombre de campaña debe contener menos de 30 caracteres.
    * **Tipo de envío**:  
       Envío vía SMS: **SMS**

* **CAMPOS**:
    * El orden de los campos deberá respetarse y será el siguiente:

   ![](https://cloud.githubusercontent.com/assets/13959217/9518854/7b30c604-4cba-11e5-89c7-077f02f3981b.png)

     ***El texto del SMS debe contener “{url}” (sin comillas), sin importar la localización de la misma, que será donde irá ubicada la url de pago de MYMOID. Este mismo será de una longitud máxima de 120 caracteres, sin contar los 5 de “{url}”***

   * **FORMATO**:
     * El fichero será enviado en formato .csv y sus campos estarán delimitados por ‘;’ (punto y coma). **La codificación del fichero deberá estar en UTF-­8**
   * **NOMENCLATURA**:
     * El nombre del fichero deberá estar compuesto de:  
       * **MerchantName**-­SMS_**DD-­MM-­AAAA**.csv    
Por ejemplo: **Technoactivity**-­SMS_**03-­03-­2015**.csv

## 3. Ejemplo de Fichero

![](https://cloud.githubusercontent.com/assets/13959217/9518852/7b2f1a48-4cba-11e5-8c1e-179d37984fd7.png)

En este caso el recibido por el usuario seria:  
"ESTIMADO CLIENTE … `https://api.mymoid.com/tpv/?p={"CODIGO DE ORDEN DE PAGO"}"`