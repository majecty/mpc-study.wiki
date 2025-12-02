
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


### reference

https://masteringethereum.xyz/chapter_4.html