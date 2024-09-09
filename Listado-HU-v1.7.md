# Listado Detallado de HU **v1.7** (Total: 335h)
## HU100 - Inicio de Sesión (14h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| HU101: **(DONE)** Diseño, construcción y navegación de paginas de Login y Home | 4h |
| HU102: **(DONE)** Apropiación y configuración del servicio de Auth0 | 4h |
| HU103: **(DONE)** Integración del inicio de sesión con el servicio de Auth0 | 6h |

## HU200 - Creación de Solicitud de Pago (101h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| HU201: **(DONE)** Investigación y apropiación de API de QuickBooks | 8h |
| HU202: **(DONE)** Configuración y pruebas del sistema de AWS S3 para almacenamiento de archivos | 4h |
| _**HU203: Registro de nuevas solicitudes de Pagos**_  |  |
| HU203-AC1: **(DONE)** Creación de Endpoint para obtener la información (Rol) del usuario  | 4h |
| HU203-AC2: **(DONE)** Creación de Endpoint para obtener la información de los vendors desde la DB local| 4h |
| HU203-AC3: **(DONE)** Creación de Endpoint para guardar una nueva solicitud de pago (Sin Datos Adjuntos)| 4h |
| HU203-AC4: **(DONE)** Creación de Endpoint para guardar Archivos adjuntos en AWS s3 | 8h |
| HU203-AC5: **(DONE)** Diseño y construccion de vista del formulario de solicitud de pagos en la interfaz grafica | 4h |
| HU203-AC6: **(DONE)** Creación de Endpoint para obtener la información de las categorias | 3h |
| HU203-AC7: **(DONE)** Creación de Endpoint para obtener la información de las sub categorias| 3h |
| HU203-AC8: **(DONE)** Integración de vista del formulario de solicitud de pagos con los endpoints de servicio| 6h |
| _**HU204: Consulta de solicitudes registradas anteriormente**_ |  |
| HU204-AC1: **(DONE)** Creación de Endpoint para obtener el listado de solicitudes por rol y por usuario| 3h |
| HU204-AC2: **(DONE)** Diseño y construcción de vista de listado de solicitudes en la interfaz grafica | 8h |
| HU204-AC3: **(DONE)** Integración de vista del listado de solicitudes con los endpoints de servicio| 8h |
| _**HU205: Detalles de solicitudes registradas anteriormente**_ |  |
| HU205-AC1: **(DONE)** Creación de Endpoint para obtener una solicitud de pago mediante el uuid de la solicitud | 3h |
| HU205-AC2: **(DONE)** Creación de Endpoint para obtener los archivos adjuntos mediante el uuid del archivo| 3h |
| HU205-AC3: **(DONE)** Diseño y construcción de vista detalles de la solicitud y descarga de archivos adjuntos en la interfaz grafica | 8h |
| HU205-AC4: **(DONE)** Integración de vista de detalles de una solicitud con los endpoints de servicio| 8h |
| _**HU206: Envío de notificaciones de nuevas solicitudes vía email**_ | |
| HU206-AC1: **(DONE)** Configuración del servicios de SES para el envio de emails | 2h |
| HU206-AC2: **(DONE)** Creación de modulo para el envio de emails en el servicio principal del Backend | 4h |
| HU206-AC3: **(DONE)** Modificación de Endpoint de guardado de nuevas solicitudes para agregar logica de envio de emails de acuerdo a la categoria| 6h |

## HU600 - Sincronización de Providers con Quickbooks (28h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| **_HU601: **(DONE)** Setup de ambiente de pruebas de Quickbooks_** | 2h |
| _**HU602: Revisión de proceso de consumo de API en Quickbooks**_ | |
| HU602-AC1: **(DONE)** Pruebas de autenticación de OAuth en Quickbooks | 1.5h |
| HU602-AC2: **(DONE)** Pruebas de autenticación de OAuth en Node JS| 1.5h |
| _**HU603: Sincronización de Providers**_ | |
| HU603-AC1: **(DONE)** Creación de repositorio e inicialización de proyecto | 1h |
| HU603-AC2: **(DONE)** Definición del proceso de autenticación y diseño de interfaz | 2h |
| HU603-AC3: **(DONE)** Construcción de la estructura de interfaz de autenticación | 4h |
| HU603-AC4: **(DONE)** Lógica de autenticación y sincronización de datos | 8h |
| HU603-AC5: **(DONE)** Sistema de envió de notificaciones cuando se acerque el momento de re autenticarse | 4h |
| HU603-AC6: **(DONE)** Ajustes de aplicación al sistema de Quickbooks de Automatic | 4h |


