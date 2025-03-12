| Variable Name                       | Type      | Description                                | Default Value |
|-------------------------------------|-----------|--------------------------------------------|---------------|
| `syemessenger.port`                              | `int`     | The port number for the server             | `8080`        |
| `syemessenger.dbUrl`                             | `String`  | The database connection URL                | N/A           |
| `syemessenger.dbUser`                            | `String`  | The database username                      | N/A           |
| `syemessenger.dbPassword`                        | `String`  | The database password                      | N/A           |
| `syemessenger.kafkaBootstrapServers`             | `String`  | Kafka bootstrap servers                    | N/A           |
| `syemessenger.kafkaConsumerGroup`                | `String`  | Kafka consumer group                       | N/A           |
| `syemessenger.shouldRunRoomOutboxProcessor`      | `boolean` | Determines if the room outbox processor should run | `false`           |
| `syemessenger.roomOutboxProcessorRunDelay`       | `int`     | Delay between room outbox processor runs (in milliseconds) | `300`         |
