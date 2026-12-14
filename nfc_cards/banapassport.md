**Emma's Arcade Card Docs - NFC Cards**

Last updated: 14th December 2026

Stub page. Inferred from Flipper Zero firmware.

# Legacy Bandai Namco Passport

*For info on Amusement IC / Red Bandai Namco Passport, see
[Amusement IC](./amusement_ic.md)*.

Older "Banapassport" cards are NFC-A (ISO/IEC 14443 Type A) cards implementing
the MIFARE Classic 1K protocol.

## Authentication

TODO

## Data Blocks

### Sector 0

#### Block 0 (Manufacturer Data)

TODO

#### Block 1 ("NBGIC" Magic)

Block 1 contains magic identifying the keys to be used for the access code as
well as a checksum value.

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x2` | Unknown |
| `0x2` | `0x6` | Magic value `NBGICx`, where "x" is a number 0 through 7 |
| `0x8` | `0x8` | Checksum (TODO) |

#### Block 2 (Access Code)

For some cards, block 2 contains the binary-coded decimal access code:

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x6` | Padding bytes (always zeroed) |
| `0x6` | `0xA` | Binary-coded decimal of the access code |

In other cases it is a MIFARE Value Block containing a 32-bit value
(??? Namco ID maybe?)

TODO what determines value block vs raw access code?

#### Block 3 (ACL / Sector Trailer)

TODO

### Sector 1-15

TODO
