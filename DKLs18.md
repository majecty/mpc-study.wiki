- https://eprint.iacr.org/2018/499
- https://www.coinbase.com/blog/fast-secure-2-of-2-ecdsa-using-dkls18
- https://dkls.info/
- https://www.youtube.com/watch?t=2160&v=-d0Ny7NAG-w&feature=youtu.be

- 지금까지 봤던 threadhold ecdsa(Lindell 17, GG18)는 다들 Addictive Homomorphic Encryptio(Paillier) 을 사용. DKLS는 Inverse Multiplication via OT 를 사용.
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

### 쓸 수 있는 도구

$\alpha_1$과 $\alpha_2$를 알고 있을 때, 랜덤한 $\beta_1$과 $\beta_2$를 구할 수 있다.

$\alpha_1 \cdot \alpha_2 = \beta_1 + \beta_2$ 

### 핵심 아이디어

- $k = k_1 \cdot k_2$
- $x = x_1 \cdot x_2$
- $s = k^{-1} \cdot (H(m) + r \cdot x) \pmod{q}$
- $s = H(m) \cdot (\frac{1}{k_1} \cdot \frac{1}{k_2}) + r \cdot (\frac{x_1}{k_1} \cdot \frac{x_2}{k_2})) \pmod{q}$