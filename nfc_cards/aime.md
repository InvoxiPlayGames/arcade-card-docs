**Emma's Arcade Card Docs - NFC Cards**

Last updated: 24th December 2026

Stub page. Inferred from Flipper Zero firmware and RE.

# Legacy/"Red" SEGA AiMe

*For info on Amusement IC / White/Blue AiMe, see
[Amusement IC](./amusement_ic.md)*.

Older (black and red) AiMe cards are NFC-A (ISO/IEC 14443 Type A) cards
implementing the MIFARE Classic 1K protocol.

## Authentication

Both key A and key B, for all sectors, are `57 43 43 46 76 32` ("WCCFv2").

## Data Blocks

### Sector 0

#### Block 0 (Manufacturer Data)

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x4` | Card NUID |
| `0x4` | `0x3` | Unknown (seen as `C4 88 04`) |
| `0x7` | `0x9` | Manufacturer data (seen as `00 C8 51 00 20 00 00 00 15`) |

TODO does the manufacturer data change between cards/special editions?

#### Block 1 (AiMe Magic)

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x4` | AiMe magic ("SBSD" / `53 42 53 44`) |
| `0x4` | `0x8` | Padding bytes (always zeroed) |
| `0xC` | `0x4` | Unknown (Serial?) |

(TODO checksum)

#### Block 2 (Access Code)

Block 2 contains the access code.

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x6` | Padding bytes (always zeroed) |
| `0x6` | `0xA` | Binary-coded decimal of the access code |

When decoded, the format is: `0xxxxyyyyyyyyzzzzzzz`, where "x" is a prefix, "y"
is the card's serial (encrypted) and "z" is a digest.

See [Bottersnike's wiki](https://sega.bsnk.me/allnet/access_codes/classic/)
for more information.

#### Block 3 (ACL / Sector Trailer)

Access control bits are `70 F8 78 11` (TODO)

### Sector 1 - 4

(Blocks 4 through 19)

Entirely zeroed. Access control bits are `07 88 7F 11` (TODO)

### Sector 5 - 15

(Blocks 20 through 63)

Unknown values. Access control bits are `00 F8 7F 11` (TODO)
