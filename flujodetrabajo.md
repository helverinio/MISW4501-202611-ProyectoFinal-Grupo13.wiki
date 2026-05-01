#### Uso de GitFlow y Rama `feature/sprint3`

En el proyecto usamos **GitFlow** como estrategia base de trabajo. Esto significa que la rama `main` representa el código estable de producción y la rama `develop` concentra la integración continua del desarrollo.

Para el **Sprint 3** definimos una rama adicional llamada `feature/sprint3`. Esta rama funciona como una rama de consolidación temporal para reunir los cambios que hacen parte de la entrega del sprint antes de integrarlos en `develop`.

##### ¿Por qué usamos `feature/sprint3`?

- Permite agrupar en un solo punto los desarrollos que hacen parte de la entrega del sprint.
- Facilita validar la funcionalidad completa del sprint sin mezclar de inmediato todos los cambios en `develop`.
- Reduce el riesgo de integrar trabajo incompleto o cambios fuera del alcance de la entrega.
- Sirve como rama de referencia para revisión, pruebas y demostración del incremento entregable.

##### Flujo aplicado en el proyecto

1. Cada cambio se desarrolla en ramas de trabajo derivadas del flujo GitFlow.
2. Los cambios que pertenecen a la entrega del Sprint 2 se integran primero en `feature/sprint2`.
3. Sobre `feature/sprint3` se ejecutan las validaciones necesarias de CI para comprobar estabilidad.
4. Una vez validada la entrega, los cambios se integran en `develop` para continuar el ciclo normal del proyecto.

En resumen, `feature/sprint3` no reemplaza GitFlow, sino que actúa como un **punto de control de integración del sprint**, útil para organizar la entrega y asegurar que lo presentado al monitor corresponda exactamente al alcance comprometido.
