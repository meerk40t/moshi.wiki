The a7xx values used before the AC01 commands are:

* `A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6`

Before a jump / program / turned on:
* `45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6`

After a jump / program:
* `05 07 0D 0F 25 27 2D 2F 80 84 90 94 C0 C4 D0 D4`

# Within A6 commands.

Header start byte:

* `0A 0E 1A 1E 4A 4E 51 53 59 5A 5B 5E 71 74 79 7B`

Laser On, X and Y values.

* `AA AE BA BE D5 D7 DD DF EA EE F5 F7 FA FD FE FF`

Laser Off/Toggle, X and Y values.
* `5D ...`

Laser UNK(likely off), Y value only.
* `15 17 1D 1F 35 37 3D 3F 88 8C 98 9C C8 CC D8 DC`

Laser Off, X value only.
* `45 47 4D 4F 65 67 6D 6F 82 86 92 96 C2 C6 D2 D6`

Laser On, X value only.
* `A2 A6 B2 B6 C5 C7 CD CF E2 E5 E6 E7 ED EF F2 F6`