- https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing
- https://github.com/satoshilabs/slips/blob/master/slip-0039.md

## 문제 상황

The aim is to divide a secret `S` into `n` pieces of data `S1`, `S2`, ... `Sn` (known as _shares_) in such a way that:

1. Knowledge of any `k` or more shares `Si` makes `S` computable. That is, the entire secret `S` can be reconstructed from any combination of `k` shares.
2. Knowledge of any `k − 1` or fewer shares `Si` leaves S completely undetermined, in the sense that the possible values for S remain as likely with knowledge of up to `k − 1`  shares as with knowledge of 0 shares. The secret S cannot be reconstructed with fewer than k shares.

## 문제 해결

라그랑주 보간을 이용: $k-1$차 이하의 다항식의 $k$개의 점을 알고 있다면 임의의 점을 유추할 수 있다.

Assume that the secret \(S\) can be represented as an element \(a_0\) of a finite field \(\mathrm{GF}(q)\) (where \(q\) is greater than the number \(n\) of shares being generated).

Randomly choose \(k-1\) elements \(a_1, \ldots, a_{k-1}\) from \(\mathrm{GF}(q)\) and construct the polynomial:

$$
f(x) = a_0 + a_1 x + a_2 x^2 + \cdots + a_{k-1} x^{k-1}
$$

Compute any \(n\) points on the curve; for instance, set \(i = 1, \ldots, n\) to obtain the points:

$$
(i,\, f(i))
$$

Each participant is given one point (a non-zero input to the polynomial and the corresponding output value).

Given any subset of \(k\) of these points, the secret coefficient \(a_0 = f(0)\) can be recovered using Lagrange interpolation:

$$
a_0 = f(0) = 
\sum_{j=0}^{k-1}
y_j
\prod_{\substack{m=0 \\ m \ne j}}^{k-1}
\frac{x_m}{x_m - x_j}
$$

where the list of known points is given as \(k\) pairs \((x_i, y_i)\).

Since \(f(0)\) equals the constant term of the polynomial \(f(x)\), recovering \(f(0)\) yields the secret.


## slip-0039

satoshilabs에서 제안한 sss 표준

### 특징

1. Finite field: GF(256)
2. Two-level scheme: Alice가 본인의 친구들(5명)과 가족들(6명)에게 share를 공유하되 친구들끼리, 혹은 가족들끼리만 결탁하여 secret을 알아내는 행위를 막고 싶다.
3. $f(255)$ encodes the shared secrets, $f(254)$ encodes the digest of the shared secrets. An invalid digest generally indicates that one or more of the provided shares have been maliciously fabricated by an attacker.
4. Checksum

### Generating shares & Combining shares

https://github.com/satoshilabs/slips/blob/master/slip-0039.md#polynomial-interpolation


