# Códigos de error MYMOID API Doc.
Versión 1.0 Agosto 2014

## 1. Introducción
Esta guía provee información detallada acerca de los posibles errores recibidos en las respuestas del servidor de MYMOID.
Tanto como en los mensajes de error como en los de respuesta estándar MYMOID envía un código para verificar que la operación/acción ha sido ejecutada correctamente, a continuación detallamos los posibles códigos a recibir de parte
de MYMOID.

## 2. Listado de Errores
1. Unknown exception
       UNKNOWN(-1)
1. All OK
       OK(0)
1. Generic ResourceException
       GENERIC RESOURCE ERROR = 100
1. * d. ResourceException family 1xx
1.   Provided username exists and is verified
1.     USERNAME EXISTS = 101
1.   Error in validation of phone when user retries too many times
1.     PHONE VALIDATION MAX ATTEMPTS REACHED = 102
1. * e. validator family codes 2xx
1.   Generic validations errors
1.     GENERIC VALIDATOR ERROR = 200
1. * f. generic service exceptions 3xx
1.   Generic ServiceException
1.     GENERIC SERVICE ERROR = 300
1.     GENERIC SERVICE CONTENT NOT FOUND = 301
1.     GENERIC SERVICE OPERATION NOT ALLOWED = 302
1.     GENERIC SERVICE MAX ATTEMPTS REACHED = 303
1.   Generic bad DTO format
1.     INVALID DTO = 400
1. * g. MymoDev 5xx
1.   INVALID INSTALLATION = 501
1.   SMS PROVIDER ERROR = 502
1. * h. MymoSecurity 6xx
1.   MISSING USER ID = 601
1.   UNSUPPORTED VERIFICATION TYPE = 602
1.   ON COOLDOWN = 603
1.   AUTHENTICATION FAILURE = 604
1.   PASSWORD RECOVERY ERROR =605
1.   LOCKED ACCOUNT EXCEPTION = 606
1.   OAUTH2 ERROR = 607
1.   AUTHENTICATED RESOURCE ERROR = 608
1.   METHOD NOT ALLOWED =609
1. * i. MymoAuth 7xx
1.   VERIFICATION FAILURE = 701
1.   OFFLINE EXCEEDED = 702
1. * j. MymoId 8xx
1.   UNVERIFIED USER = 801
1. * k. MymoPay 9xx
1.   CREDITCARD ERROR = 901
1.   DUPLICATE PAYMENT METHOD ERROR = 902
1.   DUPLICATE MERCHANT ERROR = 903
1.   INVALID PROMOTIONAL CODE = 904