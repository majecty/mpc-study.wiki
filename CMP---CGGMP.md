# 목표(threshold ECDSA가 해결하고자 하는 내용)

$r = (kG)_x$
$s = k^-1(z + rd) mod n$

연산을 수행이 가능하도록 하되, 참여자에 의해 $k$와 $d$가 복원되지 않도록 하는 것

# CMP

## Key Generation

- 각 party $P_i$는 local secret $x_i$ 생성. 전체 secret $x = \Sigma x_i$
- 각 party $P_i$는 $X_i = g^x_i$ 공개(단 공개 시 commit & decommit 기반 sequential fashion으로 공개)
- 각 party는 Schnorr NZIK of $x_i$를 공개(이 공개키는 corruption이 아닌 내 연산의 결과물임의 증명)

## Auxiliary Info & Key-Refresh



## Pre-Signing

- 연산의 결과 각 party $P_i$는 $(k_i, \chi_i, R)$를 알게 된다.

### Terms

- Commitment scheme = (Sender, Receiver, Message)
  - Commit a chosen message(the commitment). Cannot be extracted at that time(hiding property). The commitment cannot be changed, must be the only one that the sender can compute and that validates during the reveal phase (binding property)

## Signing

- $m = H(msg)$
- $ρ = R_x$
- $σ_i = k_i * m + ρ * χ_i (mod\ q)$
- $s = \Sigma_i σ_i (mod\ q) = \Sigma_i(k_i m  + ρ \chi_i) = \Sigma_i k_i m + ρ \Sigma kx$ 

이 때 최종 서명은 $(ρ, s)$