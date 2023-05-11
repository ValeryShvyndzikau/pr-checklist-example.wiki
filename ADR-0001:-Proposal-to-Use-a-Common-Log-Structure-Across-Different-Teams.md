## Context

Our organization consists of multiple development teams working on various projects, and each team currently uses their own logging format for their applications. This has resulted in inconsistencies and difficulties in correlating logs across different teams and applications. To address this problem, we are considering the proposal to use a common log structure across all teams.

## Decision

We have decided to adopt a common log structure across all teams. The proposed log structure will consist of the following fields:

- Timestamp: The timestamp of the log message
- Log Level: The severity of the log message (e.g., DEBUG, INFO, WARN, ERROR, FATAL)
- Component: The name of the component or service that generated the log message
- Message: The log message content
- Trace ID: A unique identifier that links related log messages together
- Correlation ID: A unique identifier that links a log message to a specific request or operation
- User ID: The ID of the user associated with the log message (if applicable)

```typescript
interface LogMessage {
  level: 'DEBUG' | 'INFO' | 'WARN' | 'ERROR;
  timestamp: string;
  correltionId: string;
  callerId: string; 
  message: string;
  payload?: any;
  error?: Error;
  context: {
    system: string; // 'Esntial'
    component: string; // TBD, component-station id or/and some readable name that is consistent  
    functionName: string;
    region: string;
    environment: string;
    tenantId?: strig; // Nice to have when possible
    orderId?: string; // Nice to have when possible
    myCustomField?: any; // Any custom field depending on workload, context, etc.
  }

}
```
We will provide guidelines and documentation for how to use this log structure and the recommended logging libraries and tools to use across different programming languages and platforms.

## Consequences

### Pros

- A common log structure will make it easier to search, filter, and analyze logs across different teams and applications.
- Correlating logs from multiple services and systems will be simpler, reducing the time and effort required for debugging and troubleshooting.
- Teams can benefit from insights from log analytics tools and platforms that rely on common log structures.
- Teams can collaborate more effectively by sharing log data with a common format and understanding.

### Cons

- There may be some upfront effort required for teams to adopt the common log structure and update their logging libraries and tools.
- Some teams may have specific requirements or use cases that are not fully supported by the common log structure, which may require additional customization.

## Status

This decision is approved and will be communicated to all teams and stakeholders. We will provide additional resources and support to help teams adopt the common log structure in a timely and effective manner.
