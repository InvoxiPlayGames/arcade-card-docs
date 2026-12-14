**Emma's Arcade Card Docs - NFC Cards**

Last updated: 14th December 2026

Much of this information is from
[Bottersnike's SEGA Arcade Wiki](https://sega.bsnk.me/allnet/amusement_ic/).
Please refer to that page first before checking here.

# Amusement IC

Amusement IC cards are NFC-F (Sony FeliCa) vicinity cards with a defined
standard across all major Japanese arcade vendors. All modern cards issued by
Konami, SEGA, Taito and Bandai Namco use this standard.

All Amusement IC cards are either "FeliCa Lite" or "FeliCa Lite-S" cards, as
identified by the PMm value.

* [Generic](#generic) (applies to all Amusement IC cards)
* [Konami e-amusement pass](#konami-e-amusement-pass)
* [Bandai Namco Passport](#bandai-namco-passport)
* [Taito NESiCA ("Red" NESiCA)](#taito-nesica)
* [SEGA AiMe](#sega-aime)

## Generic

### Polling response

| Field | Example | Description |
|-|-|-|
| IDm | `01 2E xx xx xx xx xx xx` | Unique ID. Manufacturer is always `01 2E` for Amusement IC. |
| PMm | `00 F1 00 00 00 01 43 00` | `F1` for FeliCa Lite-S, `01 43` maximum response time |
| System Code | `88 B4` | Always `88 B4` for FeliCa Lite-S / Amusement IC. |

Most Amusement IC cards are FeliCa Lite-S. TODO is Lite used

### S_PAD0 (Encrypted Access Code)

The 16 bytes inside the S_PAD0 block of data is the card's "Access Code" - an
identifier for the card on the arcade vendors's websites - encrypted with a
custom cipher. The S_PAD0 block is meant to be read without doing authentication
on the card.

See Bottersnike's wiki for more information on the cipher.

When unencrypted, the data is structured as follows:

| Offset | Length | Description |
|-|-|-|
| `0x0` | `0x1` | Version number byte (always zero) |
| `0x1` | `0x5` | Padding bytes (always zeroed) |
| `0x6` | `0xA` | Binary-coded decimal of the access code |

#### Access Code Format

The decrypted, decoded access code is a 20-digit number that matches the one on
the back of the card.

Format: `5xxyyyyyyyyyyyyzzzzz`

where "x" is a vendor code, "y" is a unique card-specific serial, and "z" is a
checksum.

Possible vendor codes are:
* `00` - SEGA AiMe (Limited Edition)
* `01` - SEGA AiMe
* `10` - Bandai Namco Passport
* `20` - Konami e-amusement
* `30` - Taito NESiCA

TODO: document the checksum algorithm

This block of data is marked as read-only in MC block.

### S_PAD1-S_PAD4

Unknown usage and contents. Marked as requiring authentication to read in MC
block.

### S_PAD5-S_PAD8

Unused and empty (all 00's from factory). Requires authentication to write
according to MC block.

### S_PAD9-S_PAD13

Unused and empty (all 00's from factory). Unauthenticated and can be written to
according to MC block.

### Memory Configuration (MC)

These values should be the same across vendors, but I haven't checked Banapass
or Nesica.

| Field | Value | Description |
|-|-|-|
| 0-1 | `FE 7F` | Read-only S_PAD0 and MC[0]-[1], MC[6]-[12] |
| 2 | `00` | Read-only System Blocks and MC[2]-[5] |
| 3 | `00` | Card is not NDEF-compatible |
| 4 | `07` | RF parameter (Lite-S specified value) |
| 5 | `01` | MAC is required for Card Key, CKV write |
| 6-7 | `1E 00` | S_PAD1-S_PAD4 requires Read After Authentication |
| 8-9 | `FF 41` | S_PAD0-S_PAD8, REG requires Write After Authentication |
| 10-11 | `FF 41` | S_PAD0-S_PAD8, REG requires Write With MAC |
| 12 | `01` | STATE requires Write With MAC |

## Konami e-amusement pass

Dumped from a generic design e-amusement pass. Card type FeliCa Lite-S.

| Field | Location | Value |
|-|-|-|
| DFC | "ID" block | `00 68` |
| ARB | "ID" block | `05 73 02 01 03 00` |

A special design (SDVX Exceed Gear) card had `05 73 02 01 04 00` in ARB.
TODO research

## Bandai Namco Passport

Dumped from a generic design yellow Banapassport with Amusement IC. Card type
FeliCa Lite-S.

| Field | Location | Value |
|-|-|-|
| DFC | "ID" block | `00 2A` |
| ARB | "ID" block | `27 10 00 00 00 00` |

A red design ("Bandai Namco Passport" branding) card had `27 11 00 00 00 00` in
ARB. TODO research.

Some earlier Amusement IC Banapassport cards may have a DFC of `00 3A` and be
card type FeliCa Lite.

## Taito NESiCA ("Red" NESiCA)

Inferred, not checked against a real card (yet)

| Field | Location | Value |
|-|-|-|
| DFC | "ID" block | `00 79` |
| ARB | "ID" block | Per-card value to derive serial (TODO) |

The 5 bytes in the ARB segment is used by the reader to derive the Taito-style
serial number for compatibility with pre-Amusement IC games.

## SEGA AiMe

Dumped from a generic design SEGA AiMe. Card type FeliCa Lite-S.

| Field | Location | Value |
|-|-|-|
| DFC | "ID" block | `00 78` |
| ARB | "ID" block | `00 00 00 00 00 00` |
