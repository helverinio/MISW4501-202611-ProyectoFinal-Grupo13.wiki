# Evidencias de avance DevOps

### Commits / pullrequest
* [Commits sobre rama main](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/commits/main)
* [PR](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pulls?q=is%3Apr+is%3Aclosed)

### Sprint Backlog y asignación por integrante

* [Board JIRA](https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog)
### Commits / pullrequest

* [Commits sobre rama feature/sprint2](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/tree/feature/sprint2)
* [PR](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pulls?q=is%3Apr+is%3Aclosed)

### Flujo de trabajo y estrategia de versionamiento

* [Flujo de trabajo](flujodetrabajo)
* [Estrategia de versionamiento](estrategiaversionamiento)

### Release Notes

* Fecha de publicación: 2026-04-26
* Producto: TravelHub  
* Versión global de producto: `v0.2.1`

#### Resumen
Esta entrega corresponde al **Sprint 2** del PoC e incluye capacidades base de autenticación, búsqueda, detalle de propiedad, flujo de reserva y cancelación en Web, además de login y búsqueda en App Móvil.

#### Alcance funcional entregado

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


[Evidencias de cumplimiento de ASR](cumplimiento-asr)

## Ejecución de pruebas  (10 puntos) 

### Evidencia pruebas App movil

* [00 Links y reportes de pruebas.pdf](https://github.com/user-attachments/files/27108003/00.Links.y.reportes.de.pruebas.pdf)


### Evidencia pruebas App web clientes

##### Pruebas Unitarias

* **Gateway**
<img width="1252" height="792" alt="image" src="https://github.com/user-attachments/assets/b1f8d050-c6a8-43a1-a94f-ab679e636705" />

* **Pagos**
<img width="1282" height="827" alt="image" src="https://github.com/user-attachments/assets/9e0a06df-de33-4be5-a7ba-d107d739cac8" />

* **reservas**
<img width="1310" height="1002" alt="image" src="https://github.com/user-attachments/assets/ac07cd98-beb4-482c-ad33-b3c94139389d" />

* **usuarios**
<img width="1234" height="859" alt="image" src="https://github.com/user-attachments/assets/ac0e8ba5-fce9-4d68-9ef5-e65ab4af28c0" />

##### Pruebas E2E


https://github.com/user-attachments/assets/fc1e1195-c757-48b1-acd3-d2046a43128c



##### Pruebas Manuales

Se reportan los siguientes errores:

|ID|Plataforma|Descripción|link|Estado|
|--|--|--|--|--|
|01|Movil|Login con usuario genera error|[ID](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/issues/131?reload=1)|Cerrado|
|02|Web|Email no llega|[ID](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/issues/137)|Cerrado|

# Evidencias de cierre sprint (30 puntos) 

## Burndown chart (5 puntos) 

<img width="1422" height="669" alt="image" src="https://github.com/user-attachments/assets/d8553768-f94a-4d84-8bee-9e31fda853c4" />

## Velocity chart (5 puntos) 
<img width="1452" height="766" alt="image" src="https://github.com/user-attachments/assets/0a9f1d2a-f5ab-422d-bc80-66f233d686e6" />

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
<img width="907" height="550" alt="image" src="https://github.com/user-attachments/assets/a8f6b8eb-ad71-40ce-a8d2-0755fbe320b9" />

## Releaseburndown chart (5 puntos) 
<img alt="Relase Burndown Chart" src="https://github.com/user-attachments/assets/775fb402-5d82-4f6e-8c56-6d38cafad2f5" />


## Codecoverage chart (5 puntos) 

| Microservicio | Tests S1 | Tests S2 | Cobertura S1 | Cobertura S2 | Δ |
|---|---:|---:|---:|---:|---:|
| usuarios | 54 | 73 | 94% | 83% | -11 pp |
| reservas | 86 | 111 | 83% | 83% | — |
| pagos | 22 | 32 | 82% | 80% | -2 pp |
| ext-payments | 11 | 11 | 86% | 86% | — |
| gateway | 156 | 224 | 83% | 95% | +12 pp |

**Total tests ejecutados:** 451 (+122 vs Sprint 1)

**Cobertura agregada (ponderada por lineas):** 86% (+1 pp vs Sprint 1)

- Lineas totales medidas: 3 690 (+395 — código nuevo de Sprint 2)
- Lineas cubiertas: 3 160
- Lineas no cubiertas: 530

<img width="863" height="613" alt="image" src="https://github.com/user-attachments/assets/649629cd-3d97-4a3c-a2db-f221ee576885" />

## Retrospectiva (5 puntos) 
https://team13-final-project.atlassian.net/wiki/spaces/T/whiteboard/28737732?atl_f=PAGETREE

# Historias de usuario detalladas del Sprint 3

## Detalle de las historias de usuario del Spint 3
https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog

# Tablero del Proyecto (10 puntos) 

[JIRA](https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog)

[GITHUB](https://github.com/users/helverinio/projects/2)

# Video con evidencias incluido funcionalidad (15 puntos) 

[video voice thread](https://voicethread.com/myvoice/thread/33216339/188864672)

### [Portal Web]
* [url del portal web](https://d3hkc7ho8q0zd0.cloudfront.net/)
* Usuario: juan.perez@example.com
* Password: SecurePassword123!

### [Portal Admin]
* [url del portal admin](https://d21pufplfuuvcd.cloudfront.net/login)
* Usuario: helvertw@gmail.com
* Password: Admin12345*
* TOken: Desde la app unicamente

### [App movil]

* Archivo APK de la aplicación: [20260423_2_Travel_Hub_V_0_2_1.apk](https://1drv.ms/u/c/0b08878d6f9562c5/IQAIVb7a6MbFSrt0Pi68EFAWAQiRr6KSha7gum5tZj0o2VQ?e=awQbiS)
* Username: [orlando0422@example.com](mailto:orlando0422@example.com)
* Contraseña: password2
