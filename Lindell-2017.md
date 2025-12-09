[Fast Secure Two-Party ECDSA Signing](https://eprint.iacr.org/2017/552.pdf)

https://www.youtube.com/watch?v=pwc_Ork-1aA

### 초록
- ECDSA는 schnorr에 비해서 TSS 만들기 어려움.
- 기존의 ZKP 기반의 방식에 비해 100배 수준(two orders of magnitude faster) 더 빠름
- 서명하는데 37ms 면 충분

### EC-Schnorr의 TSS 는 쉽다.

### EC-Schnorr Signing

1. Choose a random
   $k \leftarrow \mathbb{Z}_q $
2. Compute
   $R = k \cdot G$
3. Compute
   $e = H(m \parallel R)$
4. Compute
   $ s = k - x \cdot e \pmod{q} $
5. Output
   $ (s, e) $
