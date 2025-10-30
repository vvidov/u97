[📋 Table of Contents](../toc.md)

---

# Hash Message Authentication Codes (HMAC)

Hash Message Authentication Codes (HMAC) use a hash function in combination with a secret key to create a message authentication code that can be used to verify the data integrity and authenticity of data. Only systems that also possess the secret key can detect changes to the message content.

Table 1. Supported Hash Message Authentication CodesAlgorithm | Meaning  
---|---  
HMAC_MD5 | HMAC using MD5 hash  
HMAC_SHA1 |  HMAC using SHA-1 hash  
HMAC_SHA224 | HMAC using SHA-2 (224 bits) hash  
HMAC_SHA256 |  HMAC using SHA-2 (256 bits) hash  
HMAC_SHA384 | HMAC using SHA-2 (384 bits) hash  
HMAC_SHA512 |  HMAC using SHA-2 (512 bits) hash