# Documentación Técnica de EcoFarm (Wiki)

## Resumen
EcoFarm es un proyecto de Django que implementa una arquitectura en capas para el flujo de pedidos y pagos. El diseño separa las responsabilidades de interfaz, aplicación y dominio mediante CBV, la capa de servicio y patrones de creación (Builder + Factory).

## Arquitectura (En capas)
**Capa de interfaz (Django CBV)**
- Responsable únicamente del análisis de solicitudes y la delegación al servicio.

**Capa de aplicación (Capa de servicio)**
- Orquesta la lógica de negocio y coordina los objetos del dominio.

**Capa de dominio (Patrones de creación)**
- El constructor garantiza la creación válida de pedidos antes de la persistencia.
- La fábrica selecciona el procesador de pagos correcto.

## Componentes principales

### Modelos
- **Order**
- `customer_name`, `customer_email`, `total_amount`, `status`, `created_at`
- **Payment**
- `order`, `provider`, `amount`, `status`, `external_id`, `created_at`

### Servicios
- **OrderPaymentService**
- `create_order_and_payment(data)`

### Generadores
- **OrderBuilder**
- `build(data)` valida y persiste un pedido

### Fábricas / Procesadores
- **PaymentProcessorFactory**
- `get_processor(provider)`
- **DummyPaymentProcessor**
- Simula un flujo de pago exitoso

### Vistas
- **OrderPaymentCreateView (CBV)**
- Gestiona GET (renderizado de formulario) y POST (llamada de servicio)

### Formularios
- **Formulario de Pago de Pedido**
- Valida las entradas del cliente y del pago

## Flujo principal (Pedido + Pago)
1. El usuario envía `Formulario de Pago de Pedido`
2. `CrearVista de Pago de Pedido` valida y llama a `Servicio de Pago de Pedido`
3. `Servicio de Pago de Pedido`:
- Genera el pedido mediante `Generador de Pedidos`
- Selecciona el procesador mediante `Fábrica de Procesadores de Pago`
- Crea el pago y actualiza el estado del pedido

## URL
- `/` → Inicio
- `/order/` → Crear pedido + pago

## Aspectos destacados de la configuración
- `core` en `INSTALLED_APPS`
- `templates/` y `core/templates/` configurados
- `static/` y `media/` configurados
- `CSRF_TRUSTED_ORIGINS` configurado para HTTPS local dev

---

## Diagrama de Clases (Simple)

```mermaid
classDiagram
    class OrderPaymentForm
    class OrderPaymentCreateView
    class OrderPaymentService
    class OrderBuilder
    class PaymentProcessorFactory
    class DummyPaymentProcessor
    class Order
    class Payment

    OrderPaymentCreateView --> OrderPaymentForm
    OrderPaymentCreateView --> OrderPaymentService
    OrderPaymentService --> OrderBuilder
    OrderPaymentService --> PaymentProcessorFactory
    PaymentProcessorFactory --> DummyPaymentProcessor
    Payment --> Order
```
Justificación del Diseño
1) CBV en la Capa de Interfaz
Por qué: Mantiene las vistas simplificadas y enfocadas únicamente en solicitud/respuesta.
Beneficio: Facilita las pruebas y la reutilización.
2) Capa de Servicio para la Lógica de Negocio
Por qué: Centraliza el complejo flujo de pedidos y pagos.
Beneficio: La misma lógica puede reutilizarse desde otros puntos de entrada (API, tareas, CLI).
3) Constructor para la Creación de Pedidos
Por qué: Garantiza la validación antes de la persistencia.
Beneficio: Evita pedidos incompletos o inválidos.
4) Fábrica para el Procesador de Pagos
Por qué: Admite múltiples proveedores de pago de forma transparente.
Beneficio: Principio Abierto/Cerrado; fácil de extender con nuevos proveedores.
5) Campos de Estado Explícitos
Por qué: Ciclo de vida claro para pedidos y pagos.
Beneficio: Auditable y extensible (reembolsos, fallos, reintentos).
6) Plantillas Separadas
Por qué: Aísla los problemas de la IU por página.
Beneficio: Facilita el mantenimiento y la evolución de la IU.