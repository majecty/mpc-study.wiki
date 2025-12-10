https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing
https://github.com/satoshilabs/slips/blob/master/slip-0039.md

## 문제 상황

The aim is to divide a secret `S` into `n` pieces of data `S1`, `S2`, ... `Sn` (known as _shares_) in such a way that:

1. Knowledge of any `k` or more shares `Si` makes `S` computable. That is, the entire secret `S` can be reconstructed from any combination of `k` shares.
2. Knowledge of any `k − 1` or fewer shares `Si` leaves S completely undetermined, in the sense that the possible values for S remain as likely with knowledge of up to `k − 1`  shares as with knowledge of 0 shares. The secret S cannot be reconstructed with fewer than k shares.

## 문제 해결



## slip-0039

satoshilabs에서 제안한 sss 표준

### 특징

1. Finite field: GF(256)
2. Two-level scheme: Alice가 본인의 친구들(5명)과 가족들(6명)에게 share를 공유하되 친구들끼리, 혹은 가족들끼리만 결탁하여 secret을 알아내는 행위를 막고 싶다.
3. $f(255)$ encodes the shared secrets, $f(254)$ encodes the digest of the shared secrets. An invalid digest generally indicates that one or more of the provided shares have been maliciously fabricated by an attacker.

### Generating shares & Combining shares

https://github.com/satoshilabs/slips/blob/master/slip-0039.md#polynomial-interpolation


