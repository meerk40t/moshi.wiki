The a7xx values used before the AC01 commands are:

`A2, A6, B2, B6, C5, C7, CD, CF, E2, E5, E6, E7, ED, EF, F2, F6`

Initial turn on greet:

`45, 6F, D6, 65...`

Before a program send:

`96 4D D6 C2 45...`

After a finished program send:

`80 84 C4 2F 07 27 05...`

Before a jump:

`4D 96 4F C2 D2 ...`
`D2 67 67 D2 45 C2 82 65 82 6D 4F 82 65 67 4F 67 86 D2 C6 86 86 D2 82 82 D6`

After a jump:

`25 C4 C0 80 84 07...`
`07 07 0D 27 84 0D 07 C4 27 05 C4 07 84 0D C0 25 25 25 07 D4 C0 27 27 D4 C4`
