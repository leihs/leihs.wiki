External Authentication Keys
============================

Leihs supports only the elliptic curve digital signature
referred to as `ES256` on the [JWT](https://jwt.io/) website.

Corresponding keys can be created with [OpenSSL](https://www.openssl.org/) as in the following example.

Generate a private/public key pair:

    openssl ecparam -name prime256v1 -genkey -noout -out key-pair.pem


Extract the public key: 

    openssl ec -in key-pair.pem -pubout -out public-key.pem


The public key of the key pair of the external service goes into the field
"External public key" of the authentication system in leihs. The key pair
generated for leihs goes into "Internal private key" and "Internal public key";
the external service needs the internal public key to verify the tokens of leihs.
