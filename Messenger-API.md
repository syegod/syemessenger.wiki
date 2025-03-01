# Account:

- username - globally unique, length - [8, 64]
- email - globally unique, length - [8, 64]
- password - length - [8, 64]

# Room

- name - globally unique

# Account REST API

- confirm account
    - authentication or authorization is not needed
    - request: account_id, uuid
    - response: void or error

# Account API

- create account
    - authentication or authorization is not needed
    - request: username, email, password
    - response: account info or error

- resend confirmation email
    - authentication or authorization is not needed
    - request: email or username, password
    - response: void or error

- update account
    - only authenticated and authorized client may use this API
    - after updating email send confirmation again and set account status to NON_CONFIRMED
    - only account owner may use this API
    - request: username, email, password
    - response: account info

- login
    - authentication or authorization is not needed
    - only confirmed account can be logged in
    - request: email or username, password
    - response: account id or error

- get account
    - only authenticated and authorized client may use this API
    - request: (optional) id
    - response: account id

- get rooms
    - only authenticated and authorized client may use this API
    - request:
        - limit
        - offset
        - order by

    - response: 
        - list of room infos
        - limit 
        - offset
        - total count

# Room API

- create room
    - only authenticated and authorized client may use this API
    - request:
        - name - required, globally unique
        - owner_id - required
        - description - optional, max length 200
    - response
        - room info
        
- update room
    - only authenticated and authorized client may use this API
    - only room owner may use this API
    - request:
        - room_id - required
        - description - required, max length 200
    - response
        - room info

- get room info
    - only authenticated and authorized client may use this API
    - only room members may use this API
    - request:
        - room_id - required
    - response:
        - room info

- join room
    - only authenticated and authorized client may use this API
    - only non-blocked account in this room can join
    - request:
        - room_name - required
    - response:
        - void

- leave room
    - only authenticated and authorized client may use this API
    - only room members may use this API
    - if room owner leaves room then room is marked inactive
    - request:
        - room_id - required
    - response:
        - void

- get room members
    - only authenticated and authorized client may use this API
    - only room member may use this API
    - request:
        - room id
        - limit
        - offset
        - order by
    - response: 
        - list of account infos
        - limit 
        - offset
        - total count


- remove members
    - only authenticated and authorized client may use this API
    - only room owner may use this API
    - request:
        - room_id - required
        - member_ids - required
    - response:
        - void

- block members
    - only authenticated and authorized client may use this API
    - only room owner may use this API
    - request:
        - room_id - required
        - member_ids - required
    - response:
        - void

- unblock members
    - only authenticated and authorized client may use this API
    - only room owner may use this API
    - request:
        - room_id - required
        - member_ids - required
    - response:
        - void

- list rooms
    - only authenticated and authorized client may use this API
    - request:
        - keyword (String) - optional
        - limit - optional, if not present limit 50
        - offset - optional, if not present offset 0
        - orderBy (ASC / DESC) - optional, if not present DESC
    - response:
        - list of room infos
        - offset
        - limit
        - total count

- get blocked members
   - only authenticated and authorized client may use this API
   - only room owner may use this API
   - request:
       - limit - optional, if not present limit 50
       - offset - optional, if not present offset 0
       - orderBy (ASC / DESC) - optional, if not present DESC
    - response:
       - list of account infos
       - offset
       - limit
       - total count

# Message API

- subscribe
    - get N last messages and then listen to new messages (not a part of MVP)
    - only authenticated and authorized client may use this API
    - subscribing to another room automatically unsubscribe from previous
    - only room members may use this API
    - request:
        - room_id - required
    - response stream:
        - list of messages (snapshot)
        - end of snapshot
        - message stream

- unsubscribe
    - only authenticated and authorized client may use this API
    - only room members may use this API
    - we should stop receiving any new messages from current message stream
    - request: void
    - response: void

- send message
    - only authenticated and authorized client may use this API
    - only room members may use this API
    - request:
        - message (String) - required
    - response:
        - void

# Message History API

As a client i want to see historical messages and filter them. Should be allowed to filter only those messages from the rooms, which belongs to my # 
account. 

- list messages
    - only authenticated and authorized client may use this API
    - request:
        - room - required
        - from (dd-mm-yyyy HH:MM:SS) - optional
        - to (dd-mm-yyyy HH:MM:SS) - optional
        - timezone (String) - required if from or to is present
        - keyword (String) - optional, length: min 3 - max 64
        - limit - optional, if not present limit 50
        - offset - optional, if not present offset 0
        - orderBy (ASC / DESC) - optional, if not present DESC
    - response:
        - list of messages
        - offset
        - limit
        - total count