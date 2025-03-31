# Outbox Room Processor  

The **Outbox Room Processor** helps solve issues related to multi-server room membership synchronization.  

## The Problem  
Synchronizing room membership across multiple servers requires a **consistent, atomic, and durable** approach. The system must ensure that no inconsistencies arise, especially when parts of it become inactive.  

For example, consider a scenario where a **room owner wants to remove a member** from a room, but **Kafka is unavailable** at that moment. Despite this failure, the system must guarantee that the member is removed successfully.  

## The Solution  
The **Outbox Pattern** provides a reliable solution to this problem:  

- When a **room membership event** occurs (e.g., a member is removed), it is first **saved to the database** on the server where the room owner is active.  
- One server runs a **dedicated thread** executing the `OutboxRoomProcessor`.  
- This processor **fetches new events** from the database and sends them to **Kafka**.  
- Kafka then **distributes the event** across all servers, ensuring system-wide consistency.  

This approach ensures that even if a component of the system is temporarily unavailable, critical membership changes are **never lost**.  

![photo_2025-03-30_16-52-09](https://github.com/user-attachments/assets/c1bc779c-a1a3-4175-b275-04f6ac77335d)
