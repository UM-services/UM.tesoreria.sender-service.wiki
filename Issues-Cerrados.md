# Issues Cerrados - Servicio de Envío

## #69: feat: integrar validación de emails con ToolClient
**Creado:** 2025-05-30T19:49:41+00:00
**Cerrado:** 2025-05-30T19:50:13+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

- Agregar ToolClient para validación de emails
- Validar emails antes del envío en ChequeraService
- Mejorar manejo de emails institucionales y personales
- Closes #XXX

---

## #68: Integración de ToolClient para validación de emails
**Creado:** 2025-05-30T19:41:31+00:00
**Cerrado:** 2025-05-30T19:50:14+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

# Integración de ToolClient para validación de emails

## Descripción
Se ha implementado la integración con ToolClient para mejorar la validación de emails en el servicio de envío de chequeras. Esta mejora asegura que todos los tipos de correos (personal, institucional y copias) sean validados antes de su envío.

## Cambios realizados
- Integrado ToolClient como nuevo servicio para validación de emails
- Implementada validación de emails en tiempo real para:
  - Emails personales
  - Emails institucionales
  - Emails de copia (informes)
  - Emails de pago (tanto personales como institucionales)
- Actualizada la documentación en README.md y CHANGELOG.md
- Reorganizada la estructura de directorios para incluir nuevos clientes core y facade

## Impacto
- Mejora en la calidad de los emails enviados
- Reducción de errores por emails inválidos
- Mayor confiabilidad en el proceso de envío de chequeras

## Archivos modificados
- `CHANGELOG.md`
- `README.md`
- `src/main/java/um/tesoreria/sender/service/ChequeraService.java`

## Tipo de cambio
- [x] Nueva característica (non-breaking change)
- [ ] Corrección de bug (non-breaking change)
- [ ] Cambio que rompe compatibilidad (breaking change)

## Pruebas realizadas
- Validación de emails personales
- Validación de emails institucionales
- Validación de emails de copia
- Validación de emails de pago

## Notas adicionales
- La implementación mantiene la compatibilidad con el modo de testing
- Se ha mejorado el logging para facilitar el debugging
- La validación se realiza antes de agregar cada email a la lista de destinatarios

---

## #67: feat(inscripciones): implementa manejo completo de inscripciones y me…
**Creado:** 2025-05-29T16:11:19+00:00
**Cerrado:** 2025-05-29T16:12:10+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

…jora envío de emails

- Agrega endpoint en PersonaClient para obtener información completa de inscripción\n- Implementa nuevos DTOs para manejo de inscripciones (InscripcionFullDto, InscripcionDto, InscripcionPagoDto)\n- Mejora sistema de envío de emails con soporte para múltiples destinatarios\n- Actualiza manejo de logos institucionales\n- Actualiza documentación (README y CHANGELOG)

Closes #66

---

## #66: Mejora en el manejo de inscripciones y envío de emails
**Creado:** 2025-05-29T16:06:11+00:00
**Cerrado:** 2025-05-29T16:12:11+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

# Mejora en el manejo de inscripciones y envío de emails

## Descripción
Se han implementado mejoras significativas en el manejo de inscripciones y el sistema de envío de emails, incluyendo la integración con el servicio de personas y la optimización del envío de correos electrónicos.

## Cambios Implementados

### Nuevas Características
- Implementación de nuevo endpoint en `PersonaClient` para obtener información completa de inscripción
- Creación de nuevos DTOs para el manejo de inscripciones:
  - `InscripcionFullDto`: Contiene información completa de la inscripción
  - `InscripcionDto`: Maneja datos básicos de la inscripción
  - `InscripcionPagoDto`: Gestiona información de pago de la inscripción
- Mejora en el sistema de envío de emails con soporte para múltiples destinatarios
- Actualización del manejo de logos institucionales

### Mejoras en el Servicio
- Modificación de `ChequeraService` para incluir emails de pago
- Implementación de validación de emails personales e institucionales
- Actualización del sistema de copias de email usando `emailCopia` de `TipoChequeraDto`
- Reemplazo del logo institucional por `marca_um_65.png`

### Cambios en la Documentación
- Actualización del CHANGELOG con los nuevos cambios
- Mejora en la documentación del README incluyendo nuevas características
- Actualización de la estructura del proyecto en la documentación

## Impacto
- Mejora en la gestión de inscripciones y pagos
- Optimización del sistema de envío de emails
- Mayor flexibilidad en la configuración de destinatarios
- Mejor manejo de logos institucionales

## Pruebas Realizadas
- Validación de envío de emails a múltiples destinatarios
- Verificación de la obtención de información de inscripción
- Comprobación del manejo de logos institucionales
- Pruebas de integración con el servicio de personas

## Notas Adicionales
- Se requiere actualizar la documentación de la API
- Se recomienda revisar la configuración de emails en producción
- Verificar la disponibilidad de los nuevos logos en el sistema de archivos

## Relacionado con
- #64 Actualización de formularios y mejoras en documentación
- #62 Actualización de dependencias y optimización de envío de emails

---

## #65: feat(forms): update forms and improve documentation - Add new marca_u…
**Creado:** 2025-05-27T23:03:24+00:00
**Cerrado:** 2025-05-27T23:03:46+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

…m_65.png logo for forms - Update Dockerfiles to include new logo - Modify FormulariosToPdfService to use new logo - Add conditional logic for payment type (RapiPago/MercadoPago) - Add emailCopia field to TipoChequeraDto - Remove unused files - Update project documentation Closes #64

---

## #64: Actualización de Formularios y Mejoras en Documentación
**Creado:** 2025-05-27T22:57:59+00:00
**Cerrado:** 2025-05-27T23:03:48+00:00

**Milestone:** Chequeras

**Labels:** documentation, enhancement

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

## #63: chore(deps): update dependencies and optimize email sending - Update …
**Creado:** 2025-05-26T07:53:37+00:00
**Cerrado:** 2025-05-26T07:54:25+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug, documentation, enhancement

…Spring Boot to 3.4.5 - Update Springdoc OpenAPI to 2.8.8 - Update OpenPDF to 2.0.4 - Optimize email sending order in ReciboService - Update documentation and remove sensitive data Closes #62

---

## #62: Actualización de Dependencias y Optimización de Envío de Emails
**Creado:** 2025-05-26T07:47:45+00:00
**Cerrado:** 2025-05-26T07:54:27+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug, documentation

# Actualización de Dependencias y Optimización de Envío de Emails

## Descripción
Se requiere actualizar las dependencias del proyecto y optimizar el manejo de envío de emails para mejorar la robustez del sistema.

## Cambios Requeridos

### Actualizaciones de Dependencias
- [x] Actualizar Spring Boot de 3.4.4 a 3.4.5
- [x] Actualizar Springdoc OpenAPI de 2.8.6 a 2.8.8
- [x] Actualizar OpenPDF de 2.0.3 a 2.0.4

### Optimizaciones
- [x] Optimizar el orden de envío de emails en ReciboService
  - Mover el envío de email antes del bloque catch para mejor manejo de errores
  - Agregar manejo específico para SendFailedException

### Documentación
- [x] Actualizar badges en README.md con las nuevas versiones
- [x] Actualizar CHANGELOG.md con los cambios realizados
- [x] Remover configuración sensible del README.md

## Impacto
- Mejora en la estabilidad del sistema con las últimas versiones de las dependencias
- Mejor manejo de errores en el envío de emails
- Documentación más segura al remover información sensible

## Pruebas Necesarias
1. Verificar que el envío de emails funciona correctamente con el nuevo orden de operaciones
2. Confirmar que las nuevas versiones de las dependencias no introducen regresiones
3. Validar que la documentación actualizada es correcta y no contiene información sensible

## Dependencias
- Spring Boot 3.4.5
- Springdoc OpenAPI 2.8.8
- OpenPDF 2.0.4

