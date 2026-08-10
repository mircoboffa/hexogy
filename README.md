
# Welcome to Hexogy

Hexogy is a peer-to-peer messanger designed to protect the privacy of every user.


## How it works
#### HELLO:
On signup, Hexogy generates a keypair for every client session. Once a communication is started between users, a `(sender_address)-HELLO-(receipient_address)` message is signed and sent to a self-hosted server, and shared across all server relays. The other client then scans a server unit and receives the HELLO message, containing the peer's public key. 

#### Connection Exchange:
The receipient now broadcasts a new signed message to the relay with the follwing format `(receipient_address)-READY-(sender_address)` to confirm the connection.

(handshake_image)

#### Encryption:
Once the exchange has occurred, the two parties have received each other's address, a new **common** shared secret is generated client-side on both ends using a ECDH key agreement, which is calculated with the following formula:

```
shared_pub_key * own_private_key = shared_secret
```

#### Storage:
After the generation, the secret is safely held client-side, on both ends, in order to encrypt further messages.

#### Messages:
Encryption:

When a new message is created, the client encrypts the content using the shared secret via AES Encryption, and broadcasts the encrypted hash (as well with sender and receiver metadata + nonce) to an available relay.

```
Example:

aes_key = derive_aes_key(sender_private_key,receiver_public_key)

nonce = 1 (Message count + 1, READY = 0)

aes_gcm = AESGCM(aes_key)
ciphertext = aes_gcm.encrypt(nonce,message)

+ signature of message-(receiver)-(nonce)-(ciphertext)
```

The relay will later on verify the authenticity of the `nonce` and the `sender` by checking its signature, and reject the transaction if any of the checks fail.

Decryption:

Via polling, the receipient is now able to filter for the metadata served by the relays
```json
{...
    "r": "receiver_address"
...}
```
And can now decrypt the signed string `message-(receiver)-(nonce)-(ciphertext)` to verify newily its authenticity, and display the final content.

## Notes
This project is still undergoing developement, which is why the indicated intructions may be incomplete / inaccurate.
If you notice something I forgot or that doesn't make sense please feel free to contact me.


## Links
[![portfolio](https://img.shields.io/badge/my_portfolio-000?style=for-the-badge)](https://github.com/mircoboffa)

