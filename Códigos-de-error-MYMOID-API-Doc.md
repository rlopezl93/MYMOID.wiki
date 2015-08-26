# Códigos de error MYMOID API Doc.
Versión 1.0 Agosto 2014

## 1. Introducción
Esta guía provee información detallada acerca de los posibles errores recibidos en las respuestas del servidor de MYMOID.
Tanto como en los mensajes de error como en los de respuesta estándar MYMOID envía un código para verificar que la operación/acción ha sido ejecutada correctamente, a continuación detallamos los posibles códigos a recibir de parte
de MYMOID.

## 2. Listado de Errores
* a. Unknown exception
  UNKNOWN(-1)
* b. All OK
  OK(0)
* c. Generic ResourceException
  GENERIC RESOURCE ERROR = 100
* d. ResourceException family 1xx
  Provided username exists and is verified
    USERNAME EXISTS = 101
  Error in validation of phone when user retries too many times
    PHONE VALIDATION MAX ATTEMPTS REACHED = 102
* e. validator family codes 2xx
  Generic validations errors
    GENERIC VALIDATOR ERROR = 200
* f. generic service exceptions 3xx
  Generic ServiceException
    GENERIC SERVICE ERROR = 300
    GENERIC SERVICE CONTENT NOT FOUND = 301
    GENERIC SERVICE OPERATION NOT ALLOWED = 302
    GENERIC SERVICE MAX ATTEMPTS REACHED = 303
  Generic bad DTO format
    INVALID DTO = 400
* g. MymoDev 5xx
  INVALID INSTALLATION = 501
  SMS PROVIDER ERROR = 502
* h. MymoSecurity 6xx
  MISSING USER ID = 601
  UNSUPPORTED VERIFICATION TYPE = 602
  ON COOLDOWN = 603
  AUTHENTICATION FAILURE = 604
  PASSWORD RECOVERY ERROR =605
  LOCKED ACCOUNT EXCEPTION = 606
  OAUTH2 ERROR = 607
  AUTHENTICATED RESOURCE ERROR = 608
  METHOD NOT ALLOWED =609
* i. MymoAuth 7xx
  VERIFICATION FAILURE = 701
  OFFLINE EXCEEDED = 702
* j. MymoId 8xx
  UNVERIFIED USER = 801
* k. MymoPay 9xx
  CREDITCARD ERROR = 901
  DUPLICATE PAYMENT METHOD ERROR = 902
  DUPLICATE MERCHANT ERROR = 903
  INVALID PROMOTIONAL CODE = 904