# 1. Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR

## 1.1. Avance en la ejecución de los experimentos que se realizaron para la validación de los ASR
 * Diseño Experimento Número 1: [Diseño de experimento_1.pdf](https://github.com/user-attachments/files/25463510/Diseno.de.experimento_opcion_A.pdf)
 * Diseño Experimento número 2:[Diseño de experimento_2.pdf](https://github.com/user-attachments/files/25463513/Diseno.de.experimento_opcion_B.pdf)

  |Tarea|Esfuerzo Estimado|Esfuerzo desarrollado|
  |--|--|--|
  |E1 - Crear Base de datos para prueba del microservicio de reserva|2h|2h|
  |E1 - Crear el microservicio de Reserva con la lógica de negocio necesaria|8h|4h|
  |E1 - Realizar las pruebas solicitadas|2h|0h|
  |E1 -  Generar reporte|2h|0h|
  |E2 - Desarrollo Base de Datos Reservas -Pagos|2h|2h|
  |E2 - Desarrollo microservicio de Pagos -Pagos|12h|6h|
  |E2 - Desarrollo microservicio de reservas con lógica de negocio|8h|8h|
  |E2 - Desplegar el MessageBroker.|8h|4h|
  |E2 - Desarrollo PSP externo que simule la operación de un PSP.|12h|10h|
  |E2 -  Realización de pruebas.|6h|1h|
  |E2 -  Reportes.|2h|0h|

* Avance del experimento 1: 43%
* Avance del experimento 2: 62%

* Avance de la Implementacion del Experimento 2 (Consistencia y resiliencia de pagos asíncronos):
> * Link al repositorio: [Repo](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13)
> * Notas:
> > * Avance en la validación de la idempotencia
> > * Pendiente: validación de la resiliencia

## 1.2. Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR
* Experimento 2 (Consistencia y resiliencia de pagos asíncronos):
> * Al realizar la implementación del experimento, evidenciamos la necesidad de incorporar un webhook para recibir las actualizaciones de los pagos desde el servicio externo. Es importante aclarar que la implementación ya cuenta con este mecanismo de comunicación; sin embargo, la modificación de los diagramas se realizará en la entrega de la semana 7.

# 2. Avances del prototipo versión web/móvil

## 2.1. Avance de la versión web que incluye navegación a la funcionalidad definida

* Prototipo portal administradores: [Portal](https://www.figma.com/proto/VV07DbXSsg23RJ2eJuCk5S/TravelHub?node-id=16-2&p=f&t=7KZTDCUjW9JxxL7W-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=16%3A2)

* Prototipo web: [web](https://www.figma.com/proto/VV07DbXSsg23RJ2eJuCk5S/TravelHub?node-id=53-531&p=f&t=q3X0UOzL3eeuhtWN-1&scaling=min-zoom&content-scaling=fixed&page-id=49%3A21&starting-point-node-id=53%3A531)

## 2.2. Avance de la versión móvil que incluye navegación sobre la funcionalidad definida

* Prototipo movil: [movil](https://www.figma.com/proto/VV07DbXSsg23RJ2eJuCk5S/TravelHub?node-id=79-3418&p=f&t=8kexgxkmtGGBBjwM-1&scaling=min-zoom&content-scaling=fixed&page-id=66%3A1159&starting-point-node-id=73%3A893&show-proto-sidebar=1)

## 2.3. Implementación de condiciones de usabilidad (Accesibilidad, Localización, Internacionalización)

En esta iteración del prototipo versión web y móvil, se implementaron condiciones de usabilidad enfocadas en tres dimensiones clave: Accesibilidad (a11y), Localización (l10n) e Internacionalización (i18n).

El objetivo fue garantizar que la solución no solo sea funcional, sino también inclusiva, adaptable a múltiples regiones y preparada para operar en diferentes idiomas.

#### Accesibilidad (Accessibility – a11y)

Se aplicaron principios de accesibilidad para asegurar que el sistema pueda ser utilizado por personas con diferentes capacidades y contextos tecnológicos.

* **Navegación por teclado (Prototipo - Web)**

> * Todos los elementos interactivos (botones, enlaces, inputs, modales) pueden ser utilizados mediante teclado.
> * Se respeta un orden lógico de navegación con la tecla Tab.
> * Los elementos presentan indicador visible de foco. 
> * Los modales mantienen el foco interno hasta su cierre.

<img width="588" height="91" alt="image" src="https://github.com/user-attachments/assets/b72941cf-3586-4654-bc33-4e824127520f" />

* **Formularios accesibles**

> * Todos los campos cuentan con label descriptivo.
> * Los mensajes de error son claros y accionables.
> * Se evita el uso exclusivo de color para indicar errores.

<img width="435" height="395" alt="image" src="https://github.com/user-attachments/assets/53719c24-428e-49b0-ae8d-5e5d633a0104" />
<img width="608" height="589" alt="image" src="https://github.com/user-attachments/assets/dc1e8715-28f3-4636-b45b-1b7566d2cc88" />


* **Contraste y legibilidad**

> * Se validó contraste adecuado entre texto y fondo.
> * Tamaños de fuente legibles en web y móvil.
> * Estados visibles: hover, focus, disabled y loading.

<img width="328" height="57" alt="image" src="https://github.com/user-attachments/assets/bf5bd681-4af0-40f3-85de-f23ff187441d" />
<img width="327" height="56" alt="image" src="https://github.com/user-attachments/assets/84b2b81f-d305-4c3a-ba31-7464e866a450" />
<img width="326" height="54" alt="image" src="https://github.com/user-attachments/assets/b435bfe1-6181-4f9f-bc54-5d8a18a8ae26" />


* **Retroalimentación al usuario**

> * Estados de carga (loading / skeleton).
> * Mensajes claros en ausencia de resultados.
> * Confirmaciones explícitas en acciones críticas (ej. reserva o pago).

<img width="519" height="265" alt="image" src="https://github.com/user-attachments/assets/2bf90ca1-281d-4e21-95e4-0daba18987dc" />

#### Localización (Localization – l10n)

Se implementaron configuraciones para adaptar el contenido según la región del usuario.

* **Moneda y formato numérico**

> * Los precios se muestran con símbolo y formato correspondiente al país.
> * Separadores decimales y de miles configurables.
> * Adaptación automática al cambiar región.


<img width="437" height="179" alt="image" src="https://github.com/user-attachments/assets/0c2d5332-269d-456d-a0bf-aaaedd4a3b96" />

#### Internacionalización (Internationalization – i18n)

La arquitectura del frontend fue preparada para soportar múltiples idiomas sin modificar la lógica del sistema.

* ** Externalización de textos**

> * Los textos no están hardcodeados en los componentes.
> * Uso de archivos de recursos por idioma (ej. ES / EN).
> * Estructura preparada para agregar nuevos idiomas.
> * Implementación de selector visible en web.
> * Opción configurable desde configuración en móvil.
> * Persistencia de idioma seleccionado.

<img width="437" height="179" alt="image" src="https://github.com/user-attachments/assets/78075039-6cba-4ea0-9dea-76754355493b" />

* **Adaptabilidad de interfaz**

> * Componentes diseñados para soportar expansión de texto.
> * Evita desbordamiento cuando el idioma cambia.
> * Layout flexible y responsive.

Conclusión

El prototipo versión web y móvil incorpora condiciones fundamentales de usabilidad alineadas con estándares modernos de desarrollo digital.

Se garantiza:

* Inclusión mediante accesibilidad básica funcional.
* Adaptación regional mediante localización.
* Escalabilidad internacional mediante internacionalización.

Estas capacidades permiten que la plataforma esté preparada para operar en múltiples países, monedas e idiomas, manteniendo coherencia visual, claridad de información y experiencia consistente para el usuario.

# 3. Documento de arquitectura ajustado
 
**Aun no se realizan ajustes de arquitectura**

## Modelos de arquitectura

**Modelo de dominio**

[Modelo de dominio](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=foMy3eJEGPPe#)

**Modelo de componentes**

[Modelo de componentes](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=vNasurem9IUx#)

**Modelo de despliegue**

[Modelo de despliegue](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=0~ssqfcxV.yK#)

**Diagrama de Secuencia**

Flujo de pago asíncrono usando colas AWS MQ.

<img width="1349" height="635" alt="image" src="https://github.com/user-attachments/assets/45f8f5d4-ae91-4682-8ca4-d16377682bb7" />


**Diagrama de Estado reserva**

Estados de reserva con hold de 15 min.

<img width="1188" height="739" alt="image" src="https://github.com/user-attachments/assets/3905c571-9dea-4efe-ab81-01ae918a4302" />

**Diagrama de estado de Pagos**

<img alt="Blank diagram - UML sequence_ User login overview" src="https://github.com/user-attachments/assets/d0006b1e-9967-4ded-9f4f-208cfae34567" />


**Diagrama de clases MS Usuario**

[ Diagrama de clases MS Usuario](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=vGMymB5Vs52E#)

**Diagrama de clases MS Pagos**

[ Diagrama de clases MS Pagos](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=.uNyt0Dfm_xp#)

**Diagrama de clases MS Reservas**

[ Diagrama de clases MS Reservas](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=tYMygSI6swPZ#)


## Diseño detallado de arquitectura

[Documento - Diseño detallado de Arquitectura](https://github.com/user-attachments/files/25320513/Diseno_Detallado_Arquitectura.pptx)


# 4. Plan de trabajo y tablero

[tablero](https://github.com/users/helverinio/projects/2)

# 5. Video con evidencias

[Video evidencias](https://voicethread.com/myvoice/thread/32991350/187158908?minimalNav=true)