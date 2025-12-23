https://songohan.org/article/273208ba-59a0-4f1e-ac7c-b225bb72084a
https://eprint.iacr.org/2020/492.pdf

# 목표(threshold ECDSA가 해결하고자 하는 내용)

$r = (kG)_x$
$s = k^{-1}(z + rd) (mod\ n)$

연산을 수행이 가능하도록 하되, 참여자에 의해 $k$와 $d$가 복원되지 않도록 하는 것

# CMP

## Key Generation

- 각 party $P_i$는 local secret $x_i$ 생성. 전체 secret $x = \Sigma x_i$
- 각 party $P_i$는 $X_i = g^x_i$ 공개(단 공개 시 commit & decommit 기반 sequential fashion으로 공개)
- 각 party는 Schnorr NZIK of $x_i$를 공개(이 공개키는 corruption이 아닌 내 연산의 결과물임의 증명)

## Key-Refresh

- $x_i$의 값들만 업데이트하고, $x$는 갱신되지 않도록 refresh가 가능하다.

## Pre-Signing

- 각 party $P_i$는 $G_i = enc_i(\gamma_i)$와 $K_i = enc_i(k_i)$를 broadcast.
- 그 이후의 연산
	- https://songohan.org/article/273208ba-59a0-4f1e-ac7c-b225bb72084a
- 연산의 결과 각 party $P_i$는 $(k_i, \chi_i, R)$를 알게 된다($\chi_i$는 $kx$의 secret sharing)
	- $\Sigma_i \chi_i = kx$

## Signing

- $m = H(msg)$
- $ρ = R_x$
- $σ_i = k_i m + ρ χ_i (mod\ q)$
- $s = \Sigma_i σ_i (mod\ q) = \Sigma_i(k_i m  + ρ \chi_i) = k m + ρkx$

- https://songohan.org/article/273208ba-59a0-4f1e-ac7c-b225bb72084a

이 때 최종 서명은 $(ρ, s)$