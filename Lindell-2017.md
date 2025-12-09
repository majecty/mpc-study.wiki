[Fast Secure Two-Party ECDSA Signing](https://eprint.iacr.org/2017/552.pdf)

https://www.youtube.com/watch?v=pwc_Ork-1aA

### 초록
- ECDSA는 schnorr에 비해서 TSS 만들기 어려움.
- 기존의 ZKP 기반의 방식에 비해 100배 수준(two orders of magnitude faster) 더 빠름
- 서명하는데 37ms 면 충분

### EC-Schnorr의 TSS 는 쉽다.

1. Choose a random
   $k \leftarrow \mathbb{Z}_q$
2. Compute
   $R = k \cdot G$
3. Compute
   $e = H(m \parallel R)$
4. Compute
   $s = k - x \cdot e \pmod{q}$
5. Output
   $(s, e)$

TSS 만드는 법:
1. $x = x_1 + x_2$
2. $k = k_1 + k_2$
3. $s_1 = k_1 - x_1 \cdot e$
4. $s_2 = k_2 - x_2 \cdot e$
5. $s = s_1 + s_2$

참고) 
> In the case of malicious adversaries, some zero knowledge proofs are needed to ensure that R is uniformly distributed, but these are highly efficient proofs of knowledge of discrete log

### ECDSA signing

1. Choose a random
   $k \leftarrow \mathbb{Z}_q$
2. Compute
   $R = k \cdot G$
3. Compute
   $r = r_x \bmod q$ where $R = (r_x, r_y)$
4. Compute
   $s = k^{-1} \cdot (H(m) + r \cdot x) \pmod{q}$
5. Output
   $(r, s)$

어려운 이유

1. $k = k_1 + k_2$
2. $k_1' + k_2' = k^{-1}$ 에서 $k_1'$, $k_2'$ 를 구하기 어려움

TSS 만드는 법

1. 키 생성: $x = x_1 \cdot x_2 \pmod{q}$ 디피 헬만 사욤.
    1. $P_1$의 $Enc_{pk}(x_1)$ 을 $P_2$에게 보냄.
2. $k = k_1 \cdot k_2 \pmod{q}$
3. Diffie Hellman 으로 $R = k_1 \cdot k_2 \cdot G$에 대해서 서로 정보 공유.
4. $P_2$가 $Enc_{pk}(k_2^{-1} \cdot H(m) + k_2^{-1} \cdot r \cdot x_2 \cdot x_1)$ 계산
5. $P_1$이 $k_2^{-1} \cdot H(m) + k_2^{-1} \cdot r \cdot x_2 \cdot x_1$를 얻어서 여기에 $k_1^{-1}$ 을 곱하면 $s$가 나옴
