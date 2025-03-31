# Account API

## Create Account
- **Authentication/Authorization:** Not required  
- **Request:**  
  - `username`
  - `email`
  - `password`
- **Response:**  
  - Account info or error  

## Resend Confirmation Email
- **Authentication/Authorization:** Not required  
- **Request:**  
  - `email` or `username`
  - `password`
- **Response:**  
  - Void or error  

## Update Account
- **Authentication/Authorization:** Required  
- **Only the account owner may use this API**  
- **If email is updated, the account status is set to `NON_CONFIRMED` and a confirmation email is sent again**  
- **Request:**  
  - `username`
  - `email`
  - `password`
- **Response:**  
  - Account info  

## Login
- **Authentication/Authorization:** Not required  
- **Only confirmed accounts can log in**  
- **Request:**  
  - `email` or `username`
  - `password`
- **Response:**  
  - Account ID or error  

## Get Account
- **Authentication/Authorization:** Required  
- **Request:**  
  - `(optional) id`
- **Response:**  
  - Account ID  

## Get Rooms
- **Authentication/Authorization:** Required  
- **Request:**  
  - `limit`
  - `offset`
  - `orderBy`
- **Response:**  
  - List of room infos  
  - `limit`  
  - `offset`  
  - `totalCount`  

# Room API

## Create Room
- **Authentication/Authorization:** Required  
- **Request:**  
  - `name` (required, globally unique)  
  - `owner_id` (required)  
  - `description` (optional, max length 200)  
- **Response:**  
  - Room info  

## Update Room
- **Authentication/Authorization:** Required  
- **Only room owners may use this API**  
- **Request:**  
  - `room_id` (required)  
  - `description` (required, max length 200)  
- **Response:**  
  - Room info  

## Get Room Info
- **Authentication/Authorization:** Required  
- **Only room members may use this API**  
- **Request:**  
  - `room_id` (required)  
- **Response:**  
  - Room info  

## Join Room
- **Authentication/Authorization:** Required  
- **Only non-blocked accounts in this room can join**  
- **Request:**  
  - `room_name` (required)  
- **Response:**  
  - Void  

## Leave Room
- **Authentication/Authorization:** Required  
- **Only room members may use this API**  
- **If room owner leaves, the room is marked inactive**  
- **Request:**  
  - `room_id` (required)  
- **Response:**  
  - Void  

## Get Room Members
- **Authentication/Authorization:** Required  
- **Only room members may use this API**  
- **Request:**  
  - `room_id`
  - `limit`
  - `offset`
  - `orderBy`
- **Response:**  
  - List of account infos  
  - `limit`  
  - `offset`  
  - `totalCount`  

## Remove Members
- **Authentication/Authorization:** Required  
- **Only room owners may use this API**  
- **Request:**  
  - `room_id` (required)  
  - `member_ids` (required)  
- **Response:**  
  - Void  

## Block Members
- **Authentication/Authorization:** Required  
- **Only room owners may use this API**  
- **Request:**  
  - `room_id` (required)  
  - `member_ids` (required)  
- **Response:**  
  - Void  

## Unblock Members
- **Authentication/Authorization:** Required  
- **Only room owners may use this API**  
- **Request:**  
  - `room_id` (required)  
  - `member_ids` (required)  
- **Response:**  
  - Void  

## List Rooms
- **Authentication/Authorization:** Required  
- **Request:**  
  - `keyword` (optional, string)  
  - `limit` (optional, default: 50)  
  - `offset` (optional, default: 0)  
  - `orderBy` (ASC/DESC, optional, default: DESC)  
- **Response:**  
  - List of room infos  
  - `offset`  
  - `limit`  
  - `totalCount`  

## Get Blocked Members
- **Authentication/Authorization:** Required  
- **Only room owners may use this API**  
- **Request:**  
  - `limit` (optional, default: 50)  
  - `offset` (optional, default: 0)  
  - `orderBy` (ASC/DESC, optional, default: DESC)  
- **Response:**  
  - List of account infos  
  - `offset`  
  - `limit`  
  - `totalCount`  

# Message API

## Subscribe
- **Authentication/Authorization:** Required  
- **Subscribing to another room automatically unsubscribes from the previous one**  
- **Only room members may use this API**  
- **Request:**  
  - `room_id` (required)  
- **Response Stream:**  
  - List of messages (snapshot)  
  - End of snapshot  
  - Message stream  

## Unsubscribe
- **Authentication/Authorization:** Required  
- **Only room members may use this API**  
- **Stops receiving any new messages from the current message stream**  
- **Request:**  
  - Void  
- **Response:**  
  - Void  

## Send Message
- **Authentication/Authorization:** Required  
- **Only room members may use this API**  
- **Request:**  
  - `message` (string, required)  
- **Response:**  
  - Void  

# Message History API

Clients should be able to view and filter historical messages, but only for rooms they belong to.  

## List Messages
- **Authentication/Authorization:** Required  
- **Request:**  
  - `room` (required)  
  - `from` (optional, `dd-mm-yyyy HH:MM:SS`)  
  - `to` (optional, `dd-mm-yyyy HH:MM:SS`)  
  - `timezone` (string, required if `from` or `to` is present)  
  - `keyword` (optional, min 3 - max 64 chars)  
  - `limit` (optional, default: 50)  
  - `offset` (optional, default: 0)  
  - `orderBy` (ASC/DESC, optional, default: DESC)  
- **Response:**  
  - List of messages  
  - `offset`  
  - `limit`  
  - `totalCount`  
