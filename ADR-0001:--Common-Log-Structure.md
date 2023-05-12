Date: May 11th, 2023

## Status
Draft

## Context

An organization consists of multiple development teams working on various projects, and each team currently uses their own logging format for their applications. This has resulted in inconsistencies and difficulties in correlating logs across different teams and applications. To address this problem, we are considering the proposal to use a common log structure across all teams.

## Decision

We have decided to start adopting a common log structure across BUY teams (with envision to make it wider).
The proposed log structure will consist of the following fields:

- `level`: The severity level of the log message (e.g., `DEBUG`, `INFO`, `WARN`, `ERROR`).
- `timestamp`: The timestamp of the log message.
- `correlationId`: A unique identifier for the correlation of the log messages across different services and systems.
- `callerId`: The identifier of the caller of the log message (e.g., function name, API endpoint, or user ID).
- `message`: The message of the log.
- `payload?`: Any additional information that could be useful to understand the log context.
- `error?`: An error object that may be associated with the log message.
- `context`:
  - `system`: The name of the system generating the log message
  - `service`: The name of the service generating the log message (TBD DevDash CI:ID + Component name)
  - `functionName`: The name of the function or method generating the log message.
  - `region`: The region where the log message was generated
  - `environment`: The environment where the log message was generated (e.g., Lab, PP, Prod, etc)
  - `tenantId?`: The identifier of the tenant (if applicable)
  - `orderId?`: The identifier of the order (if applicable)
  - `xrayTraceId?`: The X-Ray trace identifier (if applicable)
  - `myCustomField?`: Any custom field depending on the workload, context (if needed)


```typescript
interface LogMessage {
  level: 'DEBUG' | 'INFO' | 'WARN' | 'ERROR';
  timestamp: string;
  correlationId: string;
  callerId: string;
  message: string;
  payload?: unknown;
  error?: Error;
  context: {
    system: string; // TBD
    service: string; // IDs or/and constant name (e.g. id from component platform)
    functionName: string;
    region: string;
    environment: string;
    tenantId?: string;
    orderId?: string;
    myCustomField?: unknown;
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

## Implementation Details
TBD