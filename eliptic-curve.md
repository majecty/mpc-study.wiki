### 받았던 질문

1. (P + Q) + R = P + (Q + R) 인가.
  -> 찾아보면 그렇다고 나오네요. 하지만 쉬운 증명은 못찾았어요. https://arxiv.org/html/2401.02346v2
2. $k \cdot G$ 에서 k가 자연수가 아닐 수 있는가.
  -> crypto 에서 쓰는 elliptic curve는 전부 유한한 정수들 집합 안에서만 정의하네요. 그 이유는 찾아봤는데 쉬운 설명을 찾지 못했어요.
3. 그래프에서 HKDF 가 뭐하는 건가.
  -> `The shared secret is uniformly distributed on a subset of [ 0 , p ) {\displaystyle [0,p)} of size ( n + 1 ) / 2 {\displaystyle (n+1)/2}. For this reason, the secret should not be used directly as a symmetric key, but it can be used as entropy for a key derivation function. ` 바로 키를 쓰면 안되어서 kdf 를 사용.
4. interactive하다는 것의 의미? 왜 interactive한가.


### Elliptic Curve

$y^2 = x^3 + ax + b$ 형태의 그래프

![](https://masteringethereum.xyz/images/ch4/maet_0401.png)


### 주요 특징

- 점들 사이의 덧셈을 정의할 수 있음.
- 숫자 하나와 점의 곱셈을 정의할 수 있음.
- 점 X = 17 * Y 일 때 X / Y == 17 을 계산하는 게 불가능

### 덧셈의 정의

![](https://masteringethereum.xyz/images/ch4/maet_0403.png)

- P1 + P2 = P3

![](https://masteringethereum.xyz/images/ch4/maet_0404.png)

곱셈은 어떻게 하느냐
-> 17 * P = 16 * P + P

### private key / public key

- public key 는 점
- private key 는 상수 숫자
- 특별한 Generation point 점을 기준으로 G * private key = public key


### Ethereum의 public key


```
04 + x-coordinate (32 bytes / 64 hex) + y-coordinate (32 bytes / 64 hex)
```

### 알면 좋은 것: ECDH(Elliptic Curve Diffie-Hellman 키교환)

인터넷으로 연결된 Alice와 Bob이 서로 통신에 사용할 대칭키를 생성하는 방법.

1. Alice와 Bob이 서로 키생성
    1. Alice의 비밀키: $a$
    2. Alice의 공개키: $A = a \cdot G$
    3. Bob의 비밀키: $b$
    4. Bob의 공개키: $B = b \cdot G$
2. Bob과 Alice가 서로 공개키를 교환(도청 당해도 됨)
3. 공유 비밀 계산
    1. Alice는 이렇게 계산 $S = a \cdot B = a \cdot b \cdot G$
    2. Bob은 이렇게 계산 $S = b \cdot A = b \cdot a \cdot G$

### ECDH 쓰는 곳

1. HTTPS
    >    -  If the negotiated key exchange algorithm is one of (RSA, DHE_RSA,
      DH_RSA, RSA_PSK, ECDH_RSA, ECDHE_RSA), ...    
    https://datatracker.ietf.org/doc/html/rfc5246#section-7.4.1.4.1
2. SSH
    > Secure Shell (SSH) [[RFC4251](https://datatracker.ietf.org/doc/html/rfc4251)] is a secure remote login protocol. The key exchange protocol described in [[RFC4253](https://datatracker.ietf.org/doc/html/rfc4253)] supports an extensible set of methods. [[RFC5656](https://datatracker.ietf.org/doc/html/rfc5656)] defines how elliptic curves are integrated into this extensible SSH framework, and this document reuses the Elliptic Curve Diffie-Hellman (ECDH) key exchange protocol messages defined in Section [7.1](https://www.rfc-editor.org/rfc/rfc5656#section-7.1) ([ECDH Message Numbers](https://www.rfc-editor.org/rfc/rfc5656#section-7.1)) of [[RFC5656](https://datatracker.ietf.org/doc/html/rfc5656)].
    https://datatracker.ietf.org/doc/html/rfc8731
3. Wireguard VPN
    > WireGuard rests upon peers exchanging static public keys with each other a priori, as their static identities. The
secrecy of all data sent relies on the security of the Curve25519 ECDH function
    https://www.wireguard.com/papers/wireguard.pdf
4. Tailscale

### TLS 

[![](https://mermaid.ink/img/pako:eNplU12L00AU_SuXeUqgrelHuts8FNb1TRCxD4rkJW2mbdgmqdNErKVQNSvr2oWC3TWrDay4-KSwHy10wV_UTP6Dk6RJ6foQMnfmnHPPuZMMUMNUMZJQD7-ysdHAjzSlRRRdNgC6CrG0htZVDAv2OxpmL6UHex2tgYEL3s197y_15vRsGRwv-fuEGiavMQkJD806cNSZ-TcOQ4W4J6aFwQyPY5QEeR5ixOpqBM9qe7C6XayuZg_YQ71l8P4S6PgE6AePOtfA-e7EP54CO6G_2M4M_Ns5nV1EHmLFbLUaO5bWumvBUImj7pEEL3KiUNlI8KkvorXaFphNSAQKPNwLu918dTNiK6a6oIfuOmHM3XKxZKesPVfr6zq2iNaAA9zn00yRqYJYztY1i9-SSGY0SDWG7KJIv2th9blmtbkY8NSus5t5zDTTKB3cjJIkCsVkymGAdLT-j3CAi8BdBudTyFY3XiH4duJ_8eJI_w_23PF_jjl6Oo2p_mQG9NrxnQnQy5F_56wR_PaVx_RM4okNNfjuQPBxQT9fUG-06R75Go_o3R9IewSnLv36G-iRG5x9kg2UQS2iqUiyiI0zSMdEV8ISDcKeMrLaWMcykthSVciBjGRjyDjsA31pmnpCI6bdaiOpqXR6rLK7qmIlv0EKwYaKyb5pGxaSxEgBSQP0hhX5XFkQKyVR3N3Ji7uFDOojaYdtikKxIpQL4jCD3kbN8jmBoYRSpSSUSkWxKJSH_wCPvY6T?type=png)](https://mermaid.live/edit#pako:eNplU12L00AU_SuXeUqgrelHuts8FNb1TRCxD4rkJW2mbdgmqdNErKVQNSvr2oWC3TWrDay4-KSwHy10wV_UTP6Dk6RJ6foQMnfmnHPPuZMMUMNUMZJQD7-ysdHAjzSlRRRdNgC6CrG0htZVDAv2OxpmL6UHex2tgYEL3s197y_15vRsGRwv-fuEGiavMQkJD806cNSZ-TcOQ4W4J6aFwQyPY5QEeR5ixOpqBM9qe7C6XayuZg_YQ71l8P4S6PgE6AePOtfA-e7EP54CO6G_2M4M_Ns5nV1EHmLFbLUaO5bWumvBUImj7pEEL3KiUNlI8KkvorXaFphNSAQKPNwLu918dTNiK6a6oIfuOmHM3XKxZKesPVfr6zq2iNaAA9zn00yRqYJYztY1i9-SSGY0SDWG7KJIv2th9blmtbkY8NSus5t5zDTTKB3cjJIkCsVkymGAdLT-j3CAi8BdBudTyFY3XiH4duJ_8eJI_w_23PF_jjl6Oo2p_mQG9NrxnQnQy5F_56wR_PaVx_RM4okNNfjuQPBxQT9fUG-06R75Go_o3R9IewSnLv36G-iRG5x9kg2UQS2iqUiyiI0zSMdEV8ISDcKeMrLaWMcykthSVciBjGRjyDjsA31pmnpCI6bdaiOpqXR6rLK7qmIlv0EKwYaKyb5pGxaSxEgBSQP0hhX5XFkQKyVR3N3Ji7uFDOojaYdtikKxIpQL4jCD3kbN8jmBoYRSpSSUSkWxKJSH_wCPvY6T)

- 이전에 설명한 방법(RSA 키교환) [레퍼런스 링크](https://datatracker.ietf.org/doc/html/rfc5246?utm_source=chatgpt.com#section-8.1.1)
  - client가 랜덤한 암호키 생성
  - client가 server의 공개키로 암호화하여 서버에 전송
  - server가 비밀키로 복호화한 뒤 client가 준 키를 암호화에 사용

[![](https://mermaid.ink/img/pako:eNqNU8Fq20AQ_ZVlTzFVgxRFjq1DLrKDS0gv7imIwMbaSEutlbuSSlJjcIPSUw-lJMQlNrRQWlpaEGkKDvRrerRW_9CVZDWNMaYnzbyZ9-bNSOrDjmdhqEMfPwsx7eAGQTZDrkkB6CEWkA7pIRoAo0uweCB_Hi3W25g9xyyrF5FJs46i9-H2dgHqc6CFu10PrPHPQ371BjQNQwIG6TmC3w5JgP1Kxi0ogltw9DmQc1fUd_FJ87jjIGrjtabRaDXB7MfPWTxOTz9K85Y2sSkKQobzOY-9AANGbCcA3hEoxXg0Tq6jOy54kENfz_hEoNdD_mmSXoz45Tew9-jJHkjiL2KblUv_ayx9eZNMfoEFf5WCnxvysmuWZuyDQ3GtBUeV5MM4y_j4fXIbJfFQJBE_je9LlB7sAwTKsf8hsXSPHUKJ72Ar8zLlZ6PsLLNpnMSj5S9sZf-yTaVy0j1Pv1-9Ba3dxk4e3Cnl2eQmvYpA8nrIb78DfnGejqbpu3OTQgnajFhQD1iIJehi5qIshf1srgkDB7vYhLoILcSemtCkA8ERn_K-57kljXmh7UD9CHV9kYU9CwXl__EXZZhamBleSAOoK2quAfU-PIa6pqxXZa2-qWm1LUWrbUjwBOpbAtRktS5XN7SBBF_k45R1WXTJm7W6qiqaWq1WB38AAPOBOQ?type=png)](https://mermaid.live/edit#pako:eNqNU8Fq20AQ_ZVlTzFVgxRFjq1DLrKDS0gv7imIwMbaSEutlbuSSlJjcIPSUw-lJMQlNrRQWlpaEGkKDvRrerRW_9CVZDWNMaYnzbyZ9-bNSOrDjmdhqEMfPwsx7eAGQTZDrkkB6CEWkA7pIRoAo0uweCB_Hi3W25g9xyyrF5FJs46i9-H2dgHqc6CFu10PrPHPQ371BjQNQwIG6TmC3w5JgP1Kxi0ogltw9DmQc1fUd_FJ87jjIGrjtabRaDXB7MfPWTxOTz9K85Y2sSkKQobzOY-9AANGbCcA3hEoxXg0Tq6jOy54kENfz_hEoNdD_mmSXoz45Tew9-jJHkjiL2KblUv_ayx9eZNMfoEFf5WCnxvysmuWZuyDQ3GtBUeV5MM4y_j4fXIbJfFQJBE_je9LlB7sAwTKsf8hsXSPHUKJ72Ar8zLlZ6PsLLNpnMSj5S9sZf-yTaVy0j1Pv1-9Ba3dxk4e3Cnl2eQmvYpA8nrIb78DfnGejqbpu3OTQgnajFhQD1iIJehi5qIshf1srgkDB7vYhLoILcSemtCkA8ERn_K-57kljXmh7UD9CHV9kYU9CwXl__EXZZhamBleSAOoK2quAfU-PIa6pqxXZa2-qWm1LUWrbUjwBOpbAtRktS5XN7SBBF_k45R1WXTJm7W6qiqaWq1WB38AAPOBOQ)

- diffie hellman 사용한 방법(ECDHE) [레퍼런스 링크](https://datatracker.ietf.org/doc/html/rfc5246?utm_source=chatgpt.com#section-8.1.2)
  - client가 서버에 키 교환 요청
  - server가 자신의 통신용 공개키 생성후 client에 전달(메시지에 대한 서명도 사용)
  - client가 서버의 서명 검증후 자신의 통신용 공개키 전달
  - client / server 가 각자 자신의 통신용 비밀키와 전달받은 공개키를 곱해서 통신용 키 생성

- ECDHE 가 더 좋은 점
  - RSA 키교환은 추후에 서버의 개인키가 탈취당하면 과거의 모든 통신 내역이 복호화 가능
  - ECDHE는 통신마다 매번 새로운 통신용 키를 만들기 때문에 과거의 통신 내역이 복호화되지 않음.

- ECDHE 다음은? 양자컴퓨터가 계산하기 어려운 방법 고민 중이라고 함(lattice?)


### reference

https://masteringethereum.xyz/chapter_4.html