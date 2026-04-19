# Configuración del ambiente de trabajo DevOps

### Parametrización de integración continua / despliegue continuo
 *  [Estrategia CI/CD implementada](estrategiacicd)

### Sprint Backlog y asignación por integrante

* [Board JIRA](https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog)
### Commits / pullrequest

* [Commits sobre rama feature/sprint2](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/tree/feature/sprint2)
* [PR](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pulls?q=is%3Apr+is%3Aclosed)

### Flujo de trabajo y estrategia de versionamiento

* [Flujo de trabajo](flujodetrabajo)
* [Estrategia de versionamiento](estrategiaversionamiento)

### Ejecución de pruebas

##### Pruebas Unitarias

* **Ext Payments:**

<img width="923" height="594" alt="image" src="https://github.com/user-attachments/assets/cde5105f-aa4b-4962-b382-3cd63dcd76bd" />

* **Gateway**

<img width="1089" height="708" alt="image" src="https://github.com/user-attachments/assets/0146fcf1-3d10-4b6a-91d4-a8a63c0ec800" />

* **Pagos**

<img width="1295" height="831" alt="image" src="https://github.com/user-attachments/assets/a4d5db92-1e52-458d-affb-ec4f8b568886" />

* **Reservas**

<img width="1297" height="1005" alt="image" src="https://github.com/user-attachments/assets/f20b57c7-6bee-4864-bc3c-f987c6e29f86" />

* **Usuarios**

<img width="1287" height="873" alt="image" src="https://github.com/user-attachments/assets/7ca03fdc-3e5f-4f58-9fb2-89d32c89cdb9" />




### Peer review (opcional) 

Para las integraciones a develop y main, es necesario hacer review de un compañero, como politica implementada y oblicatoria dentro del PR. 

Ejemplo [PR code review](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pull/80)

<img width="1360" height="399" alt="image" src="https://github.com/user-attachments/assets/ab0051b5-b338-42e6-974a-bf2fcb43e364" />

### Revisión automática de código (opcional) 

Se utiliza Copilot en algunas ejecuciones de codigo para validar los cambios. Sin embargo no se adopto formalmente dado que tiene un consumo alto en tiempo de acciones sobre la plataforma que probablemente sobrepase la opcion free(1000 min).

Ejemplo [PR with copilot](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pull/103)

# Evidencias de avance semanal (15 puntos) 

Dado que se ha completado la primera semana del sprint, con una duración total de dos semanas, se logró un avance significativo en el desarrollo de la mayoría de las funcionalidades planificadas. En particular, se evidencian progresos importantes en los módulos de autenticación (login), búsqueda y visualización de detalles.

No obstante, ninguna de las funcionalidades ha sido considerada como finalizada bajo los criterios establecidos en la Definition of Done (DoD). Esto se debe a que, durante el proceso de despliegue en AWS, aún persisten inconvenientes en la correcta comunicación e integración entre los servicios, lo cual impide validar completamente el funcionamiento end-to-end del sistema. Actualmente, el equipo se encuentra trabajando en la resolución de estos problemas de despliegue e integración.

En consecuencia, las métricas y gráficas de reporte correspondientes a la primera semana del sprint reflejan un avance en cero en términos de funcionalidades completadas, dado que ninguna cumple aún con los criterios definidos para su finalización.

### Burndown chart (5 puntos) 

<img width="1435" height="707" alt="image" src="https://github.com/user-attachments/assets/e81f0213-a0b5-40be-bdc7-adc324fd07ff" />

### Velocity chart (5 puntos) 

<img width="609" height="350" alt="image" src="https://github.com/user-attachments/assets/7698807d-6b96-4dd8-a04a-7d2a39511952" />

### Value chart (5 puntos) 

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

<img width="752" height="452" alt="image" src="https://github.com/user-attachments/assets/39dc4637-c22f-4827-805d-efd888268591" />


# Tablero del Proyecto (15 puntos) 

[JIRA](https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1)

[GITHUB](https://github.com/users/helverinio/projects/2)

# Video con evidencias (15 puntos)

https://voicethread.com/myvoice/thread/33045154/187604451?minimalNav=true

[Evidencia movil](https://1drv.ms/v/c/0b08878d6f9562c5/IQD59-I7AP3xSrjXl54wishnAfUweYOvTVidjnF7Rpp27oM?e=PVvCm7)

[Aplicacion web clientes](https://d3hkc7ho8q0zd0.cloudfront.net/)