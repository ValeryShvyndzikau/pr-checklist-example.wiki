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
  level: 'DEBUG' | 'INFO' | 'WARN' | 'ERROR'; // The severity of the log message
  timestamp: string; // The timestamp of the log message
  correlationId: string; // A unique identifier for the correlation of the log messages across different services and systems
  callerId: string; // The identifier of the caller of the log message (e.g., function name, API endpoint, or user ID)
  message: string; // The message of the log
  payload?: any; // Any additional information that could be useful to understand the log context
  error?: Error; // An error object that may be associated with the log message
  context: { // The context in which the log message was generated
    system: string; // The name of the system generating the log message
    component: string; // The name of the component generating the log message
    functionName: string; // The name of the function or method generating the log message
    region: string; // The region where the log message was generated
    environment: string; // The environment where the log message was generated (e.g., Lab, PP, Prod, etc)
    tenantId?: string; // The identifier of the tenant (if applicable)
    orderId?: string; // The identifier of the order (if applicable)
    myCustomField?: any; // Any custom field depending on the workload, context, etc.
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
