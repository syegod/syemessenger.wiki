## Inter-Server Communication for Room Synchronization  

To ensure that **messages and room memberships** remain synchronized across multiple servers, **inter-server communication** is required.  

To achieve this, I implemented **Kafka** as a message broker in combination with the **Outbox Pattern**.  

### How It Works  

- When a **new message** is sent to a room, it is **broadcast via Kafka** to all active servers.  
- Kafka ensures that **events remain synchronized** across servers.  
- When a **user leaves, is kicked, or is blocked** from a room, all active servers receive this event.  
- If the user was **subscribed** to the room, they are automatically **removed from the subscribed list** on all servers.  

This approach guarantees **consistent membership management** and **reliable message synchronization** across all servers.  
