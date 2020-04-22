There are when the Send To Machine dialog opened a sort of home command. I believe it's part of a 35 length packet that reads.

a6809090c0c0c0c0

That's going to be:

```
80 90 90 c0 c0 c0
c0
```

If we break up the terminator bit per usual.

```
07 2f 27 27 2f
2f 07
```

```
c4 c4 c4 c4 c4
d4 d4
```

```
0d 25 2d 2d 05
05 0d
```