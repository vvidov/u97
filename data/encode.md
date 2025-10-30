[📋 Table of Contents](../toc.md)

---

# $encode

Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.

$encode (Algorithm, Source, {Key {, Mode, InitializationVector } })

## Arguments

Argument  |  Description   
---|---  
Algorithm |  Encoding, encryption, or signature algorithm; see Supported Algorithms.  
Source |  Data to be encoded or encrypted.  For signature signing, it is the message to be signed.  
Key |  A key used to encrypt the data or sign a message; required if Algorithm specifies a Hash Message Authentication Code (HMAC) ,asymmetric key encryption or signature scheme, or block cipher. The length of the key must be appropriate to the algorithm. For encryption with asymmetric key algorithms, it must be a valid public key for the encryption scheme. For signature signing, it must be a valid private key for the signature scheme.  
Mode |  Block cipher mode of operation; required if Algorithm specifies a block cipher. One of: 

  * ECBelectronic code book (default) 
  * CBCcipher-block chaining 
  * CFBcipher feedback 
  * OFBoutput feedback 
  * CTRcounter 
  * CBC_CTSCBC cipher text stealing 

InitializationVector |  A unique data block, such as a time stamp or random number, used in combination with the Key to produce unique output from the same key. Required for all modes except ECB  
  
The Source, Key, and InitializationVector parameters can specify a string, variable, or field. If the data type of a variable or field is Raw, it is evaluated as data type raw. Otherwise, it is evaluated as data type string . Optional parameters are ignored if they are irrelevant. 

## Return Values

The encoding algorithms return data as a Uniface string: BASE64, HEX, URL or USTRING.

All other algorithms return encoded or encrypted data in the Uniface raw data type, which can handle the null byte (0x00) that the data may contain. If you need to get the data in the string data type, you can convert it from raw to string data type using $encode with the USTRING or HEX algorithms. 

When $encode is used for message signing, the returned value is the signature data in the Uniface raw data type.

If an error occurs, $procerror contains a negative value that identifies the exact error. Some errors provide more detailed information in the ADDITIONAL list item in $procerrorcontext. 

Table 1. Values of $procerror commonly returned by $encode  Value  |  Error constant  |  Meaning   
---|---|---  
-1780 |  UENCERR_NO_ALGORITHM |  Algorithm not found.  
-1781 |  UENCERR_NO_SOURCE  |  Source not found.   
-1782 |  UENCERR_NO_KEY  |  Key not found.   
-1783 |  UENCERR_NO_IV |  IV not found.   
-1784 |  UENCERR_INVALID_ALGORITHM  |  Invalid algorithm name.   
-1785 |  UENCERR_INVALID_MODE  |  Invalid mode name.   
-1786 |  UENCERR_INVALID_KEY_LENGTH |  Invalid key length. The key must have a specific length that depends on the algorithm.   
-1791 |  UENCERR_GENERAL  |  Encode/decode general error   
-1792 |  UENCERR_INVALID_SOURCE  |  Invalid source data   
-1793 |  UENCERR_INVALID_KEY  |  Invalid key data   
-1794  |  UENCERR_INVALID_KEY_FORMAT |  Invalid key format, must be PEM format   
-1795  |  UENCERR_INVALID_PUBLIC_KEY |  Invalid public key  
-1796  |  UENCERR_INVALID_PRIVATE_KEY  |  Invalid private key   
-1797 |  UENCERR_INVALID_IV |  Invalid IV data   
  
## Use

Allowed in all Uniface component types.

## Description

Use $encode to encrypt data, sign messages with digital signatures, and convert data from one encoding scheme to another. It supports a variety of commonly-used encryption and signature algorithms including cryptographic hash functions, hash message authentication codes (HMAC), block ciphers, RSA encryption and signature schemes, and DSA (Digital Signature Algorithm). For more information, see Cryptography Support.

