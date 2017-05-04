# Kryptchat API routes

All routes are using JSON as input and formatting responses as JSON.

All routes yields 405 METHOD\_NOT\_ALLOWED on unhandled methods.

Authorization is provided by JWT added to the &quot;Authorization&quot; header.

## Messages:

- --/messages:

Auth. requested? **YES**

Available methods: GET, POST

**POST** : Send a message

  **Parameters** :

- --username: recipient&#39;s username
- --message\_body: message body

 Server&#39;s check if recipient is a sender&#39;s contact

  **Return codes** :

- --403 FORBIDDEN: Recipient isn&#39;t a sender&#39;s contact
- --400 BAD\_REQUEST: Message isn&#39;t valid
- --200 OK: Message sent

   **GET** : Get unread messages

 Server&#39;s set read status of retrieved messages to TRUE

**        Parameters:**

- --contact: username to fect messages from

  **Return codes** :

- --200 OK: Message list

    **Return format:** JSON list

- --timestamp: message sent time
- --user\_from\_name: sender&#39;s nickname
- --user\_from\_id: sender&#39;s uuid
- --user\_to\_name: recipient&#39;s nickname
- --read: boolean on read flag
- --message\_body: encrypted message

- --/get-all-messages:

Auth. requested? **YES**

Available methods: GET

  **GET** : Get all messages

 Server&#39;s set read status of retrieved messages to TRUE

**        Parameters:**

- --contact: username to fect messages from

  **Return codes** :

- --200 OK: Message list



    **Return format:** JSON list

- --timestamp: message sent time
- --user\_from\_name: sender&#39;s nickname
- --user\_from\_id: sender&#39;s uuid
- --user\_to\_name: recipient&#39;s nickname
- --read: boolean on read flag
- --message\_body: encrypted message

## Contacts

- --/requests:

Auth. requested? **YES**

Available methods: GET, POST

  **GET** : Get pending contact requests

  **Return codes** :

- --200 OK: Requests list



    **Return format:** JSON list

- --username: contact&#39;s username
- --id: contact&#39;s uuid

  **POST:** Send a contact request

**Parameters:**

- --username: contact username

    **Return codes** :

- --404 NON\_FOUND: contact not found

- --200 OK: request sent

- --/contacts:

Auth. requested? **YES**

Available methods: GET, POST, DELETE

  **GET** : Get contacts

  **Return codes** :

- --200 OK: Contacts list



    **Return format:** JSON list

- --username: contact&#39;s username
- --id: contact&#39;s uuid

  **POST:** Accept a contact request

Server&#39;s clears request from user and add related contact on the two users

**Parameters:**

- --id: contact&#39;s uuid

    **Return codes** :

- --401 UNAUTHORIZED: user not in requests
- --400 BAD\_REQUEST: user unknown

- --200 OK: contact added

  **DELETE** : Deletes a contact

Servers remove contact on both ways

**Parameters:**

- --id: contact&#39;s uuid

    **Return codes** :

- --400 BAD\_REQUEST: users not friends

- --200 OK: contact removed

## RSA

 /rsa:

Auth. requested? **YES**

Available methods: POST

  **POST:** Update (encrypted) RSA key

**Parameters:**

- --rsa: RSA public key as plain text

    **Return codes** :

- --200 OK: RSA key updated

## Auth

 /signup:

Auth. requested? **NO**

Available methods: POST

  **POST:** Create an account

**Parameters:**

- --username: chosen username
- --password: chosen password

    **Return codes** :

- --400 BAD\_REQUEST: taken username or bad password / bad request

- --201 CREATED: account created

    **Return format:**

- --JWT token as plain text on 201

 /login:

Auth. requested? **NO**

Available methods: POST

  **POST:** Login to account

**Parameters:**

- --username: account&#39;s username
- --password: account&#39;s password

    **Return codes** :

- --404 NOT\_FOUND: invalid credentials
- --400 BAD\_REQUEST: bad request / error while generating JWT

- --200 OK: successful login

    **Return format:**

- --JWT token as plain text on 200