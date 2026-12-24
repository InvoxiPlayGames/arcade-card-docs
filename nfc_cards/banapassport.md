**Emma's Arcade Card Docs - NFC Cards**

Last updated: 24th December 2026

Stub page. Inferred from Flipper Zero firmware and RE.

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
well as an encrypted value.

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x2` | Version (`00 02`) |
| `0x2` | `0x6` | Magic value `NBGICx`, where "x" is a number 0 through 7 |
| `0x8` | `0x8` | Encrypted data |

The encryption key for the encrypted data is determined by the NBGIC magic.
When decrypted, the structure is as follows:

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x4` | Card serial number |
| `0x4` | `0x2` | Unknown |
| `0x6` | `0x1` | Unknown |
| `0x7` | `0x1` | Unknown |

The card serial number is thrown into ?? something ?? to generate the access
code, with a prefix determined by the NBGIC magic.

#### Block 2 (Access Code)

For some cards, block 2 contains the binary-coded decimal access code:

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x6` | Padding bytes (always zeroed) |
| `0x6` | `0xA` | Binary-coded decimal of the access code |

In other cases it ?? is a MIFARE Value Block containing a 32-bit value
(??? serial maybe?) ?? I'm afraid I'm not sure.

TODO what determines value block vs raw access code?

TODO do games prefer block 2 or block 1?

#### Block 3 (ACL / Sector Trailer)

TODO

### Sector 1-15

TODO
