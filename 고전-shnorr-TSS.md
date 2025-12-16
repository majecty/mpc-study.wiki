## 배경 1: Schnorr 서명 (기준식)

Prime-order 그룹 (order $q$), generator $G$.
- 개인키: $sk \in \mathbb{Z}_q$
- 공개키: $PK = sk \cdot G$

서명 (R, z)
1. 랜덤 nonce $r \leftarrow \mathbb{Z}_q$
2. $R = rG$
3. 챌린지 $c = H(R ∥ PK ∥ m)$
4. $z = r + c\cdot sk \pmod q$

검증은:
$zG \stackrel{?}{=} R + c\cdot PK$

## 배경 2: Shamir Secret Sharing (t-of-n)

threshold $t$, 참가자 $n$. 비밀 $s$를 $t-1$차 다항식 $f(x)$로 공유:
- $f(0) = s$
- 각 참가자 $i$의 share: $sk_i = f(i)$

$t$명 이상 모이면 Lagrange interpolation으로 $f(0)$ 복원 가능.

구체적인 복원 방법 (어려우면 스킵)
> Lagrange 계수 $\lambda_i$ (subset S에서의 0점 복원 계수)
>
> 서명에 실제로 참여하는 식별자 리스트 $L = [x_1,\dots,x_k]$ (각 $x_j \neq 0$)에 대해,
> - $\text{numerator} = \prod_{x_j \in L, j\neq i} x_j$
> - $\text{denominator} = \prod_{x_j \in L, j\neq i} (x_j - x_i)$
> - $\lambda_i = \text{numerator} / \text{denominator}$
> - $s = f(0) = \sum_{i \in S} \lambda_i \cdot sk_i \pmod q$

## 고전 Threshold Schnorr

### KeyGen

- Shamir secret sharing으로 그룹 공개키 $PK = sG$와 각 참여자의 share $sk_i = f(i)$를 생성
- Trusted dealer 사용하거나 DKG(Distributed Key Generation) 사용

### Signing Round 1: nonce commitment 수집

각 참여자 $i \in S$:
1. 랜덤 $r_i \leftarrow \mathbb{Z}_q$
2. $R_i = r_i G$ 를 코디네이터(집계자)에게 전송

코디네이터는 $R = \sum_{i\in S} R_i$로 그룹 커밋먼트 계산 (즉, $R = rG, r=\sum r_i$).

### Signing Round 2: partial signature 생성/집계

1. 코디네이터는 챌린지 $c = H(R ∥ PK ∥ m)$를 계산하고 이를 서명자들에게 전달(혹은 서명자들도 동일하게 계산).
2. 각 signer $i$는 subset $S$ (서명 참여자) 기준 Lagrange 계수 $\lambda_i$를 계산 후: $z_i = r_i + c \cdot \lambda_i \cdot sk_i \pmod q$
3. 코디네이터는: $z = \sum_{i\in S} z_i$

최종 서명: $\sigma = (R, z)$

검증은 일반 Schnorr와 동일하게 $zG = R + cPK$.

성립하는 이유: $z = \sum r_i + c\sum \lambda_i sk_i = r + c\cdot f(0) = r + c\cdot s$

### 고전 방식의 문제점

1. nonce 관리가 힘들다.
    - 참여자가 $r_i$를 재사용하면 $sk_i$ 유출로 이어질 수 있다.
    - 동시성 문제나 코디네이터의 메시지 전달 문제 등으로 nonce가 의도치 않게 재사용되는 상황이 생길 수 있다.
2. "세션 바인딩"이 약하다.
    - Round 1에서 모아둔 $R_i$를 다른 signing 세션에 사용할 수 있다.
3. 누군가 잘못된 $z_i$를 보내면 서명이 실패하는데, 누구인지 식별하려면 별도의 검증 절차가 필요하다.