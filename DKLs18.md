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
- $s = H(m) \cdot (\frac{1}{k_1} \cdot \frac{1}{k_2}) + r \cdot (\frac{x_1}{k_1} \cdot \frac{x_2}{k_2}) \pmod{q}$


### Oblivious Transfer(OT)

OT를 구현하는 다양한 방법이 있음.

- Sender: $m_0$, $m_1$ 가지고 있음.
- receiver: $x = 0 \quad or \quad x = 1$
- 결과:
    - 수신자는 $m_x$ 를 얻음.
    - 수신자는 $m_{1-x}$ 에 대해 알지 못함.
    - 송신자는 수신자가 $m_0$과 $m_1$ 중 무얼 선택했는지 알 수 없음.

### cOT(Correlated OT)

- $m_0$ 과 $m_1$의 차이를 $\delta$ 로 정해서 하는 OT.
- $m_x = m_0 + (x \cdot \delta)$ 

요걸 살짝 변형

- $P_1$이 random r을 생성
- $P_1$이 $m_0 = r$, $m_1 = r + \delta$ 생성
- $P_2$가 $m_x$를 고름
- $\beta_1 = -r$
- $\beta_2 = m_x$
- $\beta_1 + \beta_2 = 0  \quad or \quad \delta$
- 목적: $P_1$은 랜덤한 $\beta_1$을 가지고 $P_2$는 랜덤한 $\beta_2$를 가진다.
- $\beta_1$과 $\beta$를 더하면 $P_1$이 알던 $\delta$가 나오거나 0이 나오게 한다.

### cOT로 어떻게 곱셈을 하는가

![](https://images.ctfassets.net/sygt3q11s4a9/6W17Ja5iiJZ3iwC0tRjdp8/09c8074690e585a99f3260fea60e95c9/0_4WTkB9SHEuDg_aCM?fm=avif&w=1000&h=1000&q=65)

- bit 수 만큼의 cOT를 진행.
- $\beta_A0 + \beta_{B0} = i_A \cdot i_{B0}$ 
- $\beta_A1 + \beta_{B1} = (i_A \cdot 2) \cdot i_{B1}$ 
- 모든 $\beta_A$와 모든 $\beta_B$를 더하면 $i_A \cdot i_B$

### 중간 상황 정리.

1. 임의의 비밀정보의 곱셈을 둘이서 안전하게 할 수 있으면 ECDSA TSS 가능
2. 임의의 비밀정보 곱셈을 하려면 cOT를 할 수 있어야함.
3. cOT 예시를 하나 이해해보자.


### elliptic curve 키 기반의 OT 예시

1. Alice가 $a_0$, $a_1$을 생성
    - $A_0 = a_0 \cdot G$
    - $A_1 = a_1 \cdot G$
2. Bob이 랜덤으로 $b$, $c$ 생성. Alice에게 $B$ 전달.
    - b는 임의의 상수.
    - c는 0 혹은 1.
    - $B = b \cdot G + c \cdot A$
3. Alice는 $k_0$ 와 $k_1$ 계산.
    - $k_0 = H(aB)$ 
    - $k_1 = H(a(B-A))$
4. Bob은 $k_R = H(bA)$ 계산
5. Alice는 $E_0$과 $E_1$를 생성하여 Bob에게 전달.
    - $E_0 = Enc_{k_0}(M_0)$
    - $E_1 = Enc_{k_1}(M_1)$
7. Bob은 $M_c$를 복호화
    - $M_c = Dec_{k_R}(E_c)$
8. 정리:
    - Alice는 $M_0$과 $M_1$을 생성.
    - Bob은 그 중 $M_c$하나만 알게됨.
    - Alice는 둘 중 Bob이 뭘 가졌는지는 모름.

