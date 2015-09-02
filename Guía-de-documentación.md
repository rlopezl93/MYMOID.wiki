# Guía de Documentación
Versión 1.0 Abril 2015

## 1. Introducción
Esta guía provee una breve explicación de las posibles integraciones con la plataforma de MYMOID y la documentación
requerida para realizar dichas integraciones.


## 2. Guía Integración del formulario de pago
En esta guía veremos la serie de pasos a seguir para integrar el formulario de pago de MYMOID

1. **Generaciones de ordenes de pago**  
La generación de una orden de pago consiste en “preparar” una orden que será enviada al usuario, a través de diversos métodos disponibles en la plataforma de MYMOID, para que este pueda realizar el pago requerido en la orden,
es decir, un pago en la plataforma siempre tendrá relacionado una orden de pago.
En este apartado interactuaremos con la plataforma mediante llamadas https, para esto necesitaremos referirnos a la
documentación de “[Guía de integración avanzada para negocios](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-de-integraci%C3%B3n-para-negocios)” donde encontraremos la configuración y “llamadas” necesarias para
la correcta interacción con nuestra plataforma.

1. **Cargar el formulario de pago**  
Este formulario web será empleado para cargar una orden de pago en la pantalla, es decir, una vez generada la orden
de pago de manera correcta, mostrar los datos de dicha orden y solicitar los datos de la tarjeta con la cual se va
a efectuar el pago.
En este caso para integrar el formulario de pago en su web necesitara dirigirse a la documentación “[Guía de integración del formulario de pago](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-de-integraci%C3%B3n-al-formulario-de-tarjeta)”, en esta documentación encontrara toda información necesaria para cargar el formulario de pago de forma correcta.

1. **Personalización formulario de pago**  
Opcionalmente podemos optar por personalizar el formulario de pago en el cual cargamos las ordenes a los usuarios,
para esto debemos ponernos en contacto con el departamento comercial y referirnos a la documentación “[Guía de personalización TPV](https://github.com/rlop03/MYMOID/wiki/Guia-personalizaci%C3%B3n-web-TPV)” donde encontraremos los requisitos necesarios para poder personalizar el Formulario de pago.

1. **Respuesta de la plataforma**  
Luego de realizar un pago de forma correcta la plataforma nos enviara una notificación llamada “callback” a través
de una llamada http, a una url aportada por el comercio, para confirmar que la orden de pago fue procesada
correctamente, para configurar estas llamadas necesitaremos la documentación “[Guía del funcionamiento del Callback](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-Funcionamiento-del-Calback-API-Doc)”.

1. **Comprobar la respuesta de la plataforma**  
La respuesta recibida de la plataforma contendrá una firma, hecha por la misma, para poder autenticar la veracidad
de los datos mas importantes recibidos en el “callback”, en caso de querer comprobar dicha notificación debemos hacer uso de la documentación “[Guía de autenticación de notificación de pago (Callback)](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-Autenticaci%C3%B3n-de-Notificaci%C3%B3n-de-Pago-(Callback))” donde encontraremos la información
necesaria.

1. **Posibles errores de plataforma**  
Al intentar realizar un pago podremos recibir errores desde la plataforma, para identificar estos errores debemos recurrir a la documentación “[Guía códigos de error MYMOID](https://github.com/rlop03/MYMOID/wiki/C%C3%B3digos-de-error-MYMOID-API-Doc)”.

1. **Realizar una devolución**  
Luego de realizar una compra correctamente existe la posibilidad de querer devolver dicha compra. Para esto debemos
recurrir a la documentación “[Guía de devolución de pago](https://github.com/rlop03/MYMOID/wiki/Guia-Devoluci%C3%B3n-API-Doc.)” donde encontraremos el proceso correcto para realizar una devolución de un pago previamente realizado.

1. **Ejecutar pagos recurrentes**  
Una vez realizado un pago correctamente, podremos realizar pagos recurrente sobre ese mismo pago. Un pago recurrente
consiste en ejecutar “recargos” sobre una tarjeta asociada a una orden de pago previamente pagada sin la necesidad
de repetir el proceso de confirmación del usuario.
Para esto debemos emplear la documentación “[Guía pago recurrente](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-pago-recurrente-API-Doc)” donde veremos de que forma realizar los pagos recurrente sobre uno previamente realizado por el usuario.


## 3. Guía Integración vía API  
En esta guía veremos la documentación necesaria para realizar una integración completamente vía Api, es decir, llamadas https a la plataforma de MYMOID.

1. **Configuración del pago**  
En el proceso de compra, la generación de la orden de pago y el envío de la misma al usuario serán realizados a
través de llamadas https a la plataforma de MYMOID.
Para dicha integración nos referiremos a la documentación “[Guía de integración avanzada para negocios](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-de-integraci%C3%B3n-para-negocios)” donde encontraremos la serie de pasos y llamadas para realizar la compra.

1. **Respuesta de la plataforma**  
Luego de realizar un pago de forma correcta la plataforma nos enviara una notificación llamada “callback” a través
de una llamada http, a una url aportada por el comercio, para confirmar que la orden de pago fue procesada
correctamente, para configurar estas llamadas necesitaremos la documentación “[Guía del funcionamiento del Callback](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-Funcionamiento-del-Calback-API-Doc)”.

1. **Comprobar la respuesta de la plataforma**  
La respuesta recibida de la plataforma contendrá una firma, hecha por la misma, para poder autenticar la veracidad
de los datos más importantes recibidos en el “callback”, en caso de querer comprobar dicha notificación debemos
hacer uso de la documentación “[Guía de autenticación de notificación de pago (Callback)](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-Autenticaci%C3%B3n-de-Notificaci%C3%B3n-de-Pago-(Callback))” donde encontraremos la información
necesaria.

1. **Proceso de devolución**    
Luego de realizar una compra correctamente existe la posibilidad de querer devolver dicha compra, para esto debemos recurrir a la documentación “[Guía de devolución de pago](https://github.com/rlop03/MYMOID/wiki/Guia-Devoluci%C3%B3n-API-Doc.)” donde encontraremos el proceso correcto para realizar una devolución de un pago previamente realizado.

1. **Proceso de pago recurrente**  
Una vez realizado un pago correctamente, podremos realizar pagos recurrente sobre ese mismo pago. Un pago recurrente
consiste en ejecutar “recargos” sobre una tarjeta asociada a una orden de pago previamente pagada sin la necesidad
de repetir el proceso de confirmación del usuario.
Para esto debemos emplear la documentación “[Guía pago recurrente](https://github.com/rlop03/MYMOID/wiki/Gu%C3%ADa-pago-recurrente-API-Doc)” donde veremos de que forma realizar los pagos recurrente sobre uno previamente realizado por el usuario.