## Notas
- Los cambios en el orden de envío de emails ayudarán a capturar mejor los errores de envío
- La remoción de configuración sensible del README mejora la seguridad del proyecto

---

## #61: feat(email): implement email validation before sending receipts - Add…
**Creado:** 2025-04-23T11:26:30+00:00
**Cerrado:** 2025-04-23T11:27:01+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

… ToolClient for email validation - Add Tool utility class for string to list conversion - Modify ReciboService to validate emails before sending - Add validation for personal, institutional and chequera emails - Add handling for cases with no valid emails Closes #60

---

## #60: Implementación de Validación de Emails en Servicio de Recibos
**Creado:** 2025-04-23T11:09:02+00:00
**Cerrado:** 2025-04-23T11:27:02+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Implementación de Validación de Emails en Servicio de Recibos

## Descripción
Se han realizado cambios en el servicio de recibos para implementar una validación de emails antes de enviar los comprobantes. Los cambios incluyen:

1. Creación de un nuevo cliente Feign (`ToolClient`) para validar emails
2. Modificación del `ReciboService` para validar emails antes de agregarlos a la lista de destinatarios
3. Adición de una nueva clase de utilidad `Tool` para manejar conversiones de strings a listas

## Cambios Principales

### Nuevos Archivos
- `ToolClient.java`: Cliente Feign para validar emails
- `Tool.java`: Clase de utilidad para conversiones

### Modificaciones
- `ReciboService.java`: 
  - Inyección del nuevo `ToolClient`
  - Validación de emails personales, institucionales y de chequera
  - Manejo de caso cuando no hay emails válidos para enviar

## Impacto
- Mejora en la calidad de los envíos de emails al validar las direcciones
- Prevención de envíos a direcciones de email inválidas
- Mejor manejo de errores cuando no hay emails válidos para enviar

## Pruebas Necesarias
1. Verificar que los emails válidos se envían correctamente
2. Confirmar que los emails inválidos son filtrados
3. Validar el comportamiento cuando no hay emails válidos para enviar

## Dependencias
- Servicio `tesoreria-core-service` para la validación de emails

## Notas
- Se mantiene la funcionalidad de testing con el email "daniel.quinterospinto@gmail.com"
- Se ha agregado logging para mejor trazabilidad del proceso de envío

---

## #59: feat(recibo): implement service improvements and resource optimization
**Creado:** 2025-04-21T18:25:18+00:00
**Cerrado:** 2025-04-21T18:25:47+00:00

**Milestone:** Chequeras

**Labels:** enhancement

- Add ChequeraPagoClient and ComprobanteClient for better data handling

- Improve ReciboService with additional validations and logging

- Update Guava to version 33.4.8-jre

- Add detailed logging methods for better traceability

- Fix reference loss in chequeraPago updates

This commit closes #58

---

## #58: Mejoras en el Servicio de Recibos y Optimización de Recursos
**Creado:** 2025-04-21T18:23:29+00:00
**Cerrado:** 2025-04-21T18:25:48+00:00

**Milestone:** Chequeras

**Labels:** enhancement

# Mejoras en el Servicio de Recibos y Optimización de Recursos

## Descripción
Implementación de mejoras en el servicio de recibos para optimizar el procesamiento de datos y mejorar el manejo de recursos.

## Cambios Realizados

### Nuevos Clientes Feign
- Implementación de `ChequeraPagoClient` para obtener datos de pagos de chequeras
- Implementación de `ComprobanteClient` para obtener datos de comprobantes

### Mejoras en ReciboService
- Optimización del procesamiento de datos con validaciones adicionales
- Mejora en el manejo de referencias a objetos
- Implementación de logging detallado para mejor trazabilidad
- Corrección de pérdida de referencia a chequeraPago en actualizaciones

### Actualizaciones de Dependencias
- Actualización de Guava a versión 33.4.8-jre

### Mejoras en Logging
- Implementación de métodos de logging específicos:
  - `logChequeraFacturacionElectronica`
  - `logChequeraPago`
  - `logChequeraSerie`
- Mejor manejo de errores en la serialización JSON

## Impacto
- Mayor fiabilidad en el procesamiento de datos
- Mejor trazabilidad de operaciones
- Optimización en el manejo de recursos
- Prevención de pérdida de datos en actualizaciones

## Pruebas Realizadas
- Pruebas de integración con nuevos clientes Feign
- Pruebas de logging y serialización
- Pruebas de actualización de datos

## Documentación
- Actualización del README.md con nuevas configuraciones
- Actualización del CHANGELOG.md con los cambios realizados

## Notas Adicionales
- Se mantiene la compatibilidad con versiones anteriores
- Las mejoras son transparentes para los clientes del servicio

## Checklist
- [x] Implementación de nuevos clientes Feign
- [x] Mejoras en el servicio de recibos
- [x] Implementación de logging detallado
- [x] Actualización de dependencias
- [x] Pruebas de integración
- [x] Actualización de documentación

## Labels
- enhancement
- optimization
- logging
- documentation

---

## #57: feat(optimization): implement resource optimization and message dedup…
**Creado:** 2025-04-13T16:23:20+00:00
**Cerrado:** 2025-04-13T16:25:35+00:00

**Labels:** enhancement

…lication system

- Add message deduplication system with UUID tracking

- Optimize CPU and RAM usage with RabbitMQ configuration

- Improve transaction handling and error management

- Update dependencies to latest stable versions

- Remove redundant configurations and files

- Add enhanced logging and monitoring

This commit closes #56

---

## #56: Optimización de Recursos y Sistema de Deduplicación de Mensajes
**Creado:** 2025-04-13T16:08:56+00:00
**Cerrado:** 2025-04-13T16:25:36+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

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
- Implementación de sistema de deduplicación de mensajes con UUID tracking
- Nuevos clientes `ChequeraMessageCheckClient` y `ReciboMessageCheckClient` para tracking de mensajes
- Modo de acknowledgment manual para consumidores RabbitMQ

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
  - ChequeraMessageDto.kt
  - ReciboMessageDto.kt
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

## Checklist
- [x] Implementación de sistema de deduplicación
- [x] Optimización de recursos
- [x] Actualización de dependencias
- [x] Limpieza de código
- [x] Pruebas de rendimiento
- [x] Actualización de documentación

## Labels
- enhancement
- optimization
- security
- documentation

---

## #55: feat(optimization): implement resource optimization and message dedup…
**Creado:** 2025-04-13T10:38:34+00:00
**Cerrado:** 2025-04-13T10:39:01+00:00

**Milestone:** Chequeras

**Labels:** enhancement

…lication system

- Add message deduplication system with UUID tracking

- Optimize CPU and RAM usage with RabbitMQ configuration

- Improve transaction handling and error management

- Update dependencies to latest stable versions

- Remove redundant configurations and files

- Add enhanced logging and monitoring

This commit closes #54

---

## #54: Optimización de Recursos y Sistema de Deduplicación de Mensajes
**Creado:** 2025-04-13T10:24:05+00:00
**Cerrado:** 2025-04-13T10:39:03+00:00

**Milestone:** Chequeras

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
- Implementación de sistema de deduplicación de mensajes con UUID tracking
- Nuevos clientes `ChequeraMessageCheckClient` y `ReciboMessageCheckClient` para tracking de mensajes
- Modo de acknowledgment manual para consumidores RabbitMQ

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
  - ChequeraMessageDto.kt
  - ReciboMessageDto.kt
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

## #53: feat(optimization): implement resource optimization and message dedup…
**Creado:** 2025-04-12T18:15:15+00:00
**Cerrado:** 2025-04-12T18:17:04+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

…lication system

- Add message deduplication system with UUID tracking

- Optimize CPU and RAM usage with RabbitMQ configuration

- Improve transaction handling and error management

- Update dependencies to latest stable versions

- Remove redundant configurations and files

- Add enhanced logging and monitoring

This commit closes #52

