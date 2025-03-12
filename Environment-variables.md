| Variable Name                       | Type      | Description                                | Default Value |
|-------------------------------------|-----------|--------------------------------------------|---------------|
| `port`                              | `int`     | The port number for the server             | `8080`        |
| `dbUrl`                             | `String`  | The database connection URL                | N/A           |
| `dbUser`                            | `String`  | The database username                      | N/A           |
| `dbPassword`                        | `String`  | The database password                      | N/A           |
| `kafkaBootstrapServers`             | `String`  | Kafka bootstrap servers                    | N/A           |
| `kafkaConsumerGroup`                | `String`  | Kafka consumer group                       | N/A           |
| `shouldRunRoomOutboxProcessor`      | `boolean` | Determines if the room outbox processor should run | `false`           |
| `roomOutboxProcessorRunDelay`       | `int`     | Delay between room outbox processor runs (in milliseconds) | `300`         |
