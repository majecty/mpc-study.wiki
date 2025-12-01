
# Symmetric / Asymmetric

![alt](https://media.geeksforgeeks.org/wp-content/uploads/20250203184531397403/symmetric-and-asymmetric-key-1-2.webp)

## Symmetric key encryption

- AES / DES
- 비밀번호로 암호화 / 복호화할 때 사용

![](https://intezer.com/wp-content/uploads/2025/03/A-simulation-of-a-rolling-XOR-encryption.gif)


## Asymmetric key encryption

- private key / public key 가 나뉨
- 공개키로 암호화한 걸 비밀키로 복호화 가능
- 비밀키로 만든 서명을 공개키로 검증 가능

https에서 사용하는 TLS.
웹서버로부터 인증서를 받음.
클라이언트에서 인증서로 패킷 암호화
웹서버가 비밀키로 복호화.
(처음에만 이렇게 암호화하고 이후에는 symmetric key 암호화 사용)



