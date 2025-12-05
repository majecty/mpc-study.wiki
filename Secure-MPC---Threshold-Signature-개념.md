Desmedt, Y. (1987, August). Society and group oriented cryptography: A new concept. In conference on the theory and application of cryptographic techniques (pp. 120-127). Berlin, Heidelberg: Springer Berlin Heidelberg.

https://medium.com/@palindrom615/society-and-group-oriented-cryptography-a-new-concept-62aa3ac249d8

- **문제의식**  
  - 기존 암호는 “개인 ↔ 개인” 통신만 가정.  
  - 현실에는 “여러 사람이 동시에 송신자이자 수신자”인 **그룹 통신**이 많음.  
  - 그룹 내에서 **어느 한 사람이 정보 접근을 독점하거나 차단하지 못하게** 하는 구조가 필요.

- **비익명 그룹(멤버가 누군지 아는 경우)**  
  - 단순히 “다 볼 수 있다”가 아니라 상황에 따라:
    - 모두가 동시에 동의해야만 접근 (동시 협력)
    - 각자 바로 읽을 수 있는 긴급 접근
    - 상사 → 부하 순서로 읽는 계층적 접근  
  - 어떤 구성원도:
    - 메시지를 먼저 보고 파괴하거나,
    - 다른 사람에게 다른 메시지를 보내는 식으로 **책임을 회피/조작할 수 없어야** 함.  
  - 예시 프로토콜:  
    - 브리짓이 메시지를 지수 \(x = x_1 || x_2\) 로 암호화하고,  
    - \(x_1, x_2\) 를 각각 앨리스/밥의 공개키로 암호화 + 무결성 서명.  
    - 둘은 **Blum 프로토콜**로 서로의 조각을 합쳐야만 복호화 가능 → 협력 강제.

- **익명 그룹(소방서, 재무부 등 기능만 중요한 경우)**  
  - 개별 멤버 공개키 대신 하나의 **그룹 공개키 \(PK_G\)** 사용.  
  - 이상적으로는:
    - 그룹은 공개키를 **하나만** 게시하고,  
    - 송신자가 몇 비트만 조정해서 “동시 접근 / 긴급 접근 등” 방식을 선택 가능해야 함.
  - 구성원은 수시로 바뀌지만:
    - **초기 구성원의 과반수 이상이 바뀌기 전까지는** 그룹 공개키를 바꾸지 않는 것이 목표.
  - 구현 아이디어:
    - 각 멤버는 비밀값 \(x_i\) 를 가지고,  
    - 그룹 공개키는 \(f(x_1, …, x_m)\) 로 정의.  
    - **GMW 프로토콜**로 비밀을 서로 드러내지 않고 \(PK_G\) 와 복호화 연산 \(M = C^d \bmod n\) 을 공동 계산.  
    - 비밀키 \(d\) 자체는 누구도 알지 못하고, **모든 멤버가 함께 참여해야만** 복호화가 가능.

- **관리 이슈 공통 요구사항**
  - 멤버 탈퇴/가입 시마다 공개키를 계속 바꾸는 것은 비현실적 → **변경 최소화** 필요.
  - 공개키 설계 자체가 그룹의 내부 구조(권한 관계, 계층 등)를 외부에 노출하지 않아야 함 (이 점은 논문에서도 미해결 과제로 남김).


Shoup, V. (2000, May). Practical threshold signatures. In International conference on the theory and applications of cryptographic techniques (pp. 207-220). Berlin, Heidelberg: Springer Berlin Heidelberg.

- 실용적으로 의미 있는 거의 첫 번째 threshold signature scheme
- k out of l threshold signature scheme = l 명 중 k 명이 동의할 경우 사이닝이 가능 
  (multi sig는 단순히 서명이 여러 개 있는 것이고, threshold signature는 그룹이 하나의 동일한 키로 서명하는 것이기 때문에 다름)
- t는 배신자. 프라이빗 키 중 t개는 적의 손에 들어간다는 것을 의미.
- 전제는 $k >= t + 1$ , $l - t >= k$
- protocol 1에서는 $k = t+1$ 일 때, 즉 1 명의 정직한 구성원이 사인을 해야지만 사이닝이 가능한 경우를 다룸
- protocol 2에서는 $k >= t + 1$ 일 때, 즉 $k - t$ 명의 정직한 구성원이 사인을 해야만 함 ( $(k, t)$ 의 dual parameter)
  - 이건 이 논문이 최초라고 함
