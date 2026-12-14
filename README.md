# Emma's Arcade Card Docs

I haven't found a good resource on low-ish level documentation on how arcade IC
cards actually behave and operate. I'm just throwing notes on here in hopes it
is useful to anyone else.

## Table of Contents

### NFC Cards

* [Amusement IC](./nfc_cards/amusement_ic.md)
    * This includes all modern Konami e-amusement pass, SEGA AiMe, Bandai Namco
      Passport and Taito NESiCA cards.
* [Andamiro AM.PASS](./nfc_cards/am_pass.md)
* [Legacy/"Red" SEGA AiMe](./nfc_cards/aime.md)
* [Legacy Konami e-amusement pass](./nfc_cards/e-amusement_pass.md)
* [Legacy/"Blue" Taito NESiCA](./nfc_cards/nesica.md)
* [Legacy Banapassport](./nfc_cards/banapassport.md)

### Game Behaviour

* [Konami](./game_behaviour/konami.md)

## References

* [Bottersnike's SEGA Arcade Wiki](https://sega.bsnk.me/allnet/amusement_ic/)
* My friend's arcade cards that they let me scan
* [Flipper Zero firmware](https://github.com/flipperdevices/flipperzero-firmware/tree/dev/applications/main/nfc/plugins/supported_cards)
* Sony's official FeliCa documentation
* NXP's official MIFARE documentation

## Disclaimer

All brand references are used solely for informational purposes. This
documentation is not to be used in place of manufacturer's official
documentation. This repository is not associated with or endorsed by any
companies named, and all information was obtained via legitimate reverse
engineering.

## Contributing

If you've got information that would be useful to put in these notes, feel free
to submit a pull request, however **AI-generated text won't be accepted**, for
fairly obvious reasons.
