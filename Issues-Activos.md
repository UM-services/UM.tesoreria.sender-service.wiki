# Issues Activos - Servicio de Envío

## #52: Optimización de Recursos y Sistema de Deduplicación de Mensajes
**Creado:** 2025-04-12T18:10:13+00:00

**Labels:** enhancement

# Optimización de Recursos y Sistema de Deduplicación de Mensajes

## Descripción
Implementación de mejoras para optimizar el consumo de recursos (CPU/RAM) y sistema de deduplicación de mensajes en el servicio de envío de correos electrónicos.

## Cambios Realizados

### Optimizaciones de Recursos
- Configuración de prefetch count y concurrencia para RabbitMQ
- Optimización del consumo de memoria en el procesamiento de mensajes
- Mejoras en el manejo de transacciones para evitar pérdida de mensajes
- Corrección de problemas de alta utilización de CPU y RAM

### Sistema de Deduplicación
- Implementación de sistema de deduplicación de mensajes
- Nuevos clientes `ChequeraMessageCheckClient` y `ReciboMessageCheckClient` para tracking de mensajes
- Seguimiento de mensajes basado en UUID en los DTOs
- Modo de acknowledgment manual para consumidores RabbitMQ

### Mejoras de Seguridad
- Implementación de tracking de mensajes basado en UUID para mayor seguridad
- Mejoras en el manejo de errores para prevenir pérdida de mensajes

### Actualizaciones de Dependencias
- Spring Boot actualizado a versión 3.4.4
- Kotlin actualizado a versión 2.1.20
- Spring Cloud actualizado a versión 2024.0.1
- Guava actualizado a versión 33.4.7-jre
- Springdoc OpenAPI actualizado a versión 2.8.6

### Limpieza de Código
- Eliminación de archivos redundantes:
  - RabbitMQConfig.java
  - ChequeraConsumer.java
  - ReciboConsumer.java
- Eliminación de configuración redundante de RabbitMQ
- Eliminación de cola de pruebas y funcionalidad relacionada
- Eliminación de declaraciones de logging redundantes

## Impacto
- Mejor rendimiento del servicio con menor consumo de recursos
- Mayor fiabilidad en el procesamiento de mensajes
- Prevención de duplicación de mensajes
- Mejor manejo de errores y transacciones

## Pruebas Realizadas
- Pruebas de carga para verificar la optimización de recursos
- Pruebas de deduplicación de mensajes
- Pruebas de manejo de errores y transacciones

## Documentación
- Actualización del README.md con nuevas configuraciones
- Actualización del CHANGELOG.md con los cambios realizados

## Notas Adicionales
- Se mantiene la compatibilidad con versiones anteriores
- No se requieren cambios en la configuración existente
- Las mejoras son transparentes para los clientes del servicio

---

