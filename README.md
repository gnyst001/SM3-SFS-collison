# Semi-Free-Start Collisions for 30-, 29-, 28-, and 27-Round SM3

We have found semi-free-start (SFS) collisions for **SM3 reduced to 30, 29, 28, and 27 rounds**. In each case, two distinct 512-bit message blocks, starting from a common free 256-bit chaining value `CV`, produce the exact same full 256-bit output (both with and without the standard Davies–Meyer XOR feed-forward), and diverge at the next round.

Each reduced-round compression executes rounds **0–(R-1)** of the standard SM3 compression function (GB/T 32905-2016). The standard message expansion, round constants `T_j`, Boolean functions `FF_j` / `GG_j`, permutations `P_0` / `P_1`, and eight-word XOR feed-forward are retained unchanged.

For each `R`-round reduced compression `C_R`:

```text
C_R(CV, M) = C_R(CV, M'), with M != M'
C_{R+1}(CV, M) != C_{R+1}(CV, M')
```

The tables below give the common chaining value `CV`, the colliding message pair `M` and `M'`, and the common output `hash`. Red hexadecimal digits identify differences between `M` and `M'`.

## 30-Round SM3 SFS Collision (1-Bit Message Difference)

- Active message difference: single bit `Delta M[15] = 0x01000000` (Hamming weight `1`).
- Common 30-round output (`C_30` with feed-forward): `ef8d2777 83914da6 7715a4e5 3f470ab0 cd041d9f 02453155 b4d6e52f da7fbdc6`.

![A semi-free-start colliding message pair for 30-round SM3](sfs30_collision_table.png)

## 29-Round SM3 SFS Collision (1-Bit Message Difference)

- Active message difference: single bit `Delta M[15] = 0x01000000` (Hamming weight `1`).
- Common 29-round output (`C_29` with feed-forward): `9265bfaa 2fb064c8 4dd9aad4 8e02245f 632b0538 5e97c18a 9347fe1b c8ef0c1d`.

![A semi-free-start colliding message pair for 29-round SM3](sfs29_collision_table.png)

## 28-Round SM3 SFS Collision (1-Bit Message Difference)

- Active message difference: single bit `Delta M[15] = 0x80000000` (Hamming weight `1`).
- Common 28-round output (`C_28` with feed-forward): `5c2a98ec ca06e14e e65d2eea 754dc147 ae37ea1f 8dde5e47 f7d15b0a dd70cb48`.

![A semi-free-start colliding message pair for 28-round SM3](sfs28_collision_table.png)

## 27-Round SM3 SFS Collision

- Active message words: `M[2], M[4], M[5], M[8], M[11]` (Hamming weight `33`).
- Common 27-round output (`C_27` with feed-forward): `3cd61982 5cf2eebe 20d82f18 6181851a 38b513c8 f43c14b4 d63fcffe 07971b64`.

![A semi-free-start colliding message pair for 27-round SM3](sfs27_collision_table.png)
