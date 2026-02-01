# Hoja de trabajo 

## Objetivos de negocio
* **Incrementar ingresos:** Aumentar los ingresos de la plataforma en aproximadamente **25%** en el horizonte definido por la dirección, apoyado en mejoras de conversión y eficiencia operativa.
* **Reducir abandono de carrito:** Disminuir la tasa de abandono del carrito del **25–30%** actual a un rango **8–10%**, mejorando la experiencia de búsqueda y el desempeño extremo a extremo.
* **Cumplimiento y confianza:** Alcanzar cumplimiento de seguridad y regulatorio (p. ej., **PCI-DSS** para pagos y lineamientos de protección de datos como **GDPR**) para reducir riesgo legal/reputacional y fortalecer la confianza.

***
## Restricciones de negocio
* **El proyecto debe completarse en 16 semanas (MVP):** 8 semanas para diseño de arquitectura y 8 semanas para construcción/ajustes del prototipo funcional, con demostración final en la semana 16.
* **Equipo reducido:** El desarrollo debe ser ejecutable por un equipo pequeño (5 personas), por lo que el alcance se limita a un **MVP** demostrable.
* **Presupuesto limitado:** Se prioriza el uso de **tecnologías open-source** y se debe demostrar viabilidad técnica antes de inversiones mayores.
* **Continuidad operativa:** El sistema actual debe **seguir operando durante toda la transformación**, por lo que la estrategia debe ser gradual y sin interrupciones.
* **Alcance acotado a PoC:** No incluye despliegue completo en producción, migración de datos históricos ni integración real con todos los PMS (pueden usarse mocks/datos simulados).

***
## Restricciones de tecnología

**1. Cloud-agnostic (portabilidad):**
> La solución debe diseñarse y desplegarse de forma **cloud-agnostic**, evitando servicios propietarios que generen *vendor lock-in*.

**2. Arquitectura distribuida orientada a servicios:**
> La solución debe adoptar una arquitectura **moderna, distribuida y resiliente**, con servicios desacoplados y contratos claros (APIs), para escalar por módulos y reducir acoplamiento.

**3. Pagos desacoplados y comunicación asíncrona:**
> El servicio de pagos debe ser un componente **independiente**, con procesamiento **asíncrono** (eventos, reintentos) para que fallas en pagos no degraden búsqueda ni reservas.

**4. Integración (PMS) en tiempo casi real:**
> La sincronización de inventario debe soportar integraciones por **webhooks/eventos**, con actualizaciones frecuentes (objetivo en minutos, no batch por horas).

**5. Seguridad por diseño en pagos y datos sensibles:**
> El sistema **no debe almacenar datos crudos de tarjeta**; debe usar **tokenización** con el proveedor de pagos y cifrado en tránsito (TLS 1.2+), además de auditoría de operaciones sensibles.

***
## Requisitos de calidad
* **Latencia (rendimiento):**
  * Búsqueda de hospedaje: **≤ 800 ms (p95)**  
  * Detalle de propiedad: **≤ 500 ms (p95)**  
  * Creación de reserva: **≤ 1.5 s (p95)**  
  * Procesamiento de pago: **≤ 3 s (p95)**
* **Disponibilidad y resiliencia:**
  * Disponibilidad objetivo: **≥ 99.95% mensual**  
  * Recuperación ante desastre: **RTO ≤ 15 min** y **RPO ≤ 5 min**  
  * Despliegues sin interrupciones (**zero-downtime**) con estrategias tipo **blue-green** o **canary**
* **Seguridad y cumplimiento:**
  * Cumplimiento **PCI-DSS** (tokenización + auditoría)  
  * Cifrado en tránsito **TLS 1.2+** y cifrado de datos sensibles en reposo  
  * Control de acceso basado en roles (**RBAC**) y autenticación fuerte para usuarios administrativos (**MFA**)
* **Mantenibilidad (facilidad de modificación):**
  * Agregar un nuevo proveedor de pago: **≤ 40 horas-hombre**  
  * Cambiar una política de cancelación: **≤ 8 horas-hombre** (impactando un servicio, no múltiples módulos)  
  * Pruebas automatizadas para servicios críticos: **≥ 80%** de cobertura y documentación de APIs (OpenAPI/Swagger) actualizada

***
## Backlog de arquitectura

**Plataforma escogida:**