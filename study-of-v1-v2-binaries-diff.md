tl;dr -> let's use bindiff rather than xxd + diff -u, some portions are the same but shifted 
Some regularities can be observed in 

**Header1** 16 bytes changing each firmware
    8 bytes     ascii               DP-24SD 
    4 bytes     2 int16             107 23 (version firmware)
    4 bytes     1 int32 2 int16     2019 18 12 (date du firmware)

**Header2** 16 bytes changing each firmware
```
        change  change  stays   change  stays  
hex     0b 1d       a3 ff       00 1b       c8 20       00 00 ...
int16    2845       41983        0027       51232
int8    11 29     163 255       00 27     200 127
```

Binaries hex diff
00000000:00000001 header
00000002:0000010F same
00000110:0000ca80 minor changes
0000ca90:00061680 big chunk modified
00006190 same
000616a0:00066ad0 big chunk modified
00066ae0 same
00066af0:0006b500 big chunk modified
0006b510 same
0006b520:00075b60 big chunk modified
00075b70:00075c00 same
-0075c10:-0075c90 small chunk change (8 lines)
0075ca0:0075ce0 same
-0075cf0:-007e8a0 big chunk modified
0007e8b0 same
-007e8c0:-0092910 big chunk modified, some regularities in the chunk
00092920:00092930 same
-00092940:-0009a710 big chunk modified
0009a720 same
-0009a730:-000a1d70 big chunk modified
000a1d80 same
-000a1d90:-000c28d0
000c28e0 same
-000c28f0:-001984b0 huge chunk modified, ends with 0x5454 repeated 50 times, some regularities
001984c0:00198540: same, only 0x5454
-00198550:-001985b0 small chunk, repeated 0xd4d4(v1) or 0x5454 (v2)
001985c0:00198640: same, repeated 0xd4d4
-00198650 repeated 0xd4 (v2), repeated 0x4d except 3 bytes 0xd49e54
00198660:001986a0 same
-001986b0 same as 00198650 but v1 v2 swaped
001986c0:00198730 same, repeated 0xd4
-00198740:-00198750 0xd4 repeated (v2) except 2 bytes (v1)
00198760:001987a0 same ,repeated 0xd4
-001987b0 0xd4 repeated (v1) except 1 byte (v2)
001987c0:00198830 same
-00198840 0xd4 repeated (v2) except 2 bytes (v1)
00198850:00198890 same
-001988a0:-001988b0 0xd4 repeated (v1) except 2 bytes (v2)
001988c0:00198930 same
-00198940: 0xd4 repeated (v2) except 2 bytes (v1)
001989b0:00198a30 same
-00198a40:-00198aa0 3x 0xd4 then 9e (v1) repeated 0xd4 exept last 9 are 0x9e
00198ab0:00198b30
-00198b40:-00198ba0 v1 only 0x77, v2 0x9e except last 12 are 0x77
... same repetitive patterns with few position variations between binaries
-00198c30:0019cb30 0xdede repeated, except 4 last bytes (v1)
00019cb30:0019f880 modified 0xdede repeated 7 lines (v2), some regularities
... up to 001ac1d0: seems to continue with same data a bit shifted/padded from v1 to v2, an some common line of padding from time to time, a true bindiff would be more appropriated
+001ac340:+001af800 big chunk modified
001af810:001af820 same
-001af830:-001af870 different
001af880 same
-001af890:-001b5400 big chunk different with regularities

001b81a0 same
... up to the end, very similar stuff requiring bindiff
+001baf90: last line, all 0xff except last 4 bytes 72f9 xxxx


