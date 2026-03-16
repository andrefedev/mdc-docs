# WhatsApp Cloud Api

Servicio que permite exponer y interactuar con la API de Facebook Cloud API (WhatsApp Bussines). Tener en cuenta las potenciales features ya que esto sera utilizado 100% por un modelo de negocio de comercio electronico.

## Infraestructura

Todo nuestro ecosistema se ejecuta en la nube de Google. Teniendo proridad por Serverless, Google Cloud Run.

Google Cloud Run: Investigar cual es la mejor manera de activar el servicio por medio de triggers. Si tengo un servicio ejecutado en Cloud Run, como hago para que permita envíar un mensaje de manera que si la API responde con un error interno podamos volver a reintentar y mirar en cuales ocasiones debemos poder reintentar, creo que para este caso lo mejor seria el servicio tasks, pero tambien he visto Cloud Run Jobs y Cloud Run Functions. Investigar en la documentación de Google Cloud directamente oficial.

## Nuestro servicio debe tener las siguientes caracteristicas:
* Tener en cuenta que e* 


- Envíar mensajes por medio de templates: AUTH - UTILITY - MARKETING.
- Facilidad de implementación de imagenes, botones, urls, products, catalog.
- Flows. Flujo de ventas, registro, creación de usuarios, direcciones, estados de pedido. Obviamente todo esto es abstracto pero debe poder tener una interfaz que lo permita desarrollar.
- Procesar imagenes, videos, documentos.
- Chatbot, permitir tener un chatbot, enfocado en optimizar ventas, mostrar estados de pedidos, ultimos pedidos, realizar pedidos, de manera abstracta, está logica de negocios implicitamente no estara aqui pero el sistema lo debe permitir hacer.
- Poder consultar el estado de los mensajes, poder filtrar por tipo utilidad. Me imagino que lo que hablemos en un chatbot no se mostraria aqui, si no que aqui estaria lo del template.
- Si un usuario envia un audio permitir obtener ese audio.

Detalles tecnicos:

- La API debe estar documentada y manejar Structs sin importar el nivel de anidación. Mantener cada función principal como un modulo messages, flows, catalog, etc.. Cada modulo debe tener archivos separados donde estén solo las structs, types, services, repository. Puedes diseñar una arquitectura limpia y entendible. Deben poder tener un cliente http con helpers para poder manterner una estructura limpia y entendible. Utilizaremos la ultima versión de la API v25.

- Golang. Utilizaremos Golang 1.26.X. Y implementaremos las ultimas mejoras, new(), etc..

- Toda la infraestructura debe poder ejecutarse desde CloudBuild vamos a estar realizando push a nuestro repositorio main y luego cloudbuild debe pdoer detectarlo y ejecturarlo en el servidor, debemos poder tener dos versiones una de prueba y otra de produción.

- Tratar de que las structs sean lo mas parecido a la GRAPH API de WhatsApp Bussines, mateniendo la legibilidad.