---

## #52: Optimización de Recursos y Sistema de Deduplicación de Mensajes
**Creado:** 2025-04-12T18:10:13+00:00
**Cerrado:** 2025-04-12T18:17:06+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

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

## #51: feat(messaging): implement recibo message deduplication and testing m…
**Creado:** 2025-03-29T16:15:26+00:00
**Cerrado:** 2025-03-29T16:16:14+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** documentation, enhancement

…ode #48

- Add ReciboMessageCheckClient for message tracking

- Create ReciboMessageCheckDto with Builder pattern

- Add ReciboMessageDto with UUID tracking

- Implement manual acknowledgment in RabbitMQ consumer

- Add testing mode configuration for email routing

- Remove tester queue functionality

- Update dependencies to latest versions

- Add CHANGELOG.md for version tracking

BREAKING CHANGE: Removed tester queue and modified email routing behavior

Co-authored-by: [Your Name] <your.email@um.edu.uy>

Closes #48

---

## #50: [FEATURE] Implement Message Deduplication and Testing Mode for Recibo Processing
**Creado:** 2025-03-29T16:12:20+00:00
**Cerrado:** 2025-03-29T16:16:15+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** documentation, enhancement

## Overview
Implement message deduplication system for recibo processing and add testing mode configuration to improve development and testing capabilities.

## Changes Required
### New Components
- Add `ReciboMessageCheckClient` for message tracking
- Create `ReciboMessageCheckDto` with Builder pattern
- Add `ReciboMessageDto` with UUID tracking
- Implement CHANGELOG.md for version tracking

### Consumer Enhancement
- Implement manual acknowledgment in RabbitMQ consumer
- Add message deduplication check before processing
- Store processed message details for tracking
- Improve error handling and logging
- Remove tester queue functionality

### Testing Mode
- Add testing mode configuration
- Implement conditional email routing based on testing mode
- Add debug logging for email address handling

### Dependencies
- Update Spring Boot to version 3.4.4
- Update Kotlin to version 2.1.20
- Update Spring Cloud to version 2024.0.1
- Update Guava to version 33.4.6-jre
- Update Springdoc OpenAPI to version 2.8.6

## Technical Details
### Message Check Implementation
```java
@FeignClient(name = "tesoreria-core-service/api/tesoreria/core/reciboMessageCheck")
public interface ReciboMessageCheckClient {
    @GetMapping("/{reciboMessageCheckId}")
    ReciboMessageCheckDto findByReciboMessageCheckId(@PathVariable UUID reciboMessageCheckId);

    @PostMapping("/")
    ReciboMessageCheckDto add(@RequestBody ReciboMessageCheckDto reciboMessageCheck);
}
```

### Testing Mode Configuration
```yaml
app:
  testing: false  # Set to true for testing mode
```

### Message Processing Flow
1. Receive message with UUID
2. Check if message was previously processed
3. Process message if new
4. Store message details after successful processing
5. Acknowledge or reject message based on processing result

## Testing Checklist
- [ ] Verify duplicate messages are correctly identified and skipped
- [ ] Confirm successful messages are properly tracked
- [ ] Test error handling and message requeuing
- [ ] Validate manual acknowledgment works as expected
- [ ] Test email routing in both testing and production modes
- [ ] Verify logging provides adequate traceability
- [ ] Check all dependency updates work correctly

## Impact
- Prevents duplicate processing of messages
- Improves system reliability
- Better tracking of processed messages
- Enhanced error handling and logging
- Improved development and testing capabilities
- Better dependency management

## Related
- Dependency on tesoreria-core-service for message tracking
- RabbitMQ configuration updates
- Email routing system modifications

## Breaking Changes
- Removed tester queue functionality
- Updated dependency versions
- Modified email routing behavior with testing mode

---

## #49: feat(messaging): implement chequera message deduplication system #48
**Creado:** 2025-03-22T12:07:57+00:00
**Cerrado:** 2025-03-22T12:09:59+00:00

**Milestone:** Chequeras

**Labels:** bug, enhancement

- Add ChequeraMessageCheckClient for message tracking and verification
- Create ChequeraMessageCheckDto with Builder pattern for message storage
- Add UUID field to ChequeraMessageDto for unique message identification
- Enhance ChequeraConsumer with manual acknowledgment and deduplication logic
- Update Guava dependency to version 33.4.5-jre

BREAKING CHANGE: ChequeraMessageDto now requires UUID field for message tracking

Co-authored-by: [Your Name] <your.email@um.edu.uy>
Closes #48

---

## #48: [FEATURE] Implement Message Deduplication for Chequera Processing
**Creado:** 2025-03-22T11:59:16+00:00
**Cerrado:** 2025-03-22T12:10:00+00:00

**Milestone:** Chequeras

**Labels:** enhancement

## Overview
Implement message deduplication system for chequera processing to prevent duplicate sends and ensure reliable message handling.

## Changes Required
### New Components
- Add `ChequeraMessageCheckClient` for message tracking
- Create `ChequeraMessageCheckDto` with Builder pattern
- Add UUID tracking to `ChequeraMessageDto`

### Consumer Enhancement
- Implement manual acknowledgment in RabbitMQ consumer
- Add message deduplication check before processing
- Store processed message details for tracking
- Improve error handling and logging

### Dependencies
- Update Guava library from 33.4.0-jre to 33.4.5-jre

## Technical Details
### Message Check Implementation
```java
@FeignClient(name = "tesoreria-core-service/api/tesoreria/core/chequeraMessageCheck")
public interface ChequeraMessageCheckClient {
    @GetMapping("/{chequeraMessageCheckId}")
    ChequeraMessageCheckDto findByChequeraMessageCheckId(@PathVariable UUID chequeraMessageCheckId);

    @PostMapping("/")
    ChequeraMessageCheckDto add(@RequestBody ChequeraMessageCheckDto chequeraMessageCheck);
}
```

### Message Processing Flow
1. Receive message with UUID
2. Check if message was previously processed
3. Process message if new
4. Store message details after successful processing
5. Acknowledge or reject message based on processing result

## Testing Checklist
- [ ] Verify duplicate messages are correctly identified and skipped
- [ ] Confirm successful messages are properly tracked
- [ ] Test error handling and message requeuing
- [ ] Validate manual acknowledgment works as expected
- [ ] Check logging provides adequate traceability

## Impact
- Prevents duplicate processing of messages
- Improves system reliability
- Better tracking of processed messages
- Enhanced error handling and logging

## Related
- Dependency on tesoreria-core-service for message tracking
- RabbitMQ configuration updates

---

## #47: feat(chequera): add sent status tracking and enhance logging #46
**Creado:** 2025-03-09T18:57:02+00:00
**Cerrado:** 2025-03-09T18:57:26+00:00

**Milestone:** Chequeras

**Labels:** enhancement

- Add markSent endpoint to track chequera sent status
- Add ultimoEnvio timestamp field to ChequeraSerieDto
- Improve logging throughout sending process
- Format ChequeraSerieClient parameters for better readability

Closes #46

---

## #46: [ENHANCEMENT] Improve Chequera Sending Process with Status Tracking and Enhanced Logging
**Creado:** 2025-03-09T18:54:10+00:00
**Cerrado:** 2025-03-09T18:57:27+00:00

**Milestone:** Chequeras

**Labels:** enhancement

## Overview
Enhance the checkbook sending process by adding sent status tracking and improving logging visibility throughout the sending flow.

## Changes
- Add new endpoint `/mark/sent/{facultadId}/{tipoChequeraId}/{chequeraSerieId}` to track sent status
- Add `ultimoEnvio` field to `ChequeraSerieDto` to store last sending timestamp
- Improve logging throughout sending process for better traceability
- Format code for better readability in `ChequeraSerieClient`

