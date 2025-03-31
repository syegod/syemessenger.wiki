![msghistory](https://github.com/user-attachments/assets/a2fa4855-6b24-4fc8-8726-255b9d139eb1)

## Problem:
To maintain **atomicity** and **durability**, room messages must be saved **only when** they are successfully sent via Kafka, and vice versa. Without this, we risk:

- A message saved to the database but **not delivered to Kafka**.
- A message delivered to Kafka but **not saved in the database**.

## Solution:
We use Kafka with a **"messages"** topic and two consumer groups: **"message-history-group"** and **"messages"**.

1. **Message Flow:** When a client sends a message, it’s published to Kafka’s **"messages"** topic (not directly saved to the database).
2. **Consumer Groups:**
   - **"messages"** group broadcasts the message to all subscribed users.
   - **"message-history-group"** saves the message to the **database**.

This ensures messages are saved to the database **only after** they’ve been successfully delivered via Kafka, maintaining **atomicity** and **durability**.

3. **Kafka’s Partitioning:**
   - Each partition has **one consumer** at a time.
   - Kafka listeners on multiple servers handle the message processing, ensuring **automatic failover** if a server fails.

## Key Benefits:
1. **Atomicity & Durability:** Ensures messages are either fully processed or not at all.
2. **Automatic Failover:** Ensures recovery if a server fails.
3. **Scalability & Redundancy:** Multiple Kafka listeners improve reliability and scalability.

This setup guarantees a **fault-tolerant** system for handling room messages with consistency.
