# **Visión de arquitectura**

## **Problema de negocio a resolver**

La plataforma actual de TravelHub presenta dos problemas críticos que impactan directamente los ingresos y la satisfacción del usuario:

1. Alto abandono del carrito (25–30%), causado por tiempos de respuesta elevados y una experiencia inconsistente entre los canales web y móvil.

2. Gestión ineficiente de reservas y comunicación con el usuario, que genera altos volúmenes de tickets operativos y baja autonomía para los viajeros.

Estos problemas afectan la conversión, incrementan los costos operativos y reducen la competitividad frente a otras plataformas del mercado.

## **Objetivos de los stakeholders**

1. Alta Dirección: Reducir el abandono del carrito al 8–10% y mejorar la conversión.

2. Usuarios finales: Realizar búsquedas y reservas rápidas, claras y confiables desde web y móvil.

3. Equipo de Operaciones: Disminuir la carga operativa asociada a consultas y cambios de reservas.

4. Equipo de Tecnología: Implementar una arquitectura escalable y mantenible dentro de las restricciones del proyecto.

## **Riesgos**

1. Complejidad arquitectónica: La adopción de servicios desacoplados puede aumentar la complejidad si no se definen contratos claros.

2. Riesgo de desempeño: Una mala gestión de caché o concurrencia puede afectar los tiempos de respuesta esperados.

3. Riesgo de adopción: Cambios en la experiencia pueden requerir adaptación por parte de los usuarios.

## **Restricciones de negocio y tecnología**

1. Tiempo total de ejecución: 16 semanas.

2. Equipo reducido (máximo 5 personas).

3. Presupuesto limitado.

4. El sistema actual debe continuar operativo durante el desarrollo.

5. Arquitectura cloud-agnostic y orientada a servicios.

6. Cumplimiento básico de estándares de seguridad y buenas prácticas.

## **Esfuerzo estimado para construir la aplicación**

Arquitectura: 5 personas durante 8 semanas.

Desarrollo: 5 personas durante 8 semanas.

Esfuerzo total estimado: 5 personas orientadas a la construcción de un MVP funcional, con una disponibilidad de 12 horas semanales/hombre, dando como resultado 960 horas en la ejecución del proyecto.

## **Modelo de contexto**

[Link Modelo](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=C1~rBiuJ_CEB#)
<img width="4000" height="600" alt="image" src="https://github.com/user-attachments/assets/e59024c6-65b7-48a3-98e4-b65094f64d60" />

## **Modelo de dominio**

[Link Modelo](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=0_0#)
<img width="4000" height="600" alt="image" src="https://github.com/user-attachments/assets/aa0757f9-d0bc-41c0-9dae-644ed2febd13" />

## **Modelo de componentes**

[Link Modelo](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=vNasurem9IUx#)
<img width="4000" height="600" alt="image" src="https://github.com/user-attachments/assets/95541495-6c35-4666-a30c-4cb75536f978" />

## **Modelo de despliegue**

[Link Modelo](https://lucid.app/lucidchart/f2e2042a-68d4-437c-8258-9e607ca598cb/edit?beaconFlowId=20084AFD15ADE25B&invitationId=inv_fcd0e669-ac78-4386-b576-b1af3718cbfd&page=0~ssqfcxV.yK#)
<img width="4000" height="600" alt="image" src="https://github.com/user-attachments/assets/200ab340-3c59-4674-8781-20a188d8d983" />
