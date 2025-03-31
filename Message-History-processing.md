# Ensuring Atomicity and Durability in Historical Message Handling with Kafka

## Problem:
To maintain **atomicity** and **durability**, room messages must be saved **only when** they are successfully sent via Kafka, and vice versa. A simple approach of saving to a database and then sending to Kafka can lead to inconsistency if either system fails, leaving us with:

- A message saved to the database but **not delivered to Kafka**.
- A message delivered to Kafka but **not saved in the database**.

This can cause data inconsistencies and reliability issues.

## Solution:
Kafka’s default **"one consumer per partition"** strategy helps ensure reliability:

- **Partitioning:** Kafka topics are divided into partitions, with each partition having only one consumer at a time.
- **Consumer Assignment:** Run a **Kafka listener** on each server, ensuring only one server processes and saves the room message at a time.
- **Failover:** If the consumer server goes down, another server automatically takes over, ensuring continuous message processing.

## Key Benefits:
1. **Atomicity & Durability:** Ensures messages are either fully processed (saved and delivered) or not at all.
2. **Automatic Failover:** Kafka ensures the system recovers automatically if a server fails.
3. **Scalability & Redundancy:** Multiple servers with Kafka listeners improve reliability and scalability.

This setup provides a **reliable, fault-tolerant** system for handling room messages, ensuring consistency even in the event of system failures.
