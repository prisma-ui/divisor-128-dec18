# 128 Big Numbers Divisor Sum: Fastest Python

[![make.fun · u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/prisma-ui/divisor-128-dec18/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/prisma-ui/divisor-128-dec18/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

Sum of divisors for up to 128 integers below 2^62. Small factors are
stripped with one gcd against the product of the primes up to 1000,
squares are reduced by integer square root, primality is deterministic
Miller-Rabin for 64-bit integers, and the rest falls to Brent's
Pollard rho with batched gcds.

## Run

Reads the single file in `/input`, writes answers to `/output/<id>.out`.

```sh
python3 -P -s main.py
```

Python 3.13, standard library only, no dependencies.