## Technical Details
### New API Endpoint
Added endpoint to mark chequera as sent:
```java
@PostMapping("/mark/sent/{facultadId}/{tipoChequeraId}/{chequeraSerieId}")
ChequeraSerieDto markSent(
    @PathVariable Integer facultadId,
    @PathVariable Integer tipoChequeraId,
    @PathVariable Long chequeraSerieId
);
```

### DTO Enhancement
Added field to track last sending time:
```kotlin
@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ssZ", timezone = "UTC")
var ultimoEnvio: OffsetDateTime? = null
```

### Service Improvements
- Added detailed logging at key points in sending process
- Integrated sent status tracking after successful email delivery
- Improved code formatting for better maintainability

## Testing
- [ ] Verify new endpoint correctly marks chequera as sent
- [ ] Confirm `ultimoEnvio` is properly updated
- [ ] Test logging output provides adequate traceability
- [ ] Validate email sending still works as expected

## Related
- Previous issue: #[reference previous issue if exists]

---

## #45: feat(chequera): implementar modo testing y mejorar logging
**Creado:** 2025-02-27T22:37:10+00:00
**Cerrado:** 2025-02-27T22:38:01+00:00

**Milestone:** Chequeras

**Labels:** bug, enhancement

* feat(config): agregar variable app.testing en bootstrap.yml
* feat(service): implementar redirección de emails en modo testing
* refactor(logging): extraer métodos de logging en ChequeraService
* refactor(logging): mejorar formato y claridad de logs JSON
* refactor(logging): estandarizar mensajes de error
* feat(validation): agregar verificación de cuotas para imprimir
* style(logging): mejorar formato de JsonMapper
* docs(logging): actualizar mensajes de debug

Los cambios mejoran el sistema de chequeras:
- Nuevo modo testing para desarrollo seguro
- Logging detallado de operaciones críticas
- Mejor manejo de errores en JSON
- Validaciones adicionales de cuotas
- Formato consistente en logs
- Redirección segura de emails en testing

La implementación facilita el desarrollo y debugging del servicio de chequeras, permitiendo pruebas
seguras sin envío de emails a producción.

Closes #44

---

## #44: Mejoras en logging y modo testing para chequeras
**Creado:** 2025-02-27T22:33:09+00:00
**Cerrado:** 2025-02-27T22:38:03+00:00

**Milestone:** Chequeras

**Labels:** bug, enhancement

# Mejoras en logging y modo testing para chequeras

## Descripción
Se requiere mejorar el sistema de logging para el servicio de chequeras y agregar un modo de testing para facilitar el desarrollo y pruebas.

## Cambios necesarios

### Logging
1. Mejoras en ChequeraService
   - Logging detallado de parámetros
   - Métodos específicos para logging de objetos
   - Mensajes de error más descriptivos

2. Mejoras en FormulariosToPdfService
   - Formato consistente en logs
   - Mejor manejo de errores en JSON
   - Logging de estados de procesamiento

### Modo Testing
1. Nueva configuración
   - Variable `app.testing` en bootstrap.yml
   - Manejo de emails de prueba
   - Redirección de correos en modo testing

### Validaciones
1. Verificaciones adicionales
   - Validación de cuotas para imprimir
   - Mensajes de error específicos
   - Control de estados

## Beneficios esperados
- Mejor debugging
- Facilidad para testing
- Logs más claros
- Manejo seguro de emails

## Tipo de cambio
- [x] Mejora de logging
- [x] Nueva funcionalidad (testing)
- [x] Optimización
- [ ] Breaking change

## Checklist
- [ ] Pruebas en modo testing
- [ ] Verificación de logs
- [ ] Documentación actualizada
- [ ] Review de seguridad

## Métricas a monitorear
- Cantidad de logs generados
- Errores en procesamiento
- Emails enviados en testing
- Tiempo de procesamiento

---

## #43: docs(readme): actualizar documentación y versiones del proyecto
**Creado:** 2025-02-21T22:55:43+00:00
**Cerrado:** 2025-02-21T22:55:56+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement

* docs(readme): agregar información de autor y créditos
* docs(readme): documentar nuevas colas RabbitMQ
* docs(readme): actualizar lista de características
* docs(readme): agregar enlaces a OpenAPI UI
* chore(deps): actualizar Spring Boot a 3.4.3
* chore(deps): actualizar springdoc-openapi a 2.8.5
* docs(config): documentar configuración extendida de RabbitMQ
* docs(config): agregar detalles de timeouts en Mail

Los cambios mejoran la documentación del proyecto:
- Información completa sobre colas y configuraciones
- Créditos y autoría del proyecto
- Versiones actualizadas de dependencias
- Mejor acceso a documentación API
- Configuraciones detalladas de servicios
- Enlaces a recursos externos actualizados

La actualización facilita el entendimiento y mantenimiento del servicio de envío de correos y notificaciones.

Closes #42

---

## #42: Actualización de documentación y dependencias del proyecto
**Creado:** 2025-02-21T22:52:48+00:00
**Cerrado:** 2025-02-21T22:55:57+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement

# Actualización de documentación y dependencias del proyecto

## Descripción
Se requiere actualizar la documentación del proyecto y las versiones de las dependencias para reflejar las últimas características y mejoras implementadas.

## Cambios necesarios

### Documentación
1. README.md
   - Agregar información de autor
   - Actualizar lista de características
   - Documentar colas RabbitMQ
   - Agregar enlaces a OpenAPI UI
   - Mejorar sección de tecnologías

### Actualizaciones de versiones
1. Spring Boot
   - Actualizar de 3.4.2 a 3.4.3
   - Actualizar dependencias relacionadas

2. OpenAPI
   - Actualizar springdoc-openapi de 2.8.4 a 2.8.5

### Configuración
1. RabbitMQ
   - Documentar configuración de cache
   - Agregar parámetros de manejo de errores

2. Mail
   - Documentar timeouts
   - Agregar configuración de autenticación

## Beneficios esperados
- Documentación más completa y actualizada
- Mejor mantenibilidad
- Acceso más fácil a la documentación API
- Claridad en configuraciones

## Tipo de cambio
- [x] Documentación
- [x] Actualización de versiones
- [ ] Nueva funcionalidad
- [ ] Breaking change

## Checklist
- [ ] Verificar compatibilidad de versiones
- [ ] Probar OpenAPI UI
- [ ] Actualizar wiki
- [ ] Verificar enlaces

## Impacto
- Sin cambios funcionales
- Mejora en documentación
- Actualizaciones de seguridad

---

## #41: feat(chequera): implementar consumer de chequeras y mejorar logging
**Creado:** 2025-02-15T13:25:41+00:00
**Cerrado:** 2025-02-15T13:26:29+00:00

**Milestone:** Documentación

**Labels:** documentation, enhancement

* feat(consumer): agregar ChequeraConsumer con manejo transaccional
* feat(queue): implementar nueva cola chequera_queue
* feat(dto): crear ChequeraMessageDto para mensajes
* refactor(logging): centralizar logs con logFacturacionElectronica
* refactor(logging): mejorar mensajes y uso de placeholders
* style(controller): mejorar formato de parámetros en endpoints
* docs(consumer): agregar documentación de inicialización

Los cambios implementan el procesamiento de chequeras:
- Nuevo consumer dedicado para chequeras
- Cola persistente para mensajes de chequeras
- Mejor trazabilidad con logging centralizado
- Manejo transaccional de mensajes
- Formato consistente en logs
- Documentación mejorada

BREAKING CHANGE: La nueva cola chequera_queue requiere configuración en RabbitMQ y actualización en servicios que envíen mensajes de chequeras.

Closes #40

---

## #40: Implementación de Consumer para Chequeras y mejoras en logging
**Creado:** 2025-02-15T13:22:23+00:00
**Cerrado:** 2025-02-15T13:26:31+00:00

**Milestone:** Documentación

**Labels:** documentation, enhancement

# Implementación de Consumer para Chequeras y mejoras en logging

