[Diffie-Hellman Key Exchange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange) is a cryptographic method of jointly generating a symmetric key in order to secure a communication channel despite the (possible) presence of eavesdroppers at every step of the conversation.

Mekton Online's Base module implements this during the client-server handshake protocol in order to set up such a key before anything sensitive (e. g. the password) is sent.

# Parameters
Diffie-Hellman Key Exchange has two publicly-agreed-upon parameters; One very large prime (the _modulus_) and one primitive root of said prime (the _base_). Any other parameters are nonces, generated randomly at runtime and not stored anywhere else.

For Mekton Online's Base module, these parameters are:

### Modulus
2^130 - 5
### Base
6

In the future, a larger (2048-bit) modulus is planned; Optimizations are yet necessary to make this usable in an expedient manner.