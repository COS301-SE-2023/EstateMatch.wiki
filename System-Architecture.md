The following three architectural patterns are preliminary. These three patterns were chosen because it seem to be the patterns that fit the current architecture of the system and we plan to build on it.

### Micro-services
The CQRS pattern is used to separate the read and write operations into different services. The write operations (commands) is handled by a separate service responsible for updating the data, while the read operations (queries) are handled by dedicated services optimized for querying and retrieving data. This separation allows for scalability, performance optimization, and independent scaling of read and write components.

### Event-Driven
When a write command is executed, an event is published, which can then be consumed by interested subscribers. The subscribers can update their respective read models based on the events, allowing for eventual consistency between the read and write data. This pattern enables loose coupling and allows for asynchronous, scalable processing of commands and queries.

### Layered
The business logic layer handles the write operations and update the underlying data store, while a separate query layer handles the read operations and provide optimized access to the data. This separation allows for clearer separation of concerns, improved performance for read-heavy scenarios, and flexibility in scaling the read and write components independently.