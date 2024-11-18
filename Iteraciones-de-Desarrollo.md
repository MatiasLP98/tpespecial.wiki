## Iteracion 1: Eleccion de tecnologias
- **Objetivo**: Elegir la tecnologia adecuada para realizar la migracion de monolitico a microservicio.
- **Decisiones Tecnicas**: Evaluacion y eleccion de alternativas para desplegar los modulos (contenedores, VMs, serverless).
- **Resultado**: Se utilizaran contenedores para el agil deployment de los modulos a desarrollar. 

## Iteracion 2:  Identificación de Servicios Críticos y Gestión de Escalabilidad
 - **Objetivo**: Elegir los servicios criticos para comenzar la implementacion
 - **Decisiones Tecnicas**: Se seleccionaron los modulos "Clientes", "Pagos" y "Reparto y Rutas" para favorecer la disponibilidad de los mismos.

## Iteracion 3: Desarrollo del servicio de Pedidos y Optimización de la Escalabilidad
- **Objetivo**: Migrar el componente de Pedidos.
- **Decisiones Tecnicas**: Debido a el crecimiento del sistema, es necesario implementar un software de orquestacion para manejar los contenedores (Kubernetes).
- **Resultados Esperados**: Incrementar la disponibilidad, el rendimiento y la confiabilidad del sistema.

## Iteracion 4: Gestion de repartos y optimizacion de rutas
- **Objetivo**: Sistema flexible que permita integrar nuevos algoritmos de optimización o servicios de terceros sin necesidad de grandes modificaciones.
- **Resultados Esperados**: Diseñar el servicio de reparto y rutas como un sistema modular.

## Iteracion 5: desarrollo de estadisticas e incidencias
- **Objetivo**: migrar ambos módulos como microservicios independientes y conectarlos a sus propias bases de datos, utilizando colas de mensajes para sincronizar datos con otros servicios.
- **Resultados esperados**: Realizar la migración de ambos componentes a microservicios de forma exitosa.

## Iteracion 6: Implementacion de API Gateway
- **Objetivo**: Implementar API Gateway para optimizar la comunicación entre los servicios y los clientes.
- **Resultados esperados**: Incrementar la seguridad y robustez del sistema.
