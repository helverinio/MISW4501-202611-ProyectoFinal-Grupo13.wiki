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

#### Uso de GitFlow y Rama `feature/sprint2`

En el proyecto usamos **GitFlow** como estrategia base de trabajo. Esto significa que la rama `main` representa el código estable de producción y la rama `develop` concentra la integración continua del desarrollo.

Para el **Sprint 2** definimos una rama adicional llamada `feature/sprint2`. Esta rama funciona como una rama de consolidación temporal para reunir los cambios que hacen parte de la entrega del sprint antes de integrarlos en `develop`.

##### ¿Por qué usamos `feature/sprint2`?

- Permite agrupar en un solo punto los desarrollos que hacen parte de la entrega del sprint.
- Facilita validar la funcionalidad completa del sprint sin mezclar de inmediato todos los cambios en `develop`.
- Reduce el riesgo de integrar trabajo incompleto o cambios fuera del alcance de la entrega.
- Sirve como rama de referencia para revisión, pruebas y demostración del incremento entregable.

##### Flujo aplicado en el proyecto

1. Cada cambio se desarrolla en ramas de trabajo derivadas del flujo GitFlow.
2. Los cambios que pertenecen a la entrega del Sprint 2 se integran primero en `feature/sprint2`.
3. Sobre `feature/sprint2` se ejecutan las validaciones necesarias de CI para comprobar estabilidad.
4. Una vez validada la entrega, los cambios se integran en `develop` para continuar el ciclo normal del proyecto.

En resumen, `feature/sprint2` no reemplaza GitFlow, sino que actúa como un **punto de control de integración del sprint**, útil para organizar la entrega y asegurar que lo presentado al monitor corresponda exactamente al alcance comprometido.

### Ejecución de pruebas  (10 puntos) 

Para la semana 1, y de acuerdo con el plan de trabajo y la estrategia de pruebas definida, se llevó a cabo la implementación de pruebas unitarias sobre los diferentes microservicios que componen la solución.

Si bien la estrategia de pruebas no contemplaba esta cobertura en todos los microservicios, el equipo adoptó como criterio de calidad mantener una cobertura mínima del 80% en todos los microservicios desarrollados.

Este nivel de cobertura se ha garantizado de manera continua mediante la integración de procesos automatizados en los flujos de integración continua, particularmente a través de las acciones configuradas en GitHub, las cuales se ejecutan para cada microservicio y permiten validar tanto la correcta ejecución de las pruebas como el cumplimiento de los umbrales de cobertura establecidos.

La evidencia de esta ejecucion esta en las acciones de github en el paso **Run unit test with coverage** [actions](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/actions)

Ejemplo:

<img width="893" height="766" alt="image" src="https://github.com/user-attachments/assets/bff45485-ac38-468b-b9dd-74ddca218d43" />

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