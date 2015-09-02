# Guia Devolución API Doc
Versión 1.0
Agosto 2014

## 1. Introducción     
  Esta guía provee una breve explicación técnica de la llamada a la API de MYMOID requerida para realizar la      devolución de una operación previamente ejecutada.


## 2. Implementación 
 **Paso 5: Realizar una devolución** 

**Endpoint**

    protocolo://servidor/pay/order/refund/

**Ejemplo:**

https://api.mymoid.com/pay/order/refund/12638b9e0dbfbd51ae8469c07bb2d8399df1993693a8657b83a18dbfaf884d55

**Llamada**       
  * Verbo: PUT    
  * URL: [ENDPOINT]    
  * Entrada: Identificador de la orden de pago    
  * Salida: : PaymentOrderDTO    


**Ejemplo de respuesta:**

    {        
      "status": true,    
      "code": 0,    
      "data": {    

            "paymentOrderId":"
                "cda492e9b993a703908ea61e6898e3371b8dd7ca5a8f70e2075f3e1bb486f4a8",
            "shortCode": "P2QMGL",
            "currencyCode": "EUR",
            "amount": 2000,
            "merchantId":"
                "741f8f58d8c2a44c9600a6059f049ba805098650e105264eb06cd772e345577b",
            "reference": "string reference",
            "concept": "string concept",
            "status": "REFUNDED",
            "currentStatus": {}
       }
    }