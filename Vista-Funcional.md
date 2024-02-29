# Vista Funcional
Describe los componentes internos del sistema y la interacción de dichos componentes entre ellos.

## Diagrama de Contexto Principal.
![Modelos de Arquitectura-Funcional 1 0 0 drawio](https://github.com/elkinming/app-payment-request-wiki/assets/48721616/f5ab968f-d973-4182-9c90-954b1c067c72)

* **Frontend Monolith**: es el componente que contendrá la interfaz grafica de la aplicación. Su estructura interna se detalla en un diagrama auxiliar.
* **Auth0 SSO Service**: Es el servicio externo de Auth0 para la autenticación usando SSO.
* **Backend Monolith**: Es el componente que contendrá los servicios con los cuales se conecta la interfaz grafica para el manejo de datos y de lógica de la aplicación. Su estructura interna se detalla mas adelante en un diagrama auxiliar.
* **Database**: Representa la base de datos donde se almacenará la información.
* **AWS S3 Storage Service**: Es el servicio de AWS para almacenar archivos.
* **AWS SES Service**: Es el servicio de AWS para el envío de emails.

### Diagrama Auxiliar: Frontend Monolith
![Modelos de Arquitectura-Funcional Front drawio](https://github.com/elkinming/app-payment-request-wiki/assets/48721616/37b9116c-a102-49f5-9ad4-47cf78c1876c)

### Diagrama Auxiliar: Backend Monolith
![Modelos de Arquitectura-Funcional Back drawio](https://github.com/elkinming/app-payment-request-wiki/assets/48721616/e2b8cd59-83e5-4171-8f16-676e9c5ee694)
