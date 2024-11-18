## Clientes

**Descripción**: Permite el registro y la gestión de datos personales de los clientes.

**Requerimientos Funcionales**:
- Permitir al cliente registrarse.
- Consultar sus datos personales.
- Consultar datos sobre un cliente en específico (administrador).
- Dar de alta, baja o modificar datos de clientes (administrador).

## Pedidos

**Descripción**: Gestiona el procesamiento de pedidos, con un límite de intentos y una cadena de fases de autorización.

**Requerimientos Funcionales**:
- Realizar un pedido de productos dentro de los 3 intentos.
- El pedido debe estar aprobado en cada una de las 3 fases para poder hacerse efectivo:
  - **Preprocesado**
  - **Autorización**
  - **Aceptación**
- Debe permitir el escalado dependiendo de la demanda.
- Proveer un medio para gestionar todas las peticiones de los pedidos de clientes.

## Reparto y Rutas

**Descripción**: Planificación y optimización de rutas para los transportes de reparto.

**Requerimientos Funcionales**:
- Planificación y gestión de rutas de transporte y reparto.
- Selección de algoritmos de optimización de rutas en base a la demora del camión.
- Desacoplamiento del funcionamiento del componente para mejorar la eficiencia.
- Proveer un medio para gestionar las incidencias en el reparto.

## Estadísticas

**Descripción**: Proporciona información en tiempo real de pedidos y ubicaciones de los camiones.

**Requerimientos Funcionales**:
- Permitir consultar datos en tiempo real sobre pedidos y situación de los camiones.
- Permitir consultar métricas sobre clientes.

## Incidencias

**Descripción**: Reporta problemas durante las entregas.

**Requerimientos Funcionales**:
- Permitir reportar cualquier error durante la ruta, como roturas de camiones o entregas demoradas/no realizadas.
- Monitorear y detectar posibles incidentes o contratiempos que puedan afectar a los tiempos de entrega.

## Pagos

**Descripción**: Proporciona una pasarela de pagos segura mediante la integración con MercadoLibre.

**Requerimientos Funcionales**:
- Integración con la pasarela de pagos de MercadoLibre.