## HU300 - Aprobación de Solicitudes de Pago (40h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| _**HU301: Consulta de solicitudes aprobadas y pendientes de aprobación**_ | |
| HU301-AC1: **(DONE)** Creación de la entidad de Approval_Rules en la DB | 1h |
| HU301-AC2: **(DONE)** Definición de regla por defecto para las solicitudes de pago | 1h |
| HU301-AC3: **(DONE)** Creación de vista en la DB con JOIN de Approval_Rules| 1h |
| HU301-AC4: **(DONE)** Creación de endpoint de consulta de solicitudes para traer aprobadas y no aprobadas dependiendo del rol y reglas de aprobación | 3h |
| HU301-AC5: **(NOT NEEDED)** Agregar nuevo modulo en homepage para aprobación de solicitudes | 1h |
| HU301-AC6: **(DONE)** Refactor de frontend de acuerdo a los cambios en endpoint de solicitudes | 3h |
| _**HU302: Aprobación de solicitudes pendientes**_ |  |
| HU302-AC1: **(DONE)** Crear lógica de selección de regla de aprobación  | 6h |
| HU302-AC2: **(DONE)** Crear la estructura del formulario adicional para registrar los datos de aprobación en la interfaz  | 3h |
| HU302-AC3: **(DONE)** Agregar lógica de visualización para el formulario de aprobación dependiendo del rol y estado de solicitud | 3h |
| HU302-AC4: **(DONE)** Crear endpoint para la actualización de solicitudes de pago | 3h |
| HU302-AC5: **(DONE)** Integrar la interfaz de aprobación con el endpoint de actualización de solicitud | 3h |
| _**HU303: Envío de notificaciones de solicitudes aprobadas vía email**_ |  |
| HU303-AC1: **(DONE)** Creación de estructura del email de aprobación de solicitud | 2h |
| HU303-AC2: **(DONE)** Agregar lógica de envío de email al endpoint de actualización de solicitud | 3h |
| _**HU304: Sistema de Auto aprobaciones**_ |  |
| HU304-AC1: **(DONE)** Creación de modulo de auto aprobaciones | 4h |
| HU304-AC1: **(DONE)** Agregar logica al endpoint de creación de solicitudes para hacer revisión de autoaprobación | 3h |



## HU400 - Procesamiento de Pagos (34h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| HU401: **(DONE)** Consulta de Solicitudes procesadas y pendientes de procesar | 6h |
| _**HU402: Cambio de estado de solicitud a procesado**_ |  | 
| HU402-AC1: **(DONE)** Crear la estructura del formulario adicional para registrar los datos de procesamiento de pago en la interfaz  | 3h |
| HU402-AC2: **(DONE)** Agregar lógica de visualización para el formulario de procesamiento dependiendo del rol y estado de solicitud | 3h |
| HU402-AC3: **(DONE)** Crear endpoint para la actualización de solicitudes de pago con los datos de procesamiento | 3h |
| HU402-AC4: **(DONE)** Integrar la interfaz de procesamiento con el endpoint de procesar solicitud | 3h |
| _**HU403: Envío de notificaciones de solicitudes procesadas vía email**_ |  |
| HU403-AC1: **(DONE)** Creación de estructura del email de procesamiento de solicitud | 2h |
| HU403-AC2: **(DONE)** Agregar lógica de envío de email al endpoint de procesar solicitud | 3h |
| _**HU404: Formulario para agregar la información del pago realizado**_ |  |
| HU404-AC1: **(DONE)** Modificar la estructura de datos para agregar el nuevo flag de "is_payment_processed" | 1h |
| HU404-AC2: **(DONE)** Crear endpoint para actualizar PR con información del pago procesado | 2h |
| HU404-AC3: **(DONE)** Crear estructura del formulario para agregar la información del pago procesado | 3h |
| HU404-AC4: **(DONE)** Integrar el nuevo formulario con el endpoint de actualización de PR | 3h |
| HU404-AC5: **(DONE)** Modificar los filtros de estado para agregar los nuevos estados | 2h |


## HU700 - Actualización de solicitudes de pago (19h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| _**HU701: Actualización de información general en la solicitud de pago**_ |  |
| HU701-AC1: **(DONE)** Creación de endpoint para la actualización de información de solicitud de pago | 3h |
| HU701-AC2: **(DONE)** Diseñar la estructura de la vista para la actualización de información general | 3h |
| HU701-AC3: **(DONE)** Integrar la funcion de actualización en la vista con el backend | 4h |
| _**HU702: Actualización de la información en la aprobación de una solicitud de pago**_ |  |
| HU702-AC1: **(DONE)** Agregar botón de "revisar" en el proceso de solicitud, Modificar endpoint para agregar un nuevo estado de "REVISAR INFORMACION" | 4h |
| HU702-AC2: **(DONE)** Diseñar la estructura de la vista para la actualización de información de aprobación | 3h |
| _**HU703: Actualización de la información de procesamiento de pago de una solicitud de pago**_ |  |
| HU701-AC2: **(DONE)** Diseñar la estructura de la vista para la actualización de información de pago | 3h |

