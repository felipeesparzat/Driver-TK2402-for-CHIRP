# Protocolo del Kenwood TK-2402 (KPG-158D)

Obtenido por ingeniería inversa de interoperabilidad: tráfico serie del KPG-158D
(bajo Wine) y archivos `.dat` exportados. Verificado con una radio real.

## Línea serie
`PROGRAM` a 9600 baudios 8N2; tras la respuesta de la radio se pasa a 19200 8N2. DTR alto, RTS bajo.

## Sesión
1. PC `"PROGRAM"` -> radio `16`; (cambio a 19200) radio `06`.
2. PC `02` -> radio 40 bytes de identificación (`P2402.. TK-2402 ..`).
3. PC `seed 06` -> radio `06`. `seed` es un byte aleatorio (0..0x7F).
   `clave = seed ^ 0x5D`; `ack = clave ^ 0xF9`.
4. PC `seed ^ 0xF2` -> radio 10 bytes. PC `ack` -> radio `ack`.
5. Bloques (todo lo que sigue lleva XOR con `clave`):
   * Cabecera de 3 bytes: `~dir_alta, ~dir_baja, ~longitud`.
   * Lectura: PC `AD^c + cab` -> radio `A8^c + cab + datos(longitud)`; PC `ack`; radio `ack`.
   * Escritura: PC `A6^c + cab + datos^c`, luego `checksum^c`; radio `ack`.
     `checksum = (suma(datos) + longitud - 1) & 0xFF`.
   * Fin: PC `BA^c` -> radio `ack`.

La lectura usa bloques de 128 bytes (0x0000-0x1FFF, más dos de 32 en 0x3C0/0x3E0 al inicio).
La escritura usa bloques de 64 bytes, en las direcciones de `WRITE_BLOCKS`; nunca se toca la calibración (~0x240-0x3A0).

## Registro de canal (32 bytes, canal n en 0x12C0 + 32*(n-1))
| Offset | Contenido |
|---|---|
| 0 | `~n` |
| 2..5 / 6..9 | RX / TX: BCD little-endian (10 Hz), invertido bit a bit |
| 12..13 / 14..15 | tono RX / TX: uint16 LE invertido. CTCSS = décimas de Hz; DCS = `0x2800 \| octal`; `0x8000` = invertido; `0x0000` = sin tono |
| 16 (bits 7-5) | `7 - señalización` (0 No, 1 DTMF, 2-4 2-tonos 1..3, 5 Fleetsync) |
| 17 | bit 5 potencia baja, bit 4 exploración, bit 0 estrecho |

Quedan sin descifrar: bytes 10-11 (`FD FD`), 16 (bits 4-0), 18-19 (`19 FF`) y el byte 0x1001.

## Archivo `.dat` del KPG
64 bytes de cabecera + 8193 bytes (1 de relleno + 8192 de memoria) con XOR; la clave es el byte más frecuente (el 0 de la memoria) y cambia en cada archivo.
