# Issues Activos - Servicio de Envío

## #48: [FEATURE] Implement Message Deduplication for Chequera Processing
**Creado:** 2025-03-22T11:59:16+00:00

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

