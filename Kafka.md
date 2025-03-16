In order for messages and membership in rooms to be synchronized, it is necessary to provide inter-server communication. To provide this communication, I used the Kafka message broker together with the Outbox Pattern.

- When a new message comes into the room, it is sent via Kafka to all active servers.

- Kafka ensures that events are synchronized between servers. When a user leaves a room, or is kicked or blocked from the room, all active servers receive this event and, if the user is subscribed to the room, remove them from the subscribed list.