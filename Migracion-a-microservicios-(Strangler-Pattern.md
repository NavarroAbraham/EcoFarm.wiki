# EcoFarm - Implementación del Patrón Strangler

Este proyecto demuestra el Patrón Strangler migrando la funcionalidad de creación de pedidos y procesamiento de pagos desde un monolito Django a un microservicio Flask.

## Arquitectura

### Antes (Monolito)
- Django maneja toda la funcionalidad, incluyendo la creación de pedidos y el procesamiento de pagos
- Endpoints de API: `/api/orders/`

### Después (Patrón Strangler)
- **Django**: Maneja la interfaz web y los endpoints de API legacy (`/api/v1/`)
- **Flask**: Maneja la funcionalidad migrada de creación de pedidos (`/api/v2/`)
- **Nginx**: Enruta el tráfico entre servicios

## Matriz de Decisión para el Patrón Strangler

### Módulo: Generación de Certificados

| Módulo | Carga CPU | Frecuencia Cambio | Dependencias | Complejidad Extracción | Beneficio Esperado | Decisión |
|--------|-----------|-------------------|--------------|----------------------|-------------------|----------|
| **Autenticación** | Baja | Baja | Alta (con usuarios) | Baja | Bajo | Mantener en Django |
| **Catálogo** | Media | Baja | Media | Media | Medio | Mantener en Django |
| **Certificados** | **Muy Alta** | **Media** | **Baja** | **Media** | **Alto** | **Estrangular (Flask)** |

### Justificación de la Decisión

#### **Certificados - Estrangular (Flask)**
- **Carga CPU Muy Alta**: Genera PDFs pesados que consumen recursos intensivos
- **Frecuencia Cambio Media**: Puede requerir actualizaciones periódicas en el diseño/formato
- **Dependencias Baja**: Solo requiere datos del usuario y curso, no interacciona con otros módulos críticos
- **Complejidad Extracción Media**: Requiere migrar lógica de PDF pero es autocontenida
- **Beneficio Esperado Alto**: Aísla el consumo de memoria del hilo principal de Django, previniendo timeouts para otros usuarios

#### **Por qué NO estrangular Autenticación y Catálogo:**
- **Autenticación**: Módulo crítico con dependencias altas, baja carga, mejor mantener estabilidad del monolito
- **Catálogo**: Carga media pero frecuencia baja, no justifica la complejidad de extracción

### Criterios de Decisión
1. **Carga CPU**: Módulos con alta carga que bloquean el hilo principal son candidatos ideales
2. **Frecuencia Cambio**: Módulos con cambios frecuentes se benefician de la agilidad de microservicios
3. **Dependencias**: Módulos con pocas dependencias son más fáciles de extraer
4. **Complejidad Extracción**: Evaluar el esfuerzo vs beneficio de la migración
5. **Beneficio Esperado**: Impacto en la estabilidad y rendimiento del sistema legacy

## Servicios

### Django (Puerto 8000)
- Interfaz web (inicio, tienda, carrito, checkout)
- API legacy: `/api/v1/orders/`

### Flask (Puerto 5000)
- Nueva API: `/api/v2/orders/`
- Maneja la creación de pedidos y el procesamiento de pagos
- Manejo adecuado de errores con respuestas estructuradas 400/500

### Nginx (Puerto 80)
- Enruta solicitudes `/api/v1/` a Django
- Enruta solicitudes `/api/v2/` a Flask
- Enruta todas las demás solicitudes a Django

## Pruebas

### Iniciar los servicios
```bash
docker-compose up --build
```

### Probar el servicio Flask directamente
```bash
cd flask_service
python test_service.py
```

### Probar vía Nginx (configuración de producción)
```bash
# Probar API legacy (Django)
curl -X POST http://localhost/api/v1/orders/ \
  -H "Content-Type: application/json" \
  -d '{"customer_name":"Test","customer_email":"test@example.com","total_amount":50.0,"provider":"dummy"}'

# Probar nueva API (Flask)
curl -X POST http://localhost/api/v2/orders/ \
  -H "Content-Type: application/json" \
  -d '{"customer_name":"Test","customer_email":"test@example.com","total_amount":50.0,"provider":"dummy"}'

# Probar generación de certificados (Flask)
curl -X POST http://localhost/api/v2/certificates/ \
  -H "Content-Type: application/json" \
  -d '{"customer_name":"John Doe","customer_email":"john@example.com","course_name":"Python Development"}'
```

### Probar Demo de Certificados
```bash
cd flask_service
python demo_certificates.py
```

### Puntos de acceso
- **Interfaz Web**: http://localhost
- **API Django (legacy)**: http://localhost/api/v1/orders/
- **API Flask (nueva)**: http://localhost/api/v2/orders/
- **Django directo**: http://localhost:8000
- **Flask directo**: http://localhost:5000

## Endpoints de API

### Servicio Flask (/api/v2/)

#### Crear Pedido y Pago
```http
POST /api/v2/orders/
Content-Type: application/json

{
  "customer_name": "John Doe",
  "customer_email": "john@example.com",
  "total_amount": 99.99,
  "provider": "dummy"
}
```

#### Obtener Detalles del Pedido
```http
GET /api/v2/orders/{order_id}/
```

#### Verificación de Salud
```http
GET /health/
```

#### Crear Certificado
```http
POST /api/v2/certificates/
Content-Type: application/json

{
  "customer_name": "John Doe",
  "customer_email": "john.doe@example.com",
  "course_name": "Python Web Development"
}
```

#### Obtener Detalles del Certificado
```http
GET /api/v2/certificates/{certificate_id}/
```

#### Descargar PDF del Certificado
```http
GET /api/v2/certificates/{certificate_id}/download/
```

## Manejo de Errores

El servicio Flask proporciona respuestas de error estructuradas:

```json
{
  "error": "Descripción del error",
  "code": "CÓDIGO_ERROR"
}
```

Códigos de error:
- `MISSING_FIELD`: Campo requerido faltante
- `INVALID_AMOUNT`: Monto total inválido
- `VALIDATION_ERROR`: Validación de lógica de negocio fallida
- `INTERNAL_ERROR`: Error interno del servidor inesperado
- `NOT_FOUND`: Recurso no encontrado

## Estrategia de Migración

1. **Fase 1**: Desplegar servicio Flask junto a Django (estado actual)
2. **Fase 2**: Actualizar clientes para usar endpoints `/api/v2/`
3. **Fase 3**: Deprecar y remover endpoints `/api/v1/` de Django
4. **Fase 4**: Remover lógica de pedidos/pagos de Django

## Desarrollo

### Ejecutar Servicios Individuales

Django:
```bash
cd EcoFarm
python manage.py runserver
```

Flask:
```bash
cd flask_service
python app.py
```

Nginx:
```bash
docker-compose up nginx
```