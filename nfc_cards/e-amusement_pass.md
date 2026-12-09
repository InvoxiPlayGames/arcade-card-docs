**Emma's Arcade Card Docs - NFC Cards**

Last updated: 9th December 2026

Stub page.

# Legacy Konami e-amusement pass

*For info on Amusement IC / White/Red e-amusement pass, see
[Amusement IC](./amusement_ic.md)*.

## Red/Gray Cards (2006-2016)

The older-style red or gray e-AMUSEMENT pass cards are NFC-V (ISO 15693) cards
reporting with type NXP ICODE SLI.

These are identical in format to [Andamiro AM.PASS](./am_pass.md), card UIDs are
checked to be issued by the right company server-side on official networks.

### Serial Number / UID

`E0 04 01 00 xx xx xx xx`

"xx" changes for every card. Note that some (most?) NFC-V readers read the ID
in reversed byte order. I haven't yet figured out why that is yet.

### Data Blocks

28 blocks of data of 4 bytes each, block 0x1B contains ASCII `W_OK`, everything
else is zeroed.

## White Cards (2016-2018)

The newer white e-AMUSEMENT pass cards are NFC-F (Sony FeliCa) vicinity cards
implementing the Lite-S version of the FeliCa standard.

TODO
