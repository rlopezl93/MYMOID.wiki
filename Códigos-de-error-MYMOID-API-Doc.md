# Códigos de error MYMOID API Doc
Versión 1.0
Agosto 2014

## 1. Introducción
Esta guía provee información detallada acerca de los posibles errores recibidos en las respuestas del servidor de MYMOID.
Tanto como en los mensajes de error como en los de respuesta estándar MYMOID envía un código para verificar que la operación/acción ha sido ejecutada correctamente, a continuación detallamos los posibles códigos a recibir de parte
de MYMOID.


## 2. Listado de Errores
**1. **Unknown exception** **
 
       UNKNOWN(-1)

**1. **All OK** **  

       OK(0)

1. **Generic ResourceException**  

       GENERIC RESOURCE ERROR = 100

1. **ResourceException family 1xx**  
  
       Provided username exists and is verified          
         USERNAME EXISTS = 101  

       Error in validation of phone when user retries too many times      
         PHONE VALIDATION MAX ATTEMPTS REACHED = 102  

1. **Validator family codes 2xx**
     
       Generic validations errors  
         GENERIC VALIDATOR ERROR = 200  

1. **Generic service exceptions 3xx**
  
       Generic ServiceException             
           GENERIC SERVICE ERROR = 300    
           GENERIC SERVICE CONTENT NOT FOUND = 301      
           GENERIC SERVICE OPERATION NOT ALLOWED = 302    
           GENERIC SERVICE MAX ATTEMPTS REACHED = 303
  
       Generic bad DTO format    
           INVALID DTO = 400  

1. **MymoDev 5xx**    

      INVALID INSTALLATION = 501    
      SMS PROVIDER ERROR = 502  

1. **MymoSecurity 6xx**    

      MISSING USER ID = 601    
      UNSUPPORTED VERIFICATION TYPE = 602    
      ON COOLDOWN = 603      
      AUTHENTICATION FAILURE = 604    
      PASSWORD RECOVERY ERROR= 605    
      LOCKED ACCOUNT EXCEPTION = 606    
      OAUTH2 ERROR = 607    
      AUTHENTICATED RESOURCE ERROR = 608    
      METHOD NOT ALLOWED =609  

1. **MymoAuth 7xx**  

     VERIFICATION FAILURE = 701    
     OFFLINE EXCEEDED = 702    

1. **MymoId 8xx**  

     UNVERIFIED USER = 801  

1. **MymoPay 9xx**  

     CREDITCARD ERROR = 901  
     DUPLICATE PAYMENT METHOD ERROR = 902  
     DUPLICATE MERCHANT ERROR = 903  
     INVALID PROMOTIONAL CODE = 904  