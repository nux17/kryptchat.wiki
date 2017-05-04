# Account registration

Account registration is based on a simple JSON post on the API. The server checks if the asked credentials are unique and valid. The server then computes a JWT and sends it back to the client.

![](https://img15.hostingpics.net/pics/416667SequenceactivitiesPage1.png)

# Adding a contact

Contact system management is a secure way to prevent users to send messages to anybody if they're not 'friends' beforehand.

![](https://img15.hostingpics.net/pics/335171SequenceactivitiesPage11.png)

# Sending a message

To ensure CIA, we are using a PGP like bundle for sending messages. Messages are encrypted using AES, signed using HMAC (preventing tampering) and AES key + signature are encrypted using the recipient public key.
Therefore, confidentiality is respected due to AES encryption, integrity and authenticity are insured by the HMAC signature which is encrypted.

![](https://img15.hostingpics.net/pics/565285SequenceactivitiesPage12.png)