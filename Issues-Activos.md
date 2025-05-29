# Issues Activos - Servicio de Envío

## #66: Mejora en el manejo de inscripciones y envío de emails
**Creado:** 2025-05-29T16:06:11+00:00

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

