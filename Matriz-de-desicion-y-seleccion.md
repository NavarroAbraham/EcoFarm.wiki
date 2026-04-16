# Matriz de Decisión - Patrón Strangler
## Módulo: Generación de Certificados

## Resumen Ejecutivo

Se ha identificado el **módulo de generación de certificados** como candidato ideal para aplicar el patrón Strangler, migrándolo desde el monolito Django hacia un microservicio Flask independiente.

## Matriz de Decisión Comparativa

| Módulo | Carga CPU | Frecuencia Cambio | Dependencias | Complejidad Extracción | Beneficio Esperado | Decisión |
|--------|-----------|-------------------|--------------|----------------------|-------------------|----------|
| **Autenticación** | Baja | Baja | Alta | Baja | Bajo | Mantener en Django |
| **Catálogo** | Media | Baja | Media | Media | Medio | Mantener en Django |
| **Certificados** | **Muy Alta** | **Media** | **Baja** | **Media** | **Alto** | **Estrangular (Flask)** |

## Análisis Detallado del Módulo de Certificados

### Carga CPU: Muy Alta
- Genera PDFs pesados con imágenes y fuentes
- Procesamiento intensivo de datos binarios
- Operaciones de I/O bloqueantes
- **Impacto**: Bloquea el hilo principal de Django causando timeouts

### Frecuencia de Cambio: Media
- Actualizaciones periódicas en diseño de certificados
- Cambios en formatos requeridos por instituciones
- Nuevas funcionalidades (firmas digitales, códigos QR)
- **Beneficio**: La agilidad de Flask permite despliegues independientes

### Dependencias: Baja
- Solo requiere datos del usuario y curso completado
- No interacciona con módulos de pago o inventario
- Base de datos compartida pero consultas simples
- **Ventaja**: Fácil aislamiento sin afectar otros módulos

### Beneficio Esperado: Alto
- **Aislamiento de recursos**: CPU/memoria del módulo no afecta Django
- **Prevención de timeouts**: Otros usuarios no se ven afectados
- **Escalabilidad**: Se puede escalar el microservicio independientemente
- **Mantenibilidad**: Cambios en certificados no requieren desplegar todo el monolito