## Descripción
Se requiere implementar un nuevo consumer para el procesamiento de chequeras y mejorar el sistema de logging en todo el servicio de envío.

## Cambios propuestos

### Nuevo Consumer de Chequeras
1. Implementación de `ChequeraConsumer`
   - Nueva cola `chequera_queue`
   - Manejo transaccional de mensajes
   - Logging detallado de operaciones

2. Mejoras en RabbitMQ
   - Nueva constante `QUEUE_CHEQUERA`
   - Configuración de cola persistente
   - Integración con sistema existente

### Mejoras en Logging
1. Centralización de logs
   - Nuevo método `logFacturacionElectronica`
   - Formato consistente de mensajes
   - Mejor manejo de errores

2. Optimizaciones
   - Uso de placeholders en logs
   - Mejor identificación de consumers
   - Logging transaccional

### DTO y Controladores
1. Nuevo DTO para mensajes
   - `ChequeraMessageDto` en Kotlin
   - Campos necesarios para procesamiento
   - Integración con sistema existente

## Beneficios esperados
- Mejor manejo de chequeras
- Logging más consistente
- Mayor trazabilidad
- Mejor mantenibilidad

## Tipo de cambio
- [x] Nueva funcionalidad
- [x] Mejora de logging
- [x] Optimización
- [ ] Breaking change

## Checklist
- [ ] Pruebas unitarias
- [ ] Pruebas de integración
- [ ] Documentación actualizada
- [ ] Monitoreo configurado

## Métricas a monitorear
- Procesamiento de chequeras
- Errores en envíos
- Tiempo de procesamiento
- Uso de colas

---

## #39: refactor(logging): mejorar sistema de logs y configuración de timeouts
**Creado:** 2025-02-13T16:08:17+00:00
**Cerrado:** 2025-02-13T16:08:35+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

* refactor(service): extraer método logFacturacionElectronica
* feat(logging): agregar logs de debug en puntos críticos
* feat(consumer): agregar @Transactional en handleTesterMessage
* style(yml): estandarizar formato de timeouts
* refactor(service): optimizar manejo de strings en mensajes
* refactor(config): eliminar import no utilizado de @EnableAsync
* docs(logging): mejorar mensajes de debug

Los cambios mejoran la observabilidad y mantenimiento:
- Centralización de lógica de logging
- Mejor trazabilidad en operaciones críticas
- Manejo consistente de timeouts
- Transaccionalidad en consumidor de mensajes
- Limpieza de código y mejora de legibilidad

La refactorización facilita el debugging y monitoreo del sistema, mejorando la capacidad de diagnóstico y resolución de problemas.

Closes #38

---

## #38: Mejoras en logging y configuración de timeouts
**Creado:** 2025-02-13T16:06:29+00:00
**Cerrado:** 2025-02-13T16:08:37+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

# Mejoras en logging y configuración de timeouts

## Descripción
Se requiere mejorar el sistema de logging y la configuración de timeouts para facilitar el debugging y mejorar la estabilidad del sistema.

## Cambios propuestos

### Mejoras en Logging
1. Nuevo método `logFacturacionElectronica`
   - Centraliza la lógica de logging
   - Mejor manejo de excepciones
   - Formato consistente

2. Logs adicionales
   - Inicio de procesamiento de métodos
   - Estados de envío de correos
   - Errores y excepciones

### Optimizaciones de Configuración
1. Timeouts en bootstrap.yml
   - Formato consistente para timeouts
   - Mejor legibilidad
   - Valores estandarizados

### Transaccionalidad
1. Agregar `@Transactional` en consumer
   - Manejo seguro de mensajes
   - Consistencia en operaciones

## Ejemplo de cambios
```yaml
spring:
cloud:
config:
connection timeout: 15000
write timeout: 15000
```
```java
private void logFacturacionElectronica(FacturacionElectronicaDto facturacionElectronica) {
try {
log.debug("FacturacionElectronica: {}", JsonMapper
.builder()
.findAndAddModules()
.build()
.writerWithDefaultPrettyPrinter()
.writeValueAsString(facturacionElectronica));
} catch (JsonProcessingException e) {
log.debug("FacturacionElectronica jsonify error: {}", e.getMessage());
}
}
```

## Beneficios esperados
- Mejor trazabilidad
- Debugging más eficiente
- Configuración más clara
- Mayor consistencia en logs

## Tipo de cambio
- [x] Mejora de logging
- [x] Configuración
- [x] Transaccionalidad
- [ ] Breaking change

## Checklist
- [ ] Pruebas de logging
- [ ] Verificación de timeouts
- [ ] Documentación actualizada
- [ ] Review de logs en producción

## Métricas a monitorear
- Cantidad de logs generados
- Tiempo de respuesta
- Errores de timeout
- Transacciones fallidas

---

## #37: perf(email): optimizar generación de contenido HTML con StringBuilder
**Creado:** 2025-02-12T00:42:09+00:00
**Cerrado:** 2025-02-12T00:42:28+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

* perf(service): reemplazar concatenación de strings con StringBuilder
* perf(service): optimizar construcción de tablas HTML
* perf(service): mejorar eficiencia en bucles de generación
* refactor(service): eliminar imports no utilizados
* refactor(service): limpiar código redundante
* style(service): mejorar formato y legibilidad del código

Los cambios mejoran el rendimiento y mantenibilidad:
- Uso más eficiente de memoria con StringBuilder
- Optimización de concatenaciones en bucles
- Mejor legibilidad del código HTML generado
- Eliminación de código no utilizado
- Mejor manejo de recursos en generación de correos

La optimización reduce el uso de memoria y mejora el rendimiento en la generación de correos electrónicos, especialmente con grandes volúmenes de envíos.

Closes #36

---

## #36: Optimización del servicio de generación de correos electrónicos
**Creado:** 2025-02-12T00:39:53+00:00
**Cerrado:** 2025-02-12T00:42:30+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Optimización del servicio de generación de correos electrónicos

## Descripción
Se requiere optimizar el servicio de generación de correos electrónicos para mejorar el rendimiento y la eficiencia en el uso de memoria, especialmente en la construcción de contenido HTML.

## Problemas actuales
1. Uso ineficiente de concatenación de strings
2. Código poco mantenible por concatenaciones largas
3. Potencial impacto en el rendimiento con grandes volúmenes de correos
4. Imports no utilizados

## Cambios propuestos

### Optimizaciones
1. Reemplazar concatenación de strings con StringBuilder
   - Mejor rendimiento en concatenaciones múltiples
   - Menor uso de memoria
   - Más eficiente en bucles

2. Limpieza de código
   - Eliminar imports no utilizados
   - Optimizar imports
   - Mejorar legibilidad

### Ejemplo de optimización
```java
// Antes
String data = "<html>" +
"<head>" +
// ... más concatenaciones
// Después
StringBuilder data = new StringBuilder("<html>")
.append("<head>")
// ... más appends
```

## Beneficios esperados
- Mejor rendimiento en la generación de correos
- Menor uso de memoria heap
- Código más mantenible
- Mejor legibilidad

## Impacto técnico
- Sin cambios en la funcionalidad
- Mejora en el rendimiento
- Optimización de recursos

## Tipo de cambio
- [x] Optimización de rendimiento
- [x] Mejora de código
- [ ] Nueva funcionalidad
- [ ] Breaking change

## Checklist
- [ ] Pruebas unitarias actualizadas
- [ ] Pruebas de rendimiento
- [ ] Verificación de formato de correos
- [ ] Documentación actualizada

## Métricas a monitorear
- Tiempo de generación de correos
- Uso de memoria heap
- GC overhead

---

## #35: perf(rabbitmq): optimizar configuración para mejor rendimiento y esta…
**Creado:** 2025-02-10T13:12:19+00:00
**Cerrado:** 2025-02-10T13:12:37+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

…bilidad

