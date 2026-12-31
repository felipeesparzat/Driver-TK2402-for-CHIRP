# Kenwood TK-2402 (KPG-158D) protocol

Obtained by interoperability reverse engineering: serial traffic of KPG-158D
(run under Wine) and exported `.dat` files. Checked against a real radio.

## Serial line
`PROGRAM` is sent at 9600 baud 8N2; after the radio answers, the session
continues at 19200 8N2. DTR on, RTS off.

## Session
1. PC `"PROGRAM"` -> radio `16`; (switch to 19200) radio `06`.
2. PC `02` -> radio 40 identification bytes (`P2402.. TK-2402 ..`).
3. PC `seed 06` -> radio `06`. The rest of the session is XORed with
   `key = seed ^ 0xA2`. KPG uses a varying `seed`; with `seed = 0xA2` the key
   is 0 and the traffic is in the clear. Everything below is shown without XOR.
4. PC `"P"` -> radio 10 version bytes (`V2.06.00`). PC `06` -> radio `06`.
5. Blocks (header: command, address as uint16 BE, length):
   * Read: PC `R addr len` -> radio `W addr len data`; PC `06`; radio `06`.
   * Write: PC `Y addr len data checksum` -> radio `06`.
     `checksum = sum(data) & 0xFF`.
   * End: PC `E` -> radio `06`.

Reads use 128 byte blocks (0x0000-0x1FFF, preceded by two 32 byte ones at
0x3C0/0x3E0). Writes use the addresses in the driver's `WRITE_BLOCKS`, mostly in
64 byte blocks; the calibration area is never written.

## Channel record (32 bytes, channel n at 0x12C0 + 32*(n-1))
| Offset | Contents |
|---|---|
| 0 | `n` |
| 2..5 / 6..9 | RX / TX: little-endian BCD (10 Hz); TX all `FF` = TX disabled |
| 12..13 / 14..15 | RX / TX tone: uint16 LE. CTCSS = 0.1 Hz units; DCS = `0x2800 \| octal`; `0x8000` = inverted; `0xFFFF` = no tone |
| 16 (bits 7-5) | signalling (0 None, 1 DTMF, 2-4 2-Tone 1..3, 5 Fleetsync) |
| 17 | bit 5 high power, bit 4 excluded from scan, bit 0 wide |

Not understood (values KPG sets on a new channel): byte 1 `FF`, 10-11 `02 02`,
16 (bits 4-0) `11000`, 18-31 `E6 00 FF FF FF FF FF FF FF FF 00 0F FF FF`.

## KPG `.dat` file
64 byte header, 1 byte with the XOR key of the file (stored as `key ^ 0xFF`)
and 8192 bytes of memory XORed with `key`.
