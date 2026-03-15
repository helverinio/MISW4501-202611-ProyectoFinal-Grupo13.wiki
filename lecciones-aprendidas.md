## 1. Introducción

El presente documento recopila las principales lecciones aprendidas durante el desarrollo del Proyecto Final I, en el cual el equipo trabajó en el diseño arquitectónico y validación experimental de una solución para la modernización de la plataforma TravelHub, una plataforma digital de reservas de hospedaje utilizada en múltiples países de Latinoamérica.

Durante el desarrollo del proyecto se enfrentaron diferentes retos técnicos, organizacionales y académicos, propios del diseño de una arquitectura moderna basada en microservicios y orientada a atributos de calidad como desempeño, disponibilidad y escalabilidad.

El objetivo de este documento es registrar las experiencias adquiridas por el equipo con el fin de mejorar el proceso de desarrollo en futuras fases del proyecto y fortalecer las prácticas de trabajo colaborativo.

## 2. Metodología de identificación de lecciones

Las lecciones aprendidas se identificaron a partir de:

* Revisión de las entregas semanales del proyecto.
* Resultados de los experimentos de arquitectura.
* Retroalimentación recibida durante el curso.
* Reflexión del equipo sobre el proceso de trabajo.

Las lecciones se clasificaron en tres categorías principales:

* Lecciones técnicas
* Lecciones de gestión del proyecto
* Lecciones de trabajo en equipo

## Lecciones Técnicas

### 3.1 Importancia de validar decisiones arquitectónicas mediante experimentos

Durante el proyecto se diseñaron experimentos de arquitectura para validar hipótesis técnicas relacionadas con el sistema de reservas y el procesamiento de pagos.

Una de las lecciones aprendidas fue que **validar decisiones arquitectónicas mediante experimentación reduce significativamente la incertidumbre técnica** antes de implementar una solución completa.

Por ejemplo, en el experimento relacionado con el mecanismo de hold de reservas bajo alta concurrencia, se comprobó que el uso de bloqueos a través de Redis permitía evitar condiciones de carrera y garantizar que solo una reserva pudiera completarse cuando múltiples usuarios intentaban reservar la misma habitación simultáneamente.

Esto permitió mejorar la arquitectura propuesta y hacerla viable para cumplir con los requisitos de integridad del sistema.

### 3.2 La concurrencia es uno de los principales retos en sistemas de reservas

El análisis del sistema evidenció que los escenarios de alta concurrencia pueden generar problemas como:

* sobreventa de habitaciones
* inconsistencias en los datos
* degradación del rendimiento

Una lección importante fue comprender que ** los mecanismos de control de concurrencia deben diseñarse desde el inicio de la arquitectura** y no añadirse posteriormente.

Implementar estrategias como:

* control de concurrencia optimista
* bloqueos distribuidos
* manejo adecuado de transacciones

permite mejorar la consistencia del sistema sin afectar significativamente el rendimiento.

### 3.3 Desacoplar los pagos mejora la resiliencia del sistema

El análisis del sistema actual mostró que el servicio de pagos estaba fuertemente acoplado al proceso de reservas, lo que generaba fallos globales cuando ocurrían problemas con proveedores externos.

Una lección importante fue que **desacoplar los servicios mediante comunicación asíncrona mejora la resiliencia del sistema**, permitiendo que las reservas se registren incluso cuando el servicio de pagos presenta fallos temporales.

El uso de **mensajería basada en eventos** permite que los pagos se procesen en segundo plano, evitando bloquear la experiencia del usuario.

### 3.4 Las pruebas de carga revelan problemas que no se observan en pruebas funcionales

Durante las pruebas de estrés realizadas en el proyecto se evidenciaron limitaciones relacionadas con:

* manejo de conexiones concurrentes
* latencias bajo carga
* limitaciones del entorno local de pruebas

Esto permitió entender que las **pruebas de rendimiento son esenciales para validar atributos de calidad como escalabilidad y desempeño**.

Además, se identificó que algunos problemas observados no estaban relacionados con el software, sino con las limitaciones del entorno local de ejecución.

## 4. Lecciones de Gestión del Proyecto

### 4.1 La definición clara del alcance facilita la planificación

En las primeras semanas del proyecto fue necesario definir con claridad:

* épicas
* historias de usuario
* objetivos
* restricciones

Una lección importante fue que **definir adecuadamente el alcance del proyecto facilita la planificación y evita retrabajos posteriores**.

Cuando el alcance está claramente definido, el equipo puede priorizar correctamente las funcionalidades más importantes para el prototipo.

### 4.2 Documentar las decisiones arquitectónicas facilita el trabajo en equipo

Durante el desarrollo del proyecto se generaron diferentes modelos y documentos de arquitectura.

Se identificó que **documentar las decisiones arquitectónicas ayuda a que todos los integrantes del equipo comprendan el sistema de manera consistente**,y facilita que nuevos miembros del equipo comprendan la arquitectura más rápidamente.

### 4.3 La retroalimentación temprana mejora la calidad del proyecto

A lo largo del proyecto se recibieron comentarios y observaciones que permitieron mejorar varios aspectos del diseño.

Una lección importante fue que **incorporar la retroalimentación de manera dinamica y temprana permite corregir errores antes de que se conviertan en problemas mayores**.

Este proceso ayudó al equipo a fortalecer la calidad del diseño y mejorar la claridad de los documentos entregados.

## 5. Lecciones de Trabajo en Equipo

### 5.1 La comunicación constante evita bloqueos en el proyecto

Durante el desarrollo del proyecto fue necesario coordinar tareas entre todos los integrantes del equipo.

Una de las lecciones más importantes fue que **la comunicación constante entre los miembros del equipo permite identificar problemas rápidamente y evitar bloqueos en el avance del proyecto**.

Las comunicación constante a traves de slack permitió:

* revisar avances
* resolver dudas técnicas
* redistribuir tareas cuando fue necesario

### 5.2 La distribución equilibrada de tareas mejora la productividad

El proyecto incluyó diversas actividades, tales como:

* diseño arquitectónico
* desarrollo de prototipos
* ejecución de experimentos
* documentación

Se aprendió que **distribuir las tareas de acuerdo con las habilidades de cada integrante mejora la eficiencia del equipo** y permite avanzar de manera más equilibrada.

### 5.3 La colaboración facilita la resolución de problemas técnicos

En algunos momentos surgieron dificultades técnicas relacionadas con la configuración de herramientas, ejecución de pruebas o interpretación de resultados.

Una lección importante fue que **trabajar de manera colaborativa permite resolver estos problemas más rápidamente**, ya que diferentes integrantes pueden aportar distintas perspectivas y conocimientos.

