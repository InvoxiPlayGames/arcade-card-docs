**Emma's Arcade Card Docs - NFC Cards**

Last updated: 14th December 2026

Stub page. Only 1 sample from a generic design blue NESiCA.

# Legacy/"Blue" Taito NESiCA

*For info on Amusement IC / "Red" NESiCA, see
[Amusement IC](./amusement_ic.md).*

Blue NESiCA cards are NFC-A (ISO/IEC 14443 Type A) cards implementing the MIFARE
Ultralight protocol.

## Serial Number / UID

`04 xx xx xx xx xx xx`

"xx" changes for every card.

## Data Blocks

### Manufacturer Data

| Block | Description |
|-|-|
| `0x00` | First 3 bytes of UID, UID sum byte 1 |
| `0x01` | Last 4 bytes of UID |
| `0x02` | UID sum byte 2, 1 byte reserved (seen as `48`), lock bytes `F8 01` |
| `0x03` | OTP page (Unknown) |

The lock bytes `F8 01` lock all writes to blocks 4 through 8 and the OTP page.

### Data Pages

| Block | Description |
|-|-|
| `0x04` | Unknown (seen as `T053` in ASCII?) |
| `0x05` | Start of NESiCA serial number in ASCII (always `7020`) |
| `0x06` | Continuation of NESiCA serial (always `3920`) |
| `0x07` | Continuation of NESiCA serial |
| `0x08` | Continuation of NESiCA serial |
| `0x09` | Always `FF FF FF FF` |
| `0x0A`... | The  rest of the blocks are all `FF FF FF FF` |
