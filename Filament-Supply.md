Cathode ray tubes require a (typically 6.3V) filament supply.

# Requirements

1. At least 2KV isolation voltage when the cathode is driven to a high negative voltage
2. 6.3V AC or DC
3. 0.6A output current (typical)

# Ideas

Could use push-pull converter topology with toroidal transformer. This could easily be wound by hand. Chips include the [SN6505B](https://www.ti.com/lit/ds/symlink/sn6505b.pdf?ts=1660543752174&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FSN6505B). No stock, but a discrete design shouldn't be too difficult. Another is the [LT1533](https://www.analog.com/media/en/technical-documentation/data-sheets/1533f.pdf). Unfortunately nobody seems to have stock of any push-pull converter chips.

Integrated 2nd winding into a Flyback to ~8V, then use a LM317 or like to do the final voltage?

Entire 2nd flyback transformer? Expensive but easy off the shelf components. Standard 12V->12V design would be fine with a modified duty cycle.

# Driver ICs

LT3803 - Rather cheap flyback converter, currently available. Low BOM count, but external FET required. Would require an aux winding transformer for feedback.

LT8304 - Expensive no-opto flyback. Would not require an aux winding flyback transformer.

# Transfomers

For an isolated push-pull converter topology: [Wurth 750315371](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/750315371/5799562), [Wurth 750316028](https://www.we-online.com/katalog/datasheet/750316028.pdf) or similar.

Flyback transformers: Wurth Electronik 750370040, currently in-stock.

