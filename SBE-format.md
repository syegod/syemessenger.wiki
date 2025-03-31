## Message Encoding and Decoding with SBE  

To efficiently **encode and decode** messages from Kafka, I used [SBE (Simple Binary Encoding)](https://github.com/aeron-io/simple-binary-encoding).  

### Why SBE?  

SBE was chosen as the message format due to its:  
- **High performance** – Faster encoding and decoding compared to other serialization formats.  
- **Compact message size** – Reduces network bandwidth usage and storage requirements.  
- **Simplicity** – Provides an efficient, low-overhead way to structure messages.  

### SBE in Kafka Event Processing  

SBE is used to encode various **Kafka events** related to room membership and messaging, including:  
- **`LeaveRoomEvent`** – Triggered when a user voluntarily leaves a room.  
- **`RemoveFromRoomEvent`** – Sent when a user is forcibly removed from a room.  
- **`BlockedInRoomEvent`** – Indicates that a user has been blocked from accessing the room.  
- **`RoomMessage`** – Represents a new message being sent within a room.  

Using SBE ensures that these events are processed **efficiently**, minimizing **latency** and **resource consumption** across servers.  
