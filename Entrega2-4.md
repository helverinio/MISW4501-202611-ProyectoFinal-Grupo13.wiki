# Evidencias de avance DevOps

### Commits / pullrequest
* [Commits sobre rama main](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/commits/main)
* [PR](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pulls?q=is%3Apr+is%3Aclosed)

### Flujo de trabajo y estrategia de versionamiento  (5 puntos) 

* [Flujo de trabajo](flujodetrabajo)
* [Estrategia de versionamiento](estrategiaversionamiento)

### Release Notes

* Fecha de publicación: 2026-04-26
* Producto: TravelHub  
* Versión global de producto: `v0.2.1`

#### Resumen
Esta entrega corresponde al **Sprint 2** del PoC e incluye capacidades base de autenticación, búsqueda, detalle de propiedad, flujo de reserva y cancelación en Web, además de login y búsqueda en App Móvil.

#### Alcance funcional entregado

##### **Portal Web (HU-W)**
**HU-W-20 – Integración con proveedor de pago**: Servicio de pagos independiente con tokenización, idempotencia, detección de fraude y soporte multi-proveedor. Cumplimiento PCI-DSS.
**HU-W-11 – Consulta de Mis Reservas (web)**: Listado de reservas activas, canceladas e históricas con filtros por fecha, estado y hotel. Paginación y navegación al detalle.

| Sprint | HU | ASR asociados |
|---|---|---|
| Sprint 2 | HU-W-20 - Integración con proveedor de pago - backend | ASR05 - Procesamiento agil de pagos; ASR15 - Cumplimiento PCI-DSS en pagos; ASR20 - Modificabilidad Nuevo Proveedor |
| Sprint 2 | HU-W-20.2 / TFP-131 - Integración con proveedor de pagos - Front TravelHub | ASR05 - Procesamiento agil de pagos; ASR15 - Cumplimiento PCI-DSS en pagos |
| Sprint 2 | HU-M-28 - Detalle y creación de reserva app móvil | ASR03 - Carga rápida detalle de hotel; ASR04 - Creación rápida de una reserva |
| Sprint 2 | HU-M-27 - Visualización y gestión de reservas | ASR06 - Carga rapida del histórico de reservas |
| Sprint 2 | HU-W-11 - Consulta de Mis Reservas web | ASR06 - Carga rapida del histórico de reservas |
| Sprint 2 | HU-P-21 - Login y autenticación de administrador | ASR16 - Protección contra ataques comunes; ASR23 - Autenticación multifactor (MFA) para accesos |
| Sprint 2 | HU-P-25 - Gestión de tarifa | ASR18 - Auditoría de cambios |
| Sprint 2 | HU-P-22 - Dashboard de Reservas | Sin ASR directo específico en el backlog; aplican ASR globales de plataforma según implementación |


#### Notas de versionamiento
- Esta release marca la versión de producto **v0.2.1** para Sprint 2.
- Para este sprint, Web y Backend se reportan bajo la versión global del producto.


#### Trazabilidad de entrega (Sprint 2)
- Sprint: 2
- Versión producto: `v0.2.1`
- Estado: Entregado
- Canales: Web, App Móvil y Portal Administradores

<img width="421" height="71" alt="image" src="https://github.com/user-attachments/assets/e2050cc3-4d38-488e-b411-8dfdc2c9353b" />


[Evidencias decumplimiento de ASR](cumplimiento-asr)

## Ejecución de pruebas  (10 puntos) 

#### Evidencia pruebas App movil