$encode is useful in information security applications in which data integrity needs to be protected, or data needs to be verified or authenticated. For example, you can use $encode to: 

  * Encrypt data before storing it in a database. You can then use $decode when retrieving the information.

  * Encode and encrypt confidential data such as credit card numbers or passwords to protect their data integrity and for authentication.

  * Create digital signatures for messages to verify their data integrity and authenticity. (You can use $decode to verify a message with a digital signature).

You can also used $encode to convert data from one encoding scheme to another, because it supports encoding schemes such as hexadecimal and Base64. For example, you can convert data between Uniface raw and string data types using Uniface's internal encoding. Uniface's internal encoding is UTF-8, so if the input is a string, the converted data will be a conversion of the UTF-8 representation of that string. If the output is a string, the input must be an encrypted or encoded form of UTF-8. 

The following example shows how to convert the raw output of the MD5 encoding into a more familiar (readable) MD5Digest:

     ; Get the MD5 hash.
    vRawHash = $encode("MD5", "abc")
    vMD5Hash = $encode("HEX", vRawHash)

## Supported Algorithms

The Algorithm parameter specify must be an algorithm listed in one of the following tables, as a string.

Table 2. Encoding Schemes Algorithm |  Meaning  
---|---  
BASE64 |  Base64 encoding scheme.   
HEX |  Hexadecimal encoding scheme.   
URL |  URL encoding scheme (also known as _percent encoding_). Used to represent characters which are otherwise not allowed in URIs using allowed characters.   
URAW |  Uniface raw data type conversion. Used to convert Uniface data type String to Uniface Raw data type.   
USTRING |  Uniface string data type conversion. Used to convert Uniface data type Raw to data type String  
  
Table 3. Supported Hash FunctionsAlgorithm | Meaning  
---|---  
MD4 |  MD4 (Message Digest 4)   
MD5 |  MD5 (Message Digest 5)   
SHA1 |  SHA-1 (Secure Hash Algorithm 1)   
SHA224 | SHA-224 (Secure Hash Algorithm 224 bit)   
SHA256 | SHA-256 (Secure Hash Algorithm 256 bit)   
SHA384 | SHA-384 (Secure Hash Algorithm 384 bit)   
SHA512 | SHA-512 (Secure Hash Algorithm 512 bit)   
  
For more information, see Cryptographic Hash Functions.

Table 4. Supported Hash Message Authentication CodesAlgorithm | Meaning  
---|---  
HMAC_MD5 | HMAC using MD5 hash  
HMAC_SHA1 |  HMAC using SHA-1 hash  
HMAC_SHA224 | HMAC using SHA-2 (224 bits) hash  
HMAC_SHA256 |  HMAC using SHA-2 (256 bits) hash  
HMAC_SHA384 | HMAC using SHA-2 (384 bits) hash  
HMAC_SHA512 |  HMAC using SHA-2 (512 bits) hash  
  
For more information, see Hash Message Authentication Codes (HMAC).

Table 5. Supported Block CiphersAlgorithm | Meaning  
---|---  
AES | Advanced Encryption Standard   
RIJNDAEL |  Same as AES   
DES | Data Encryption Standard   
TDES |  Triple Data Encryption Algorithm (TDEA) as known as Triple DES   
DES_EDE3 | Same as TDES   
DES_EDE2 | Variant of TDES with 16 byte key length   
DESX | Variant of DES by XORing extra keys   
DES_XEX3 | Same as DESX   
BLOWFISH |  Blowfish   
TWOFISH |  Twofish   
  
For more information, see Block Ciphers.

