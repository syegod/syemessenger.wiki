To encode and decode messages from Kafka, [SBE](https://github.com/aeron-io/simple-binary-encoding) (Simple Binary Encoding) was used. This message format was chosen due to its speed of encoding and decoding data, relative simplicity and small message size.

SBE is used to encode events in Kafka such as: LeaveRoomEvent, RemoveFromRoomEvent, BlockedInRoomEvent and RoomMessage.