* perf(config): ajustar prefetch count y batch size a 5
* perf(config): configurar concurrent consumers (1-2)
* perf(config): optimizar cache de channels y conexiones
* perf(config): implementar SimpleRabbitListenerContainerFactory
* perf(config): habilitar publisher connection separada
* config(yml): agregar configuración detallada en bootstrap.yml
* refactor(config): limpiar comentarios innecesarios

Los cambios optimizan el rendimiento y estabilidad:
- Mejor manejo de recursos con prefetch y batch size controlados
- Configuración optimizada de concurrent consumers
- Cache de channels y conexiones más eficiente
- Separación de conexiones publisher/consumer
- Mejor manejo de errores y reconexiones

BREAKING CHANGE: La nueva configuración de RabbitMQ puede requerir ajustes en la infraestructura existente para manejar los nuevos límites de conexiones y channels.

Closes #34

---

## #34: Optimización de configuración RabbitMQ para mejor rendimiento y estabilidad
**Creado:** 2025-02-10T13:10:27+00:00
**Cerrado:** 2025-02-10T13:12:38+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

# Optimización de configuración RabbitMQ para mejor rendimiento y estabilidad

## Descripción
Se requiere optimizar la configuración de RabbitMQ para mejorar el rendimiento, la estabilidad y el uso de recursos del sistema. Los cambios incluyen ajustes en el manejo de conexiones, prefetch counts y configuración de listeners.

## Cambios propuestos

### Configuración de RabbitMQ
1. Ajustes de Listener Container Factory
   - Prefetch count: 5
   - Batch size: 5
   - Concurrent consumers: 1
   - Max concurrent consumers: 2

2. Optimización de Cache
   - Channel cache size: 10
   - Connection mode: channel

3. Configuración de Publisher
   - Publisher connection separada
   - Transacciones habilitadas

### Configuración en bootstrap.yml
```yaml
spring:
rabbitmq:
listener:
simple:
prefetch: 5
concurrency: 1
max-concurrency: 2
batch-size: 5
missing-queues-fatal: false
default-requeue-rejected: false
cache:
channel:
size: 10
connection:
mode: channel
```

## Beneficios esperados
- Mejor manejo de recursos
- Mayor estabilidad en las conexiones
- Procesamiento más eficiente de mensajes
- Reducción de sobrecarga en el sistema
- Mejor control de transacciones

## Tipo de cambio
- [x] Optimización de rendimiento
- [x] Configuración de sistema
- [ ] Nueva funcionalidad
- [ ] Breaking change

## Checklist
- [ ] Pruebas de carga
- [ ] Monitoreo de rendimiento
- [ ] Documentación actualizada
- [ ] Verificación de logs
- [ ] Pruebas en ambiente de desarrollo

## Métricas a monitorear
- Uso de memoria
- Tiempo de procesamiento de mensajes
- Tasa de errores
- Uso de conexiones
- Latencia de procesamiento

---

## #33: refactor(pdf): mejorar servicio de generación de PDFs y optimizar dep…
**Creado:** 2025-02-09T16:47:55+00:00
**Cerrado:** 2025-02-09T16:48:13+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

…endencias

* refactor(service): extraer métodos de logging en FormulariosToPdfService
* refactor(service): implementar Objects.requireNonNull para validaciones
* refactor(service): optimizar bloques try-catch
* chore(deps): eliminar hibernate-validator explícito
* chore(deps): agregar spring-boot-starter-validation
* chore(deps): agregar spring-boot-starter-cache
* chore(deps): agregar spring-tx
* chore(deps): actualizar caffeine a versión gestionada por Spring Boot
* style(banner): actualizar banner.txt con nuevo diseño

Los cambios mejoran la mantenibilidad y robustez del código:
- Extracción de lógica de logging a métodos dedicados
- Mejor manejo de nulos y validaciones
- Optimización de manejo de errores
- Gestión más limpia de dependencias
- Logging más estructurado y útil

Closes #32

---

## #32: Refactorización y mejoras en el servicio de generación de PDFs
**Creado:** 2025-02-09T16:45:40+00:00
**Cerrado:** 2025-02-09T16:48:15+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug, enhancement

# Refactorización y mejoras en el servicio de generación de PDFs

## Descripción
Se requiere una refactorización significativa del servicio de generación de PDFs para mejorar la mantenibilidad, legibilidad y robustez del código. Además, se necesita actualizar las dependencias del proyecto y optimizar el manejo de transacciones.

## Cambios propuestos

### Dependencias
- Eliminación de hibernate-validator explícito (ya incluido en spring-boot-starter-validation)
- Adición de spring-boot-starter-validation
- Adición de spring-boot-starter-cache
- Adición de spring-tx para manejo de transacciones
- Actualización de la versión de caffeine a la gestionada por Spring Boot

### Mejoras en el código
1. Refactorización de FormulariosToPdfService
   - Extracción de métodos de logging a funciones separadas
   - Mejora en el manejo de nulos con Objects.requireNonNull
   - Optimización de bloques try-catch
   - Mejora en la legibilidad del código

2. Mejoras en el logging
   - Implementación de métodos específicos para cada tipo de log
   - Mejor estructura en los mensajes de debug
   - Manejo consistente de excepciones

3. Optimizaciones generales
   - Eliminación de código duplicado
   - Mejora en el manejo de recursos
   - Optimización de imports

## Impacto técnico
- Mejor mantenibilidad del código
- Reducción de código duplicado
- Mejor manejo de errores y excepciones
- Logging más estructurado y útil
- Gestión de dependencias más limpia

## Tipo de cambio
- [x] Refactorización
- [x] Mejora de código
- [x] Actualización de dependencias
- [ ] Nueva funcionalidad

## Checklist
- [ ] Pruebas unitarias actualizadas
- [ ] Pruebas de integración
- [ ] Documentación actualizada
- [ ] Revisión de código
- [ ] Verificación de logging

## Notas adicionales
La refactorización mejora significativamente la calidad del código sin cambiar la funcionalidad existente.

---

## #31: chore(deps): actualizar dependencias y mejorar manejo de nulos
**Creado:** 2025-02-02T10:52:07+00:00
**Cerrado:** 2025-02-02T10:52:45+00:00

**Milestone:** Cambio de texto de correo

**Labels:** enhancement

* chore(deps): actualizar spring-boot-starter-parent a 3.4.2
* chore(deps): actualizar kotlin a 2.1.10
* chore(deps): actualizar springdoc-openapi a 2.8.4
* refactor(service): implementar Objects.requireNonNull en ChequeraService
* refactor(service): eliminar mensaje temporal de año nuevo
* refactor(service): optimizar validaciones de nulos en domicilio

Los cambios mejoran la estabilidad del sistema:
- Actualizando dependencias a últimas versiones estables
- Implementando verificaciones de nulos más robustas
- Optimizando el manejo de objetos críticos del dominio
- Mejorando el manejo de errores potenciales

BREAKING CHANGE: Se requiere Java 21 para las nuevas versiones de las dependencias.

Closes #30

---

## #30: Actualización de dependencias y mejoras en el manejo de nulos
**Creado:** 2025-02-02T10:49:07+00:00
**Cerrado:** 2025-02-02T10:49:15+00:00

**Milestone:** Cambio de texto de correo

**Labels:** enhancement

## Descripción
Se requiere actualizar las dependencias del proyecto a sus últimas versiones estables y mejorar el manejo de valores nulos en el código para prevenir NullPointerExceptions.

## Cambios propuestos

### Actualizaciones de dependencias
- Spring Boot: 3.4.1 → 3.4.2
- Kotlin: 2.1.0 → 2.1.10
- SpringDoc OpenAPI: 2.8.3 → 2.8.4

### Mejoras en el código
- Implementación de verificaciones de nulos usando `Objects.requireNonNull()`
- Eliminación de mensaje de año nuevo temporal
- Optimización de validaciones en el servicio de chequeras

## Detalles técnicos

