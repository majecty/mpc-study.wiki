## FROST (Flexible Round-Optimized Schnorr Threshold)

- 고전 Schnorr TSS의 장점을 유지하면서, **binding factor와 2개의 nonce**를 도입한 방식
- Keygen 과정은 동일함 (공개키 $PK = sG$, 참여자의 share $sk_i = f(i)$ )

### Signing Round 1: nonce commitment 수집

FROST에서는 세션마다 각 참여자가 **2개의 nonce**를 만든다:
- hiding nonce $d_i$, commitment $D_i = d_i G$
- binding nonce $e_i$, commitment $E_i = e_i G$

그리고 세션마다 참여자별 **binding factor** $\rho_i$를 계산해서, \
$r_i := d_i + \rho_i e_i$로 "세션에 묶인" nonce를 만든다.

$\rho_i$ 계산 방법:
1. 코디네이터가 $\text{commitments} = [(i, D_i, E_i), ...]$를 구성하고 참여자에게 전달
2. 공통 prefix 계산: $\text{prefix} = PK ∥ H(msg) ∥ H(commitments)$ (세션 바인딩 목적)
3. 각 참여자 $i$가 $\rho_i$ 계산하여 코디네이터에게 전달: $\rho_i = H(\text{prefix} ∥ i)$

코디네이터는
- $R_i := D_i + \rho_i E_i$로 commitment share 계산
- $R = \sum_{i\in S} R_i$로 그룹 커밋먼트 계산 (즉, $R = rG, r=\sum_{i\in S} d_i + \rho_i e_i$)

### Signing Round 2: partial signature 생성/집계

1. 코디네이터는 챌린지 $c = H(R ∥ PK ∥ m)$를 계산하고 이를 서명자들에게 전달(혹은 서명자들도 동일하게 계산).
2. 각 signer $i$는 subset $S$ (서명 참여자) 기준 Lagrange 계수 $\lambda_i$를 계산 후: $z_i = d_i + \rho_i e_i + c \cdot \lambda_i \cdot sk_i \pmod q$
3. 코디네이터는: $z = \sum_{i\in S} z_i$

최종 서명: $\sigma = (R, z)$

검증은 일반 Schnorr와 동일하게 $zG = R + cPK$.

### Signature share 검증과 Identifiable Abort

코디네이터는 개별 share를 다음으로 검증할 수 있다:
- $z_i G \stackrel{?}{=} (D_i + \rho_i E_i) + (c\lambda_i)PK_i$

만약 검증이 실패하면 해당 참여자는 invalid signature를 제공한 것

고전 Schnorr TSS와는 다르게 우변이 세션에 강하게 binding되어 있으므로 엄밀한 검증이 가능함. 즉, 여러 세션 간에 nonce 커밋을 돌려쓰면서 "검증은 됐는데 서명이 잘못되는" 사례들이 일어나는걸 방지함