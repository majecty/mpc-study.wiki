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
- receiver: $x = 0 or x = 1$
- 결과:
    - 수신자는 $m_x$ 를 얻음.
    - 수신자는 $m_{1-x}$ 에 대해 ㅇ지 못함.
    - 송신자는 수신자가 $m_0$과 $m_1$ 중 무얼 선택했는지 알 수 없음.

### cOT(Correlated OT)

- $m_0$ 과 $m_1$의 차이가 글로벌하게 $\delta$ 로 정해짐.
- $m_x = m_0 + (x \cdot \delta)$ 
- 연산 최적화를 위한 제약사항

### cOT로 어떻게 곱셈을 하는가

![](https://images.ctfassets.net/sygt3q11s4a9/6W17Ja5iiJZ3iwC0tRjdp8/09c8074690e585a99f3260fea60e95c9/0_4WTkB9SHEuDg_aCM?fm=avif&w=1000&h=1000&q=65)


cOT(Correlated OT)에서 Receiver(Alice)가 선택 비트($c \in \{0, 1\}$)를 사용하여 Sender(Bob)가 보낸 두 메시지 중 하나만 정확히 복호화하고, 나머지 하나는 절대 알 수 없게 만드는 과정은 **수학적인 "키 교환" 트릭**에 있습니다.

단순한 `if` 문이 아니라, **"선택 비트 값에 따라 생성되는 암호화 키가 달라지는 원리"**입니다.

가장 직관적인 **Simplest OT** (Diffie-Hellman 기반) 프로토콜을 예로 들어, 비트 단위(수학적)로 어떻게 동작ㅍ하는지 단계별로 뜯어보겠습니다.

---

### 시나리오
*   **Sender (Bob):** 메시지 $m_0, m_1$ 두 개를 가지고 있음.
*   **Receiver (Alice):** 선택 비트 $c$ (0 또는 1)를 가지고 있음.
*   **공통 정보:** 타원곡선 생성자 $G$ (Generator).

---

### 동작 원리 (Step-by-Step)

#### 1. Bob의 자물쇠 준비 (공개키 생성)
Bob은 비밀값(개인키) $a$를 하나 뽑고, 대응하는 공개키 $A = aG$를 만들어 Alice에게 보냅니다.
*   Bob $\rightarrow$ Alice: $A$

#### 2. Alice의 "선택 비트" 반영 (키 조작)
이 부분이 핵심입니다. Alice는 비밀값 $b$를 하나 뽑습니다. 그리고 Bob에게 보낼 공개키 $B$를 계산하는데, 이때 **선택 비트 $c$가 수식에 개입**합니다.

Alice는 다음 수식으로 $B$를 계산합니다.
$$B = bG + c \cdot A$$

비트 $c$ 값에 따라 $B$가 어떻게 달라지는지 보세요:
*   **만약 $c = 0$ 이면:** $B = bG$ (그냥 평범한 공개키)
*   **만약 $c = 1$ 이면:** $B = bG + A$ (Bob의 키 $A$를 섞어버림)

Alice는 $B$를 Bob에게 보냅니다. Bob은 $b$와 $c$를 모르므로, $B$가 그냥 랜덤한 점인지 섞인 점인지 구별할 수 없습니다.

#### 3. Bob의 두 가지 키 생성 (Parallel Universes)
Bob은 받은 $B$를 가지고 **두 개의 암호화 키($k_0, k_1$)**를 만듭니다. 하나는 Alice가 $0$을 선택했을 때를 위한 키, 다른 하나는 $1$을 선택했을 때를 위한 키입니다.

*   $k_0$ 계산: $k_0 = Hash(a \cdot B)$
*   $k_1$ 계산: $k_1 = Hash(a \cdot (B - A))$

Bob은 이 두 키로 메시지를 각각 암호화해서 보냅니다.
*   $E_0 = Enc_{k_0}(m_0)$
*   $E_1 = Enc_{k_1}(m_1)$

#### 4. Alice의 복호화 (진실의 순간)
Alice는 자신의 비밀값 $b$를 이용해 복호화 키 $k_R$을 만듭니다.
$$k_R = Hash(b \cdot A)$$

이 키 $k_R$은 $c$값에 따라 $k_0$가 되기도 하고, $k_1$이 되기도 합니다. 수학적으로 확인해봅시다.

---

### [검증] 왜 하나만 열리는가?

Alice가 만든 키는 무조건 $k_R = Hash(b \cdot A) = Hash(b \cdot aG) = Hash(abG)$ 입니다.

**CASE 1: Alice가 $c=0$을 선택했을 때**
*   Alice가 보낸 $B$는 $bG$ 였습니다.
*   Bob이 만든 $k_0 = Hash(a \cdot B) = Hash(a \cdot bG) = Hash(abG)$
    *   $\rightarrow$ **Alice의 키와 일치! ($k_R == k_0$)** $\rightarrow m_0$ 복호화 가능.
*   Bob이 만든 $k_1 = Hash(a(B-A)) = Hash(a(bG-aG)) = Hash(abG - a^2G)$
    *   $\rightarrow$ Alice의 키와 다름. 완전 엉뚱한 값. $\rightarrow m_1$ 복호화 불가능.

**CASE 2: Alice가 $c=1$을 선택했을 때**
*   Alice가 보낸 $B$는 $bG + A$ 였습니다.
*   Bob이 만든 $k_0 = Hash(a \cdot B) = Hash(a(bG+A)) = Hash(abG + a^2G)$
    *   $\rightarrow$ Alice의 키와 다름. $\rightarrow m_0$ 복호화 불가능.
*   Bob이 만든 $k_1 = Hash(a(B-A)) = Hash(a(bG+A-A)) = Hash(a \cdot bG) = Hash(abG)$
    *   $\rightarrow$ **Alice의 키와 일치! ($k_R == k_1$)** $\rightarrow m_1$ 복호화 가능.

---

### 요약: 비트 레벨에서의 동작

1.  **선택 비트의 역할 ($c$):** 공개키 $B$를 만들 때, 상대방의 공개키 $A$를 더할지($c=1$) 말지($c=0$)를 결정하는 **스위치 역할**을 합니다.
2.  **키 생성의 분기:** Sender는 Receiver가 0을 골랐다고 가정하고 키 하나($k_0$), 1을 골랐다고 가정하고 키 하나($k_1$)를 만듭니다.
3.  **정합성:** 수학적 구조상 Receiver가 가진 비밀($b$)로는 오직 **자신이 선택한 비트에 해당하는 키 하나만** 복원할 수 있습니다.

### [심화] 실제 cOT (OT Extension) 에서는?
위 과정(Base OT)은 공개키 연산을 하므로 느립니다. 실제 라이브러리에서는 **OT Extension (IKNP 등)**을 쓰는데, 여기서는 공개키 대신 **XOR 연산**이 선택 비트 처리에 사용됩니다.

*   Receiver는 긴 랜덤 비트열 행렬을 만들고, **선택 비트가 1인 행에만 Sender의 비밀값(Seed)을 XOR**하여 돌려줍니다.
*   원리는 위와 똑같습니다. "선택 비트가 1이면 값을 변형시키고, 0이면 그대로 둔다"는 논리를 XOR로 매우 빠르게 수행하는 것입니다.