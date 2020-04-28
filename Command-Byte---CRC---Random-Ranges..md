# Within A7 commands.

The a7xx values used before the AC01 commands are:
* `A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6`

Before a jump / program / turned on:
* `45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6`

After a jump / program:
* `05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4`

Freemotor command:
* `08 0C 13 19 1B 1C 31 3B 48 58 5C ?? ?? ?? ?? ??` -- Low sample size.

Stop command (likely same as freemotor):
* `19 58 C2 ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ??` -- Low Sample size.

# Within A6 commands.

Header start byte. (0x00 position), followed by 1 int16le

* `0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B`

2nd Command For Jump. (0x03 position), followed by 3 int16le

* `00 01 03 04 09 0C 10 14 21 23 29 2B 40 44 50 54`

Laser Off, X and Y values. 3rd Command for Jump. (0x0A position), followed by 2 int16le

* `55 57 5D 5F 75 77 7D 7F 8A 8E 9A 9E CA CE DA DE`

Terminal Commands for Jump/Program. (last 6 bytes).

* `05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4`

Laser On, X and Y values.

* `AA AE BA BE D5 D7 DD DF EA EE F5 F7 FA FD FE FF`

Laser UNK(likely off), Y value only.
* `15 17 1D 1F 35 37 3D 3F 88 8C 98 9C C8 CC D8 DC`

Laser Off, X value only.
* `45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6`

Laser On, X value only.
* `A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6`

---

```
1. 0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B
2. 00 01 03 04 09 0C 10 14 21 23 29 2B 40 44 50 54
3. 55 57 5D 5F 75 77 7D 7F 8A 8E 9A 9E CA CE DA DE
4. 05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4
5. AA AE BA BE D5 D7 DD DF EA EE F5 F7 FA FD FE FF
6. 15 17 1D 1F 35 37 3D 3F 88 8C 98 9C C8 CC D8 DC
7. 45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6
8. A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6
```

Attempt Right Shift:

Original: 0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B
Shift Ri: 05 07 0D 0F 25 27 A8 A9 AC 2D AD 2F B8 3A BC BD
Resorted: 05 07 0D 0F 25 27 2D 2F 3A A8 A9 AC AD B8 BC BD
Compare4: 05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4

Attempt Left Shift:
Origin 1: 0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B
Shift Le: 14 1C 34 3C 94 9C A2 A6 B2 B4 B6 BC E2 E8 F2 F6

Origin 4: 05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4
Shift Le: 0A 0E 1A 1E 4A 4E 5A 5E 01 09 21 29 81 89 A1 A9
Sorted  : 01 09 0A 0E 1A 1E 21 29 4A 4E 5A 5E 81 89 A1 A9

Origin 4: 05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4
NibbleRe: 50 70 D0 F0 52 72 D2 F2 08 48 09 49 0C 4C 0D 4D
Sorted  : 08 09 0C 0D 48 49 4C 4D 50 52 70 D0 F0 72 D2 F2 
Shift Le: 10 12 18 1A 90 92 98 9A A0 A4 E0 A1 E1 E4 A5 E5
NibbleRe: 01 21 81 A1 09 29 89 A9 0A 4A 0E 1A 1E 4E 5A 5E
Sorted  : 01 09 0A 0E 1A 1E 21 29 4A 4E 5A 5E 81 89 A1 A9 

1. 0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B
2. 00 01 03 04 09 0C 10 14 21 23 29 2B 40 44 50 54
3. 8A 9A CA DA 8E 9E CE DE
4. 80 90 C0 D0 84 94 C4 D4
5. AA BA EA FA AE BE EE FE
6. 88 98 C8 D8 8C 9C CC DC
7. 82 92 C2 D2 86 96 C6 D6
8. A2 B2 E2 F2 A6 B6 E6 F6

Differences: 0x80 0x04 0x03 0x1

```
1. 0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B
2. 00 01 03 04 09 0C 10 14 21 23 29 2B 40 44 50 54
3. 55 57 5D 5F 75 77 7D 7F 8A 8E 9A 9E CA CE DA DE
4. 05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4
5. AA AE BA BE D5 D7 DD DF EA EE F5 F7 FA FD FE FF
6. 15 17 1D 1F 35 37 3D 3F 88 8C 98 9C C8 CC D8 DC
7. 45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6
8. A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6
```