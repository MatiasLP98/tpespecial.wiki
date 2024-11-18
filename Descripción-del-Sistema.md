## Contexto del Proyecto

El sistema actual utiliza una arquitectura monolítica que será migrada a microservicios para mejorar su adaptabilidad y escalabilidad. La nueva arquitectura permitirá administrar cada módulo de forma independiente, facilitando así la implementación de mejoras, la escalabilidad en momentos de alta demanda y la gestión del sistema.

## Arquitectura

El sistema incluye módulos funcionales conectados a dos bases de datos SQL:

   * Clientes: Maneja los datos personales de los clientes y la información de pagos.
   * Pedidos: Almacena información sobre los pedidos y su procesamiento.

Cada módulo funcional será adaptado para funcionar como un microservicio, accediendo a las bases de datos mediante protocolos HTTP/REST. El sistema abarcará componentes críticos como los módulos de "Clientes", "Reparto y Rutas", y "Pagos".