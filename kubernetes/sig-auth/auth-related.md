// sig-auth related
## Authorization

### ABAC mode

ABAC(Attribute-based access controll)


### RBAC mode

RBAC(Role-based access controll)



### CA

CA (certificate/certification authority), an entity that issues digital certificates.



### X.509


### key and certificates

public key
private key

SSL (Secure Sockets Layer)

TLS (Transport Layer Security)

HTTPS (HTTP + TLS)


Encrypt
- 对称加密  
加密和解密使用同一个密码
  - AES
  - 3DES

- 非对称加密  
公钥、私钥，用其中一个加密的数据只能用另一个密码解开。一般用于数字签名和密码的交换。
  - RSA
  - DSA
  - ECC

- 摘要算法  
输出长度固定，用于数据校验，验证数据的完整性、正确性。
  - CRC
  - MD5
  - SHA1
  - SHA256

- 数字签名  
非对称加密算法+摘要算法，防止他人篡改数据。
