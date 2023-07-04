* Entropy is a measure of randomness and is useful for things like determining the strength of a password
* Entropy is measured in bits
* Hash functions are functions that map a variable amount of data into a fixed size output
     * Collision resistant (hard to find two different inputs that describe the same output)
* Key derivation functions (KDFs) are very similar to hash functions but have an extra property (it is slow to compute)
* Symmetric Key Cryptography have a key generation function which is a randomized function that produces the key
* They also have a pair of functions, encrypt which produces cipher text and decrypt does the opposite and takes cipher text along with the key and produces the plaintext
* Given the cipher text, you cant figure out the plain text without the key
* If you take something and encrypt it, you have to decrypt it using the same key used to enrypt
* One common application of hash functions is to store passwords in a password database
* A salt value is a large random string can be used to store in a password database along with a hash of the passwod with the salt appended to it
* Asymmetric Key Cryptography also includes a key generation function which is randomized like in Symmetric Key Cryptography, but instead of producing a single key, it produces a pair of keys, one of which is referred to as a public key and the other is referred to as a private key
* These different keys have different functions:
        * encrypt (p, public key) -> c
        * decrypt (c, private key) -> p
* Hybrid Encryption uses a combination of symmetric key and asymmetric key cryptography