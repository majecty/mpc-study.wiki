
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
2. SSH
3. Wireguard VPN
4. NordVPN
5. Tailscale

### reference

https://masteringethereum.xyz/chapter_4.html