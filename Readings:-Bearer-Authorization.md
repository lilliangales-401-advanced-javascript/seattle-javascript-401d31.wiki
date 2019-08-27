# JSON Web Token
An open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. _Signed tokens_ can verify the integrity of the claims contained within it, while _encrypted tokens_ hide those claims.

## Consists of:
* Header: type of token (JWT), and the signing algorithm
* Payload: claims - statements about an entity and additional data
* Signature: take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

ex. xxxx.yyyy.zzzz

![](https://cdn.auth0.com/content/jwt/encoded-jwt3.png)

## How are they secure?
Even if you know the contents of the token it is still protected by the secret key.
