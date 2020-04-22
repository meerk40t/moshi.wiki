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

Header start byte. (0x00 position)

* `0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B`

2nd Command For Jump. (0x03 position)

* `00 01 03 04 09 0C 10 14 21 23 29 2B 40 44 50 54`

3rd Command for Jump. (0x0A position)

* `55 57 5D 5F 75 77 7D 7F 8A 8E 9A 9E CA CE DA DE`

Terminal Commands for Jump/Program. (last 6 bytes).

* `05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4`

Laser On, X and Y values.

* `AA AE BA BE D5 D7 DD DF EA EE F5 F7 FA FD FE FF`

Laser Off/Toggle, X and Y values.
* `54 57 5D 5F 7D 9A 9E CA CE ?? ?? ?? ?? ?? ??` (low sample size)

Laser UNK(likely off), Y value only.
* `15 17 1D 1F 35 37 3D 3F 88 8C 98 9C C8 CC D8 DC`

Laser Off, X value only.
* `45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6`

Laser On, X value only.
* `A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6`