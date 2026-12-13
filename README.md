# Inspect-the-frame-in-GDB

```text
  Address   | Content                  | Name / Notes
  ----------+--------------------------+---------------------------------------
  0x...c88  | 4                        | p.y (in caller)
  0x...c80  | 3                        | p.x (in caller)
  0x...c78  | ?                        | not in the dump
  0x...c70  | 4                        | caller's slot
  0x...c68  | 0x...11c5                | return address
  0x...c60  | 0x...ca0                 | saved %rbp                 <-- %rbp
  0x...c58  | 0x...dc8                 | saved %rbx                 <-- %rsp
  0x...c50  | 0                        | unused slot
  0x...c48  | 0xfffffffbffd7c94e8       | r (not yet written)
  0x...c40  | 2                        | buf[2]
  0x...c38  | 4                        | buf[1]
  0x...c30  | 3                        | buf[0] (= &buf)
  0x...c28  | 4                        | copy of p.y
  0x...c20  | 3                        | copy of p.x
  0x...c18  | 2                        | copy of scale
```