## HU500 - Administración de la plataforma (99h)
| HU | Estimado de Tiempo (Horas)| 
| ----- | :-----: |
| _**HU501: Consulta, creación, actualización y eliminación de usuarios en la plataforma**_ | |
| HU501-AC1: **(DONE)** Crear endpoint para obtener el listado de usuarios en el sistema | 3h |
| HU501-AC2: **(DONE)** Crear estructura de la vista visualizar el listado de usuarios del sistema | 3h |
| HU501-AC3: **(DONE)** Realizar la integración de la vista del listado de usuarios con el backend | 3h |
| HU501-AC4: **(DONE)** Crear endpoint para obtener los detalles de un usuario del sistema | 3h |
| HU501-AC5: **(DONE)** Crear estructura de la vista visualizar los detalles de usuario | 3h |
| HU501-AC6: **(DONE)** Realizar la integración de la vista de de detalles de usuario con el backend | 3h |
| _**HU502: Consulta, creación, actualización y eliminación de categorías en la plataforma**_ |  |
| HU502-AC1: **(DONE)** Crear endpoint para obtener el listado de categorias en el sistema | 3h |
| HU502-AC2: **(DONE)** Crear estructura de la vista de listado de categorias del sistema | 3h |
| HU502-AC3: **(DONE)** Crear endpoints CRUD para categorias | 6h |
| HU502-AC4: **(DONE)** Agregar funcionalidades de CRUD para la vista de listado de categorias | 6h |
| _**HU503: Consulta, creación, actualización y eliminación de sub categorías en la plataforma**_ |  |
| HU503-AC1: **(DONE)** Crear endpoint para obtener el listado de subcategorias en el sistema dependiendo de la categoria | 3h |
| HU503-AC2: **(DONE)** Crear estructura de la vista de listado de subcategorias del sistema | 3h |
| HU503-AC3: **(DONE)** Crear endpoints CRUD para subcategorias | 6h |
| HU503-AC4: **(DONE)** Agregar funcionalidades de CRUD para la vista de listado de subcategorias | 6h |
| _**HU504: Consulta, creación, actualización y eliminación de Departamentos en la plataforma**_ |  |
| HU504-AC1: **(DONE)** Crear endpoint para obtener el listado de departamentos | 3h |
| HU504-AC2: **(DONE)** Crear estructura de la vista del listado de departamentos | 3h |
| HU504-AC3: **(DONE)** Crear endpoints CRUD para departamentos | 6h |
| HU504-AC4: **(DONE)** Agregar funcionalidades CRUD a la vista de listado de departamentos | 6h |
| HU504-AC5: **(DONE)** Crear endpoints para visualizar y actualizar relaciones de departamentos con categorias | 4h |
| HU504-AC6: **(DONE)** Crear estructura de la vista para visualizar y actualizar relaciones departamentos - categorias  | 3h |
| HU504-AC7: **(DONE)** Integrar vista para visualizar y actualizar relaciones departamentos - categorias con backend  | 3h |
| HU504-AC8: Crear endpoints para visualizar y actualizar relaciones de categorías con subcategorías | 4h |
| HU504-AC9: Crear estructura de la vista para visualizar y actualizar relaciones categorías - subcategorías  | 3h |
| HU504-AC10: Integrar vista para visualizar y actualizar relaciones categorías - subcategorías con backend  | 3h |
| _**HU505: Consulta, creación, actualización y eliminación de reglas de aprobación en la plataforma**_ | |
| HU505-AC1: **(DONE)** Crear endpoint de listado de reglas | 3h |
| HU505-AC2: **(DONE)** Crear estructura de vista de listado de reglas | 3h |
| HU505-AC3: **(DONE)** integrar vista de listado de reglas con backend | 3h |
| HU505-AC4: **(DONE)** Crear endpoint para Crear Reglas | 3h |
| HU505-AC5: **(DONE)** Crear estructura del formulario de creación de reglas | 3h |
| HU505-AC6: **(DONE)** Integrar el formulario de creación de reglas con el Backend | 3h |
| HU505-AC7: **(DONE)** Crear endpoint para Actualizar Reglas | 3h |
| HU505-AC8: **(DONE)** Agregar lógica al formulario de creación de reglas para soportar actualizaciones | 3h |
| HU505-AC9: **(DONE)** Integrar la nueva lógica de actualización de reglas con el Backend | 3h |