### Cambios en `pom.xml`
```xml
<parent>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-parent</artifactId>
<version>3.4.2</version>
</parent>
...
<properties>
<kotlin.version>2.1.10</kotlin.version>
</properties>
...
<dependency>
<groupId>org.springdoc</groupId>
<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
<version>2.8.4</version>
</dependency>
```

### Mejoras en el manejo de nulos
- Agregadas verificaciones de nulos para objetos críticos:
  - Persona
  - Facultad
  - TipoChequera
  - Geografica
  - Lectivo
  - ArancelTipo
  - Producto
  - Domicilio

## Impacto
- Mayor estabilidad del sistema
- Reducción de posibles NullPointerExceptions
- Mejor manejo de errores
- Dependencias actualizadas con últimas correcciones de seguridad

## Tipo de cambio
- [x] Actualización de dependencias
- [x] Mejora de código
- [ ] Nueva funcionalidad
- [ ] Breaking change

## Checklist
- [ ] Pruebas unitarias actualizadas
- [ ] Pruebas de integración ejecutadas
- [ ] Documentación actualizada
- [ ] Changelog actualizado

---

## #29: feat(rabbitmq): implement transactional messages and cache optimization
**Creado:** 2025-01-20T12:46:19+00:00
**Cerrado:** 2025-01-20T12:46:34+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

- Enable transaction management in RabbitMQ configuration
- Configure RabbitTemplate with channel transactions
- Add @Transactional annotation to message consumer
- Implement Jackson2JsonMessageConverter for message handling
- Add Caffeine cache dependency for LoadBalancer optimization

This implementation ensures message processing atomicity and improves error handling through transactional operations. The Caffeine cache addition optimizes the LoadBalancer performance in production.

Closes #28

---

## #28: Implementación de Mensajes Transaccionales y Mejoras en el Caché
**Creado:** 2025-01-20T12:42:24+00:00
**Cerrado:** 2025-01-20T12:42:34+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Implementación de Mensajes Transaccionales y Mejoras en el Caché

## Descripción
Se implementó el manejo transaccional de mensajes en RabbitMQ y se mejoró el sistema de caché para el balanceador de carga.

## Cambios Realizados

### 1. Configuración de Mensajes Transaccionales
- Se habilitó el manejo transaccional en RabbitMQConfig con `@EnableTransactionManagement`
- Se configuró RabbitTemplate para usar transacciones con `setChannelTransacted(true)`
- Se agregó la anotación `@Transactional` al consumer de mensajes
- Se implementó Jackson2JsonMessageConverter para el manejo de mensajes

### 2. Mejoras en el Sistema de Caché
- Se agregó la dependencia de Caffeine para optimizar el caché del LoadBalancer
- Versión implementada: 3.2.0

## Beneficios
- Mayor consistencia en el procesamiento de mensajes
- Garantía de atomicidad en las operaciones
- Mejor manejo de errores y recuperación
- Optimización del rendimiento del balanceador de carga

## Archivos Modificados
- pom.xml
- src/main/java/um/tesoreria/sender/configuration/RabbitMQConfig.java
- src/main/java/um/tesoreria/sender/consumer/ReciboConsumer.java

## Testing
- [ ] Verificar el procesamiento transaccional de mensajes
- [ ] Comprobar el manejo de errores y rollbacks
- [ ] Validar el rendimiento del caché con Caffeine

---

## #27: feat(messaging): implementar sistema de mensajería RabbitMQ para recibos
**Creado:** 2025-01-16T18:05:55+00:00
**Cerrado:** 2025-01-16T18:06:24+00:00

**Labels:** enhancement

* feat(config): agregar configuración de RabbitMQ
* feat(consumer): implementar ReciboConsumer para procesamiento asíncrono
* chore(deps): actualizar springdoc-openapi a 2.8.3
* chore(deps): agregar spring-boot-starter-amqp
* chore(deps): actualizar hibernate-validator a 9.0.0.CR1
* refactor(service): optimizar null checks en ReciboService
* refactor(service): mejorar manejo de strings vacíos
* feat(config): agregar configuración de logging para RabbitMQ

BREAKING CHANGE: La generación y envío de recibos ahora se procesa de manera asíncrona a través de RabbitMQ.

Los cambios incluyen:
- Nueva configuración de RabbitMQ requerida en bootstrap.yml
- Implementación de colas persistentes para recibos y pruebas
- Sistema de procesamiento asíncrono de recibos
- Mejoras en el manejo de errores y logging
- Optimizaciones de código en ReciboService

Closes #26

---

## #26: Integración de RabbitMQ para el procesamiento asíncrono de recibos
**Creado:** 2025-01-16T18:02:54+00:00
**Cerrado:** 2025-01-16T18:03:06+00:00

**Labels:** enhancement

# Integración de RabbitMQ para el procesamiento asíncrono de recibos

## Descripción
Se requiere implementar un sistema de mensajería asíncrona usando RabbitMQ para el procesamiento y envío de recibos electrónicos. Esta implementación permitirá un mejor manejo de la carga y una arquitectura más resiliente.

## Cambios propuestos

### Dependencias
- Actualización de springdoc-openapi a versión 2.8.3
- Adición de spring-boot-starter-amqp para soporte de RabbitMQ
- Actualización de hibernate-validator a versión 9.0.0.CR1

### Nuevas funcionalidades
1. Configuración de RabbitMQ
   - Creación de colas persistentes para recibos y pruebas
   - Configuración de conexión con RabbitMQ

2. Implementación de consumidor
   - Procesamiento de mensajes de recibos
   - Sistema de logging para monitoreo
   - Manejo de errores y excepciones

3. Mejoras en el código existente
   - Optimización de null checks usando Objects.requireNonNull
   - Mejora en el manejo de strings vacíos
   - Simplificación de código redundante

## Configuración técnica

```yaml
spring:
  rabbitmq:
    host: rabbitmq
    port: 5672
    username: admin
    password: admin
```


## Impacto
- Mejor manejo de carga en el procesamiento de recibos
- Sistema más resiliente ante fallos
- Mejor monitoreo del proceso de envío de recibos
- Código más robusto y seguro

## Tipo de cambio
- [x] Nueva funcionalidad
- [x] Mejora de código
- [x] Actualización de dependencias
- [x] Cambios de configuración

## Checklist
- [ ] Pruebas de integración con RabbitMQ
- [ ] Documentación de nuevos endpoints
- [ ] Configuración de monitoreo
- [ ] Pruebas de carga
- [ ] Revisión de seguridad

---

## #25: feat(email): actualizar contenido del correo de recordatorio de pagos
**Creado:** 2024-12-31T11:14:57+00:00
**Cerrado:** 2024-12-31T11:15:39+00:00

**Milestone:** Cambio de texto de correo

**Labels:** enhancement

* feat(email): modificar mensaje inicial para ser más orientado a la acción
* feat(email): agregar mensaje de buenos deseos para 2025
* feat(email): incluir mensaje de cierre más amigable
* feat(email): agregar aclaración sobre pagos realizados
* feat(email): actualizar asunto del correo para mayor claridad

Los cambios mejoran la comunicación con los alumnos haciendo el mensaje:
- Más personal y amigable
- Con información más clara sobre el propósito
- Incluyendo aclaraciones importantes sobre pagos ya realizados

Closes #24

---

## #24: Actualización del contenido del correo electrónico de recordatorio de pagos
**Creado:** 2024-12-31T11:11:35+00:00
**Cerrado:** 2024-12-31T11:15:41+00:00

**Milestone:** Cambio de texto de correo

**Labels:** enhancement

# Actualización del contenido del correo electrónico de recordatorio de pagos

## Descripción
Se requiere actualizar el contenido del correo electrónico de recordatorio de pagos para mejorar la comunicación con los alumnos y agregar mensajes más personalizados.

