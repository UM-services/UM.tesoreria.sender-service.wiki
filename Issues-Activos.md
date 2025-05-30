# Issues Activos - Servicio de Envío

## #68: Integración de ToolClient para validación de emails
**Creado:** 2025-05-30T19:41:31+00:00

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

