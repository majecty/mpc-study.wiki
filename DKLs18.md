https://www.coinbase.com/blog/fast-secure-2-of-2-ecdsa-using-dkls18

- 지금까지 봤던 threadhold ecdsa는 다들 Addictive Homomorphic Encryptio(Paillier) 을 사용. DKLS는 Inverse Multiplication via OT 를 사용.
- Paillier 에 비해서 연산이 빠르고 대역폭을 많이 씀.

### ECDSA Recap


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