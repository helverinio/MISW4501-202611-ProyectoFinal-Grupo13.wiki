# Configuración del ambiente de trabajo DevOps (55 puntos) 

### Parametrización de integración continua / despliegue continuo (10 puntos) 
 *  [Estrategia CI/CD implementada](estrategiacicd)

### Sprint Backlog y asignación por integrante (10 puntos) 

* [Board JIRA](https://team13-final-project.atlassian.net/jira/software/projects/TFP/boards/1/backlog)
### Commits / pullrequest (15 puntos) 

* [Commits sobre rama feature/sprint1](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/commits/feature/srpint1/)
* [PR](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/pulls?q=is%3Apr+is%3Aclosed)

### Flujo de trabajo y estrategia de versionamiento (10 puntos) 

#### Uso de GitFlow y Rama `feature/sprint1`

En el proyecto usamos **GitFlow** como estrategia base de trabajo. Esto significa que la rama `main` representa el código estable de producción y la rama `develop` concentra la integración continua del desarrollo.

Para el **Sprint 1** definimos una rama adicional llamada `feature/sprint1`. Esta rama funciona como una rama de consolidación temporal para reunir los cambios que hacen parte de la entrega del sprint antes de integrarlos en `develop`.

##### ¿Por qué usamos `feature/sprint1`?

- Permite agrupar en un solo punto los desarrollos que hacen parte de la entrega del sprint.
- Facilita validar la funcionalidad completa del sprint sin mezclar de inmediato todos los cambios en `develop`.
- Reduce el riesgo de integrar trabajo incompleto o cambios fuera del alcance de la entrega.
- Sirve como rama de referencia para revisión, pruebas y demostración del incremento entregable.

##### Flujo aplicado en el proyecto

1. Cada cambio se desarrolla en ramas de trabajo derivadas del flujo GitFlow.
2. Los cambios que pertenecen a la entrega del Sprint 1 se integran primero en `feature/sprint1`.
3. Sobre `feature/sprint1` se ejecutan las validaciones necesarias de CI para comprobar estabilidad.
4. Una vez validada la entrega, los cambios se integran en `develop` para continuar el ciclo normal del proyecto.

En resumen, `feature/sprint1` no reemplaza GitFlow, sino que actúa como un **punto de control de integración del sprint**, útil para organizar la entrega y asegurar que lo presentado al monitor corresponda exactamente al alcance comprometido.

### Ejecución de pruebas  (10 puntos) 
### Peer review (opcional) 
### Revisión automática de código (opcional) 

# Evidencias de avance semanal (15 puntos) 

### Burndown chart (5 puntos) 
### Velocity chart (5 puntos) 
### # Value chart (5 puntos) 

# Tablero del Proyecto (15 puntos) 

# Video con evidencias (15 puntos)