* [evidencia ejecución de pruebas.pdf](https://github.com/user-attachments/files/26649470/evidencia.ejecucion.de.pruebas.pdf)

#### Evidencia pruebas App web clientes

##### Pruebas Unitarias

* **Gateway**
<img width="962" height="717" alt="image" src="https://github.com/user-attachments/assets/73de0f64-75ff-4592-865c-f7b5b35c8381" />

* **Pagos**
<img width="1240" height="822" alt="image" src="https://github.com/user-attachments/assets/9b70e724-e27d-47ba-9359-536af57fc553" />

* **reservas**
<img width="1287" height="1014" alt="image" src="https://github.com/user-attachments/assets/14d3562b-f319-4c33-bc1d-237de5e7a472" />

* **usuarios**
<img width="868" height="761" alt="image" src="https://github.com/user-attachments/assets/bb0da3e8-757c-44c3-847c-476be4d0c335" />

##### Pruebas E2E

https://github.com/user-attachments/assets/851e06ef-c8a9-4663-84b7-060acf0e45cb


##### Pruebas Manuales

Se reportan los siguientes errores:

|ID|Plataforma|Descripción|link|
|--|--|--|--|
|01|Movil|Login con usuario genera error|[ID](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/issues/131?reload=1)|
|02|Web|Email no llega|[ID](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/issues/137)|

# Evidencias de cierre sprint (30 puntos) 

## Burndown chart (5 puntos) 

Para el sprint 2 aun no se han cerrado HU, dado que no han cumplido todos los criterios de acptación. En general las que ya se desarrollaron, se debe validar el ASR.

<img width="1442" height="737" alt="image" src="https://github.com/user-attachments/assets/1d60f064-ec79-433a-a24f-736eb82c1554" />

## Velocity chart (5 puntos) 
<img alt="image" src="https://github.com/user-attachments/assets/ebb149ed-e12d-468e-957f-6041435b80ac" />

## Value chart (5 puntos) 
| Sprint | Historia de Usuario | Business Value |
|--------|--------------------|----------------|
| 1 | HU-M-26 Búsqueda de hospedaje desde la app | 7 |
| 1 | HU-W-19 - Creación de reservas | 10 |
| 1 | TFP-15.1 HU-W-19 - Carrito de reserva con hold temporal | 10 |
| 1 | HU-M-34 Login de Usuario viajero desde la app | 1 |
| 1 | HU-W-13 Cancelación de una reserva Web | 3 |
| 1 | HU-W-32 Login de Usuario viajero | 1 |
| 1 | HU-W-17 Búsqueda avanzada de hospedaje | 7 |
| 1 | HU-W-18 Visualización del detalle de la propiedad | 7 |
| 1 | TFP-15.2 HU-W-19 Confirmación visual y por correo electrónico | 3 |
| 2 | HU-W-20 Integración con proveedor de pago - backend | 10 |
| 2 | HU-M-28 Detalle y creación de reserva app móvil | 10 |
| 2 | HU-M-27 Visualización y gestión de reservas | 3 |
| 2 | HU-W-11 Consulta de "Mis Reservas" Web | 1 |
| 2 | HU-P-21 Login y autenticación de administrador | 1 |
| 2 | TFP-130 HU-W-20.1 Integración Front proveedor | 1 |
| 2 | HU-P-25 Gestión de tarifa | 3 |
| 2 | TFP-131 HU-W-20.2 Integración Front TravelHub | 1 |
| 2 | HU-P-22 Dashboard de Reservas | 3 |
| 3 | HU-W-31 Registro de Usuario viajero | 1 |
| 3 | HU-M-33 Registro de Usuario viajero desde la app | 1 |
| 3 | HU-P-23 Detalle de reserva con opción confirmar/rechazar | 3 |
| 3 | HU-P-24 Reporte de ingresos por mes gráfico y tabla | 3 |
| 3 | HU-M-29 Notificaciones push app móvil | 1 |
| 3 | HU-M-30 Check-in mediante código QR | 1 |
| 3 | HU-W-15 Notificaciones de estado Web | 1 |
| 3 | HU-M-12 Consulta de "Mis Reservas" Móvil | 3 |
| 3 | HU-M-14 Cancelación de una reserva Móvil | 3 |
| 3 | HU-W-34 Calificar hotel | 1 |
| **Total** |  | **100** |

<img width="900" height="541" alt="image" src="https://github.com/user-attachments/assets/c49bda91-78a1-46b4-bbf2-bd8a57b1f1a6" />

## Releaseburndown chart (5 puntos) 
<img  alt="image" src="https://github.com/user-attachments/assets/8c5643f6-9352-4409-a7f1-4ec6c3c5dc05" />

## Codecoverage chart (5 puntos) 

| Microservicio | Tests (passed) | Cobertura total |
|---|---:|---:|
| usuarios | 54 | 94% |
| reservas | 86 | 83% |
| pagos | 22 | 82% |
| ext-payments | 11 | 86% |
| gateway | 156 | 83% |

**Total tests ejecutados:** 329

**Cobertura agregada (ponderada por lineas):** 85%

- Lineas totales medidas: 3295
- Lineas cubiertas: 2791
- Lineas no cubiertas: 504

<img width="913" height="649" alt="image" src="https://github.com/user-attachments/assets/84a4cbc3-e089-4c65-85ec-748c69e467b0" />

## Retrospectiva (5 puntos) 
https://team13-final-project.atlassian.net/wiki/spaces/T/whiteboard/23101441

# Historias de usuario detalladas del Sprint 2

## Detalle de las historias de usuario del Spint 2
https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog

# Tablero del Proyecto (10 puntos) 

[JIRA](https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog)

[GITHUB](https://github.com/users/helverinio/projects/2)

# Video con evidencias incluido funcionalidad (15 puntos) 

[video voice thread](https://voicethread.com/myvoice/thread/33147182)

### [Portal Web]
* [url del portal web](https://d3hkc7ho8q0zd0.cloudfront.net/)
* Usuario: juan.perez@example.com
* Password: SecurePassword123!

### [App movil]

* Archivo APK de la aplicación: [20260410_1_Travel_Hub.apk](https://uniandes-my.sharepoint.com/:u:/g/personal/f_suarezb_uniandes_edu_co/IQCSbE0ulrsvRrLMZctLEZaPAY1E0SNy0kCR6hmdrTs01IQ?e=Iq1Mzb)
* Username: [orlando@example.com](mailto:orlando@example.com)
* Contraseña: password2
