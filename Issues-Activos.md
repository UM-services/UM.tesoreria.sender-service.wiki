# Issues Activos - Servicio de Envío

## #64: Actualización de Formularios y Mejoras en Documentación
**Creado:** 2025-05-27T22:57:59+00:00

# Actualización de Formularios y Mejoras en Documentación

## Descripción
Se requiere actualizar los formularios de pago con un nuevo logo institucional y mejorar la documentación del proyecto. También se necesita agregar soporte para copias de email en las chequeras.

## Cambios Requeridos

### Actualización de Formularios
- [x] Agregar nuevo logo marca_um_65.png para formularios
- [x] Actualizar Dockerfile y Dockerfile.local para incluir el nuevo logo
- [x] Modificar FormulariosToPdfService para usar el nuevo logo
- [x] Implementar lógica condicional para tipo de impresión (RapiPago/MercadoPago)

### Mejoras en Chequeras
- [x] Agregar campo emailCopia en TipoChequeraDto para manejo de copias de email

### Limpieza de Código
- [x] Eliminar archivos no utilizados:
  - ReciboConsumer.java
  - RabbitMQConfig.java
  - TestController.java
  - DeadLetterQueueConsumer.java
  - ChequeraConsumer.java

### Documentación
- [x] Actualizar README.md con:
  - Nueva estructura de documentación
  - Información de configuración
  - Instrucciones de construcción y ejecución
  - Estructura del proyecto
  - Guía de contribución
- [x] Actualizar CHANGELOG.md con los cambios realizados

## Impacto
- Mejora en la presentación de formularios con nuevo logo institucional
- Soporte para copias de email en chequeras
- Documentación más clara y completa
- Código más limpio al eliminar archivos no utilizados

## Pruebas Necesarias
1. Verificar que los formularios se generan correctamente con el nuevo logo
2. Validar que la lógica de tipo de impresión funciona según el código de barras
3. Comprobar que el campo emailCopia funciona correctamente en las chequeras
4. Verificar que la documentación es clara y completa

## Dependencias
- Docker (para construcción de imágenes)
- Java 21
- Maven 3.9+

## Notas
- El nuevo logo marca_um_65.png debe ser incluido en los Dockerfiles
- La lógica de tipo de impresión ahora es condicional basada en codigoBarras
- Se ha mejorado significativamente la documentación del proyecto

---

