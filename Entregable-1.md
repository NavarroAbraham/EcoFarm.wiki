# Wiki Técnica - EcoFarm Architecture

## 1. Justificación de la Estructura de Carpetas

### Estructura Actual
```
EcoFarm/
├── core/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── services.py
│   ├── forms.py
│   └── templates/
└── manage.py
```

### Justificación de Diseño

#### **Separación por Responsabilidades (SRP)**
- **models.py**: Define la capa de persistencia (ORM Django)
- **views.py**: Gestiona HTTP requests/responses (MVC/API)
- **services.py**: Lógica de negocio independiente de la presentación
- **serializers.py**: Validación y transformación de datos
- **forms.py**: Validación específica para HTML forms

#### **Ventajas**

| Capa | Responsabilidad | Beneficio |
|------|-----------------|-----------|
| **Models** | Persistencia | Testeable, reutilizable |
| **Services** | Lógica | Independiente de framework |
| **Serializers** | Validación entrada | Reutilizable en múltiples APIs |
| **Views** | HTTP logic | Thin controllers |

#### **Escalabilidad Horizontal**
Esta estructura permite:
1. Migrar `services.py` a microservicios
2. Compartir `serializers.py` entre múltiples APIs
3. Testear lógica sin Django

## 2. Diagrama de secuencia de la funcionalidad m ́as compleja

<img width="1440" height="2000" alt="Goal Definition Task Flow-2026-03-11-003251" src="https://github.com/user-attachments/assets/6096f727-004e-49e4-9fe5-7037288916f2" />

## 3. Preparación para API Gateway

### 3.1 Arquitectura Actual vs. API Gateway

```
ACTUAL (Monolítico):
┌─────────────────┐
│    Cliente      │
└────────┬────────┘
         │
    ┌────▼─────────────────┐
    │   Django App         │
    │  ├── views.py        │
    │  ├── services.py     │
    │  ├── models.py       │
    │  └── serializers.py  │
    └────┬─────────────────┘
         │
    ┌────▼──────────┐
    │   Database    │
    └───────────────┘


CON API GATEWAY (Escalable):
┌─────────────────┐
│    Cliente      │
└────────┬────────┘
         │
    ┌────▼──────────────────────────┐
    │   API GATEWAY (Kong/AWS)       │
    │  ├── Rate limiting             │
    │  ├── Authentication            │
    │  ├── Request routing           │
    │  └── Load balancing            │
    └────┬──────────────────┬────────┘
         │                  │
    ┌────▼──────┐    ┌──────▼─────┐
    │ Svc Order │    │ Svc Payment │
    │ :8001     │    │ :8002       │
    └────┬──────┘    └──────┬─────┘
         │                  │
    ┌────▼──────┐    ┌──────▼─────┐
    │ DB Order  │    │ DB Payment  │
    └───────────┘    └─────────────┘
```

### 3.2 Cómo EcoFarm está Preparado

#### **A. Endpoints RESTful Independientes**

Código actual:
```python
class OrderPaymentAPIView(APIView):
    """API endpoint to create an order along with a payment."""
    def post(self, request):
        # Lógica independiente
```

**Ventaja para API Gateway**: Cada endpoint puede deployarse en contenedores separados

#### **B. Services Desacoplados**

```python
# services.py - Independiente de Django views
class OrderPaymentService:
    def create_order_and_payment(self, data):
        # Lógica pura, sin request/response
        #  Reutilizable en múltiples contextos
```

**Ventaja**: El gateway puede invocar servicios directamente sin HTTP

#### **C. Serializers Validadores**

```python
class OrderPaymentInputSerializer(Serializer):
    # Validación centralizada
    #  El gateway puede reutilizar esta lógica
```

**Ventaja**: DRY - No duplicar validación en gateway

### 3.3 Plan de Migración a Microservicios

#### **Fase 1: Estructura Actual (Hoy)**
```python
# Single Django app servendo múltiples dominios
django.runserver 0.0.0.0:8000
```