Table 6. Supported RSA Algorithms  Algorithm  |  Meaning   
---|---  
RSAES_OAEP_SHA1 |  RSA Encryption Scheme based on Optimal Asymmetric Encryption Padding with SHA-1 hash function   
RSAES_OAEP_SHA224  | RSA Encryption Scheme based on Optimal Asymmetric Encryption Padding with SHA-224 hash function  
RSAES_OAEP_SHA256 |  RSA Encryption Scheme based on Optimal Asymmetric Encryption Padding with SHA-256 hash function   
RSAES_OAEP_SHA384 |  RSA Encryption Scheme based on Optimal Asymmetric Encryption Padding with SHA-384 hash function   
RSAES_OAEP_SHA512 |  RSA Encryption Scheme based on Optimal Asymmetric Encryption Padding with SHA-512 hash function   
RSAES_PKCS1V15 |  RSA Encryption Scheme based on PKCS #1 v1.5   
RSASSA_PSS_SHA1 |  RSA Signature Scheme with Appendix based on Probabilistic Signature Scheme with SHA-1 hash function   
RSASSA_PSS_SHA224 |  RSA Signature Scheme with Appendix based on Probabilistic Signature Scheme with SHA-224 hash function   
RSASSA_PSS_SHA256 |  RSA Signature Scheme with Appendix based on Probabilistic Signature Scheme with SHA-256 hash function   
RSASSA_PSS_SHA384 |  RSA Signature Scheme with Appendix based on Probabilistic Signature Scheme with SHA-384 hash function   
RSASSA_PSS_SHA512 |  RSA Signature Scheme with Appendix based on Probabilistic Signature Scheme with SHA-512 hash function   
RSASSA_PKCS1V15_MD2 |  RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with MD2 hash function. This is only for compatibility.   
RSASSA_PKCS1V15_MD5 |  RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with MD5 hash function. This is only for compatibility.   
RSASSA_PKCS1V15_SHA1 |  RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with SHA-1 hash function   
RSASSA_PKCS1V15_SHA224 |  RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with SHA-224 hash function   
RSASSA_PKCS1V15_SHA256  | RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with SHA-256 hash function   
RSASSA_PKCS1V15_SHA384 | RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with SHA-384 hash function   
RSASSA_PKCS1V15_SHA512 |  RSA Signature Scheme with Appendix based on PKCS #1 v1.5 with SHA-512 hash function   
  
![Note icon](../images/note_icon.gif)Note: The RSA and DSA algorithms are not supported on the Alpha VMS, and $procerror will be set to -1784 if one of these algorithms is called. On the Itanium VMS, these algorithms are supported but the performance is extremely slow. 

For more information, see RSA Asymmetric Key Cryptography.

Table 7. Supported DSA Algorithms  Algorithm  |  Meaning   
---|---  
DSA_SHA1  | Digital Signature Algorithm with SHA-1 hash function   
DSA_SHA224 | Digital Signature Algorithm with SHA-224 hash function  
DSA_SHA256 | Digital Signature Algorithm with SHA-256 hash function  
DSA_SHA384 | Digital Signature Algorithm with SHA-384 hash function  
DSA_SHA512 | Digital Signature Algorithm with SHA-512 hash function  
  
For more information, see Digital Signature Algorithm (DSA).

## Example: Encoding Using Hash Functions and HMAC

     ; Get the MD5 hash.
    vRawHash = $encode("MD5", "abc")
    vMD5Hash = $encode("HEX", vRawHash)
    
    ; Get the SHA1 hash in the hexadecimal format.
    vSha1 = $encode("SHA1", "abc")
    vHexStr = $encode("HEX", vSha1)
    
    ; Get the HMAC with SHA1 hash.
    vHmac = $encode("HMAC_SHA1", F1, "vKey1")

## Example: Encrypt and Decrypt String Data

$decode returns raw data, so you can use $encode with the USTRING algorithm to convert it to a string data type using Uniface internal encoding, UTF-8. 

     vEnc = $encode("BLOWFISH", "~home", "secret key")  ;encrypt the data
    vRawData = $decode("BLOWFISH", vEnc, "secret key") ;decrypt the data
    vStrgData = $encode("USTRING", vRawData)  ;convert the decrypted data from Raw to String 

Table 8. History Version |  Change  
---|---  
9.4.01 |  Introduced  
9.5.01, E101 |  Added support for HMAC SHA224, SHA256, SHA384, SHA512  

**Related Information**  

Protecting Your Data

Cryptography Support

Proc: Data Types

[$decode](decode.md "Decrypt or decode data, or verify a message by means of a digital signature.")

$procerrorcontext