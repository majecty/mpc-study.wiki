# 타원곡선

3가지가 주어짐
- 타원곡선 수식
- $G$: 기준점(generator)
- $n$: 점 $G$의 순환 길이 ($(n+1)G = G$) (안전한 타원곡선에서는 $n$이 소수)

키 생성
- 비밀키: $d \in [1, n-1]$
- 공개키: $Q = dG$

이때 공개키 $Q$만으로는 절대 비밀키 $d$를 유추할 수 없음 (이산로그 문제)

# ECDSA 서명

> Elliptic Curve Digital Signature Algorithm

## 메시지 $m$ 서명

1. 임의의 nonce $r$ 생성
    - $r \in [1, n-1]$
2. 점 $R$ 계산
    - $R = rG$
3. $R$의 x좌표로 $s_1$ 정의
    - $s_1 = R_x \mod{n}$
4. 메시지 해시 $z$ 계산
    - $z = H(m)$
5. 최종 $s_2$ 계산
    - $s_2 = r^{-1}(z+d \cdot s_1) \mod{n}$

→ ECDSA 서명: $(s_1, s_2)$

## 서명 검증

$z = H(m)$ \
$u_1 = zs_2^{-1} \mod{n}$ \
$u_2 = s_1s_2^{-1} \mod{n}$ \
$X = u_1G + u_2Q$

만약 서명이 맞다면,

$X = zs_2^{-1}G + s_1s_2^{-1}Q = zs_2^{-1}G + s_1s_2^{-1}dG = s_2^{-1}(z + s_1 \cdot d)G = rG = R$

따라서, $X$의 x좌표가 mod n으로 $s_1$인지 확인하여 서명 검증

## nonce 충돌 문제

만약 두 메시지 $m_1, m_2$를 같은 nonce $r$로 서명하면,

1. $R$의 x좌표인 $s_1$은 동일
2. 메시지 해시 $z_1, z_2$에 대한 $s_2$ 값
    - $s_{2,1} = r^{-1}(z_1 + d s_1)$
    - $s_{2,2} = r^{-1}(z_2 + d s_1)$
3. 두 식의 차 계산
    - $s_{2,1} - s_{2,2} = r^{-1}(z_1 - z_2)$
4. $r$ 계산
    - $r = (z_1 - z_2)(s_{2,1} - s_{2,2})^{-1} \mod n$
5. $d$ 계산
    - $d = (s_{2,1} r - z_1)s_1^{-1} \mod n$

## 자주 사용하는 곡선

secp256k1

The elliptic curve domain parameters over F<sub>p</sub> associated with a Koblitz curve secp256k1 are specified
by the sextuple T = (p,a,b,G,n,h) where the finite field F<sub>p</sub> is defined by:
- p = FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFE FFFFFC2F
- = 2<sup>256</sup> - 2<sup>32</sup> - 2<sup>9</sup> - 2<sup>8</sup> - 2<sup>7</sup> - 2<sup>6</sup> - 2<sup>4</sup> - 1

The curve E: y<sup>2</sup> = x<sup>3</sup>+ax+b over F<sub>p</sub> is defined by:
- a = 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
- b = 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000007

The base point G in compressed form is:
- G = 02 79BE667E F9DCBBAC 55A06295 CE870B07 029BFCDB 2DCE28D9 59F2815B 16F81798
and in uncompressed form is:
- G = 04 79BE667E F9DCBBAC 55A06295 CE870B07 029BFCDB 2DCE28D9 59F2815B 16F81798 483ADA77 26A3C465 5DA4FBFC 0E1108A8 FD17B448 A6855419 9C47D08F FB10D4B8
Finally the order n of G and the cofactor are:
- n = FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFE BAAEDCE6 AF48A03B BFD25E8C D0364141
- h = 01


# EdDSA 서명

> Edwards-curve Digital Signature Algorithm

## 준비 단계

1. 비밀키를 해시한 64비트를 둘로 나누어 준비
    - $H(d)_{high}$: 상위 32비트
    - $H(d)_{low}$: 하위 32비트
2. 공개키 생성
    - $H(d)_{low}$의 하위 3비트를 000, 상위 2비트를 01로 바꾸어 **private scalar** $a$ 생성
    - $A = aG$를 공개키로 사용

## 메시지 $m$ 서명

1. **Deterministic** nonce $r$ 생성
    - $r = H( H(d)_{high} ∥ m ) \mod n$
    - **nonce 충돌 문제 방지**
2. 점 $R$ 계산
    - $R = rG$
3. Challenge 값 $k$ 계산
    - $k = H(R ∥ A ∥ m) \mod n$
5. 최종 $s$ 계산
    - $s = r + ka \mod n$

→ EdDSA 서명: $(R, s)$

## 서명 검증

$k = H(R ∥ A ∥ m)$

만약 서명이 맞다면,

$sG = (r + ka)G = rG + kaG = R + kA$

따라서, $sG$가 $R+kA$와 일치하는지를 확인하여 서명 검증

## EdDSA의 특징

- 사용 가능한 타원곡선의 종류를 명시하고 있음 (Edwards 곡선)
- 가장 많이 사용되는 알고리즘이 Ed25519
    - Ed: Edwards curve
    - 25519: 사용한 곡선의 순환 길이가 $2^{255} - 19$
- Edwards 곡선은 점 덧셈 연산이 더 단순

**결론: EdDSA가 더 빠르고 안전하고 구현 실수 가능성이 적다.**