#### **Fase 2: Servicios Separados con API Gateway**

**1. Extraer OrderPaymentService a microservicio**
```bash
# Nueva estructura
EcoFarm-Order-Service/
├── core/
│   ├── services.py (MISMO código)
│   ├── models.py
│   └── views.py (solo OrderPaymentAPIView)

EcoFarm-Payment-Service/
├── core/
│   ├── services.py
│   ├── models.py
│   └── views.py (solo PaymentAPIView)
```

**2. Configurar API Gateway **
```yaml
# kong.yml
services:
  - name: order-service
    url: http://localhost:8001
    routes:
      - paths: ['/api/orders']
  
  - name: payment-service
    url: http://localhost:8002
    routes:
      - paths: ['/api/payments']
```

**3. Cliente consumiría a través del gateway**
```bash
# En lugar de:
POST http://localhost:8000/api/orders

# Ahora:
POST http://api-gateway:8000/api/orders
# El gateway redirige a Order-Service:8001
```

### 3.4 Mejoras de Escalabilidad Implementadas

#### **1. Serializers Agnósticos**
```python
#  No depende de Django QuerySet directamente
class OrderPaymentInputSerializer(Serializer):
    def create(self, validated_data):
        # Puede ser usado por: API REST, gRPC, GraphQL
```

#### **2. Services Testeable**
```python
#  Sin dependencias de request/response
class OrderPaymentService:
    def create_order_and_payment(self, data: dict):
        # Input: dict
        # Output: (Order, Payment)
        # Testeable sin HTTP
```

#### **3. Error Handling Estructurado**
```python
try:
    order, payment = service.create_order_and_payment(data)
except ValueError:  #  Específico para lógica de negocio
    return Response(..., status=409)
except ValidationError:  #  Específico para validación
    return Response(..., status=400)
```

### 3.5 Escalabilidad Futura

| Mejora | Implementación | Beneficio |
|--------|---------------|---------| 
| **Message Queue** | Celery + RabbitMQ | Procesamiento asíncrono |
| **Caching** | Redis | Reducir DB queries |
| **API Versioning** | `/api/v1/`, `/api/v2/` | APIs compatibles |
| **Circuit Breaker** | Implementar en servicios | Resiliencia |
| **Logging Centralizado** | ELK Stack | Debugging distribuido |
| **Database per Service** | Separate DBs | Independencia de servicios |

### 2.6 Diagrama de Escalabilidad Final

```
┌──────────────────────────────────────────────┐
│        API GATEWAY (Kong/AWS API Gateway)    │
│  ├── Rate Limiting                           │
│  ├── Authentication (JWT)                    │
│  ├── Request Logging                         │
│  └── Load Balancing                          │
└─┬──────────────────────────────────────────┬─┘
  │                                           │
  ▼                                           ▼
┌─────────────────────────┐  ┌──────────────────────────┐
│  Order Service          │  │  Payment Service         │
│  (Replicated x3)        │  │  (Replicated x2)         │
│  - Port 8001            │  │  - Port 8002             │
│  - Horizontal Scaling   │  │  - Independent DB        │
└────────┬────────────────┘  └──────────┬───────────────┘
         │                              │
         ▼                              ▼
    ┌────────────┐               ┌────────────┐
    │ PostgreSQL │               │ PostgreSQL │
    │ (Cluster)  │               │ (Cluster)  │
    └────────────┘               └────────────┘

┌──────────────────────────────────────────────┐
│        Message Queue (RabbitMQ/Redis)        │
│  - Event: OrderCreated                       │
│  - Event: PaymentProcessed                   │
└──────────────────────────────────────────────┘
```

---

**Conclusión**: EcoFarm está arquitecturalmente preparado para evolucionar desde monolítico a arquitectura de microservicios, gracias a la separación clara de responsabilidades y el uso patterns de Django REST Framework.