## Cambios propuestos
- Modificar el mensaje inicial para hacerlo más orientado a la acción
- Agregar mensaje de buenos deseos para el año 2025
- Incluir mensaje de cierre más amigable
- Agregar aclaración sobre pagos ya realizados
- Actualizar el asunto del correo para hacerlo más claro y directo

## Detalles técnicos
Los cambios se realizarán en el archivo `src/main/java/um/tesoreria/sender/service/ChequeraService.java`:

1. Actualización del mensaje inicial:
   - De: "Le compartimos los detalles de las próximas cuotas a vencer"
   - A: "Para agilizar tu gestión de pago te acercamos los enlaces de las próximas cuotas a vencer"

2. Agregar mensaje de año nuevo:
   - "¡Que tengas un excelente 2025 y que concretes todos tus proyectos!"

3. Agregar mensajes de cierre:
   - "Hasta pronto, seguimos en contacto"
   - "Si ya has cancelado tu cuota desestima este recordatorio."

4. Modificar el asunto del correo:
   - De: "Envío de Enlace de MercadoPago -> [nombreAlumno]"
   - A: "Recordatorio - Pago cuota UM -> [nombreAlumno]"

## Impacto
Estos cambios mejorarán la experiencia del usuario al:
- Hacer la comunicación más personal y amigable
- Proporcionar información más clara sobre el propósito del correo
- Incluir aclaraciones importantes sobre pagos ya realizados

## Tipo de cambio
- [x] Mejora de texto/contenido
- [ ] Corrección de bug
- [ ] Nueva funcionalidad
- [ ] Cambio de configuración

## Checklist
- [ ] El código ha sido revisado
- [ ] Se han realizado pruebas de envío de correo
- [ ] La documentación ha sido actualizada

---

## #23: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-29T00:46:50+00:00
**Cerrado:** 2024-12-29T00:47:44+00:00

Sin descripción

---

## #22: Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-29T00:45:31+00:00
**Cerrado:** 2024-12-29T00:47:45+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #21: fix(docker): correct JAR file path in Dockerfile.local
**Creado:** 2024-12-13T11:09:16+00:00
**Cerrado:** 2024-12-13T11:09:45+00:00

- Simplify build stage working directory to /build
- Update JAR copy path to match new working directory
- Maintain image assets copying and entrypoint configuration

BREAKING CHANGE: Build context path has changed from /usr/app to /build

---

## #20: Bug: Incorrect JAR file path in Dockerfile.local
**Creado:** 2024-12-13T11:06:15+00:00
**Cerrado:** 2024-12-13T11:09:46+00:00

**Labels:** bug

## 🐛 Bug: Incorrect JAR file path in Dockerfile.local

### Description
The current Dockerfile.local has an issue with the path where the JAR file is being generated and copied. The `COPY` instruction is trying to copy from `/usr/app/target/*.jar`, but this path might not be consistent with the actual build output location.

### Current Behavior
- The build process may fail when trying to copy the JAR file
- The application cannot start due to missing JAR file

### Expected Behavior
- The JAR file should be correctly copied from the build stage to the runtime stage
- The application should start successfully

### Proposed Solution
Update the Dockerfile.local to use the correct path for copying the JAR file:

Build stage
FROM maven:3-eclipse-temurin-21-alpine AS build
WORKDIR /build
COPY . .
RUN --mount=type=cache,target=/root/.m2 mvn package -Dmaven.test.skip=true

Runtime stage
FROM eclipse-temurin:21-jre-alpine
RUN apk update && apk add curl
COPY --from=build /build/target/.jar app.jar
COPY marca_etec.png marca_etec.png
COPY marca_um.png marca_um.png
COPY medio_pago_1.png medio_pago_1.png
COPY medio_pago_2.png medio_pago_2.png
ENTRYPOINT ["java","-jar","/app.jar"]


### Changes Made
1. Simplified the build stage working directory to `/build`
2. Updated the JAR copy path to match the new working directory
3. Maintained all other functionality including image copying and entrypoint

### Additional Notes
- This change ensures better consistency in file paths
- The build cache functionality is preserved
- All required assets are still copied to the final image

### Environment
- Docker version: Docker version 27.3.1, build ce1223035a
- OS: Arch Linux x86_64

### Labels
- bug
- docker
- configuration


---

## #19: Cambio mínimo en la configuración del dockerfile.local
**Creado:** 2024-12-08T18:16:53+00:00
**Cerrado:** 2024-12-08T18:17:00+00:00

Sin descripción

---

## #18: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T07:53:29+00:00
**Cerrado:** 2024-12-06T07:53:36+00:00

…doc 2.7.0

---

## #17: Cambios en la impresión del PDF y en la estructura del correo
**Creado:** 2024-11-29T01:02:00+00:00
**Cerrado:** 2024-11-29T01:02:08+00:00

Sin descripción

---

## #16: Cambios en la impresión del PDF y en la estructura del correo
**Creado:** 2024-11-29T00:52:11+00:00
**Cerrado:** 2024-11-29T00:52:18+00:00

Sin descripción

---

## #15: 2024 11 28 cambios impresion correo chequera
**Creado:** 2024-11-29T00:29:23+00:00
**Cerrado:** 2024-11-29T00:29:32+00:00

Sin descripción

---

## #14: Agregado del logo de la ETEC y la UM al correo electrónico de 'chequera'
**Creado:** 2024-11-28T09:13:19+00:00
**Cerrado:** 2024-11-28T09:13:32+00:00

Sin descripción

---

## #13: Agregado de tilde para agregar o no el código de barras al PDF
**Creado:** 2024-11-26T08:49:35+00:00
**Cerrado:** 2024-11-26T08:49:58+00:00

Sin descripción

---

## #12: Agregado del código de barras
**Creado:** 2024-11-25T22:49:34+00:00
**Cerrado:** 2024-11-25T22:49:39+00:00

Sin descripción

---

## #11: Cambio de código de barras del PDF por enlace al portal del alumno
**Creado:** 2024-11-25T12:34:27+00:00
**Cerrado:** 2024-11-25T12:34:34+00:00

Sin descripción

---

## #10: Cambios para reutilizar el mismo enlace y evitar inconvenientes con p…
**Creado:** 2024-11-23T15:54:42+00:00
**Cerrado:** 2024-11-23T15:54:47+00:00

…agos duplicados

---

## #9: Adecuacion envio de chequera
**Creado:** 2024-11-20T20:24:43+00:00
**Cerrado:** 2024-11-20T20:25:02+00:00

Sin descripción

---

## #8: Cambios para un diseño más responsivo
**Creado:** 2024-11-19T19:44:57+00:00
**Cerrado:** 2024-11-19T19:45:02+00:00

Sin descripción

---

## #7: Diseño nuevo del mail de MP
**Creado:** 2024-11-19T18:18:32+00:00
**Cerrado:** 2024-11-19T18:18:39+00:00

Sin descripción

---

## #6: Upgrading versions
**Creado:** 2024-11-14T00:09:59+00:00
**Cerrado:** 2024-11-14T00:10:07+00:00

Sin descripción

---

## #5: Upgrading versions
**Creado:** 2024-10-02T09:08:12+00:00
**Cerrado:** 2024-10-02T09:08:37+00:00

Sin descripción

---

## #4: Configuration changed
**Creado:** 2024-09-11T18:52:31+00:00
**Cerrado:** 2024-09-11T18:52:54+00:00

Sin descripción

---

## #3: Thining Dockerfile
**Creado:** 2024-09-09T09:35:11+00:00
**Cerrado:** 2024-09-09T09:35:18+00:00

Sin descripción

---

## #2: Changing chequera controller to sender-service
**Creado:** 2024-08-08T23:16:49+00:00
**Cerrado:** 2024-08-08T23:16:57+00:00

Sin descripción

---

## #1: Update README.md
**Creado:** 2024-08-08T23:16:29+00:00
**Cerrado:** 2024-08-08T23:16:34+00:00

Sin descripción

---

