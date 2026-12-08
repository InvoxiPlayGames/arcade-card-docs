**Emma's Arcade Card Docs - NFC Cards**

Last updated: 8th December 2026

Stub page. Only 1 sample from a Pump It Up 2023 Phoenix card.

# Andamiro AM.PASS

AM.PASS cards are NFC-V (ISO 15693) cards reporting with type NXP ICODE SLI.

## Serial Number / UID

`E0 04 01 00 xx xx xx xx`

"xx" changes for every card. Note that some (most?) NFC-V readers read the ID
in reversed byte order. I haven't yet figured out why that is yet.

## Data Blocks

TODO: double check this against other cards

28 blocks of data of 4 bytes each, block 0x1B contains ASCII `W_OK`, everything
else is zeroed.
