Electrostatic CRTs need high voltage to operate. This page collects ideas and information on how to design such a power supply.

# Specifications

* Maximum output power: 2W.
* Output voltage: 700V to 2000V. Nominal 1000V will handle lots of small electrostatic tubes.
* Output current: Up to 1mA to support larger 5" round CRTs.
* Input voltage: 12VDC (maybe 5V?)
* Estimated input current required: < 0.6A at 5V.

# Ideas

* Flyback - numerous off the shelf solutions available, but does require gapped transformer which can be tricky to design
* Forward - non-gapped but will require an additional capacitor multiplier circuit
* Push Pull - same problem as Forward, more components required
* Boost converter into a Forward - odd approach but may allow use of off the shelf components and straight off the transformer. 24:1 easily attainable, so ~42V into the primary would work. 

# Power supply chips
[LT8304](https://www.analog.com/media/en/technical-documentation/data-sheets/8304fa.pdf) - Flyback controller/driver with no feedback network required. Extremely expensive. Example application note [here](https://www.analog.com/en/technical-articles/1000-v-output-no-opto-isolated-flyback-converter.html) is close to what we want to do.

[XL6008](https://datasheet.lcsc.com/lcsc/1809200019_XLSEMI-XL6008E1_C73012.pdf) - very simple but 400KHz frequency may be too high.

MC34063 - Cheap, commonly cloned, lots of inventory, but the driver's high saturation voltage makes it less efficient, and it suffers from a number of other limitations.

## Controller plus separate switch

Custom MCU based solution (can be hard to develop since driver transistors can get stuck on during debugging). Subject to part shortage.

UC3843 - Cheap, readily available controller. Somewhat high current limit voltage threshold. [TI app note](https://www.ti.com/lit/an/slua143/slua143.pdf). UC3842 has a higher UVLO (16V).

TL494 - Cheap, readily available controller. see [TI app note](https://www.ti.com/lit/an/slva666/slva666.pdf) for ideas. Needs quite a few external parts in a typical design.

# Transformers
[Wurth FLEX-HV transformers](https://www.we-online.com/catalog/en/WE-FLEXHV)

[Wurth WE-FB transformers](https://www.we-online.com/catalog/en/WE-FB)

[Sumida 13324-T087, for LT8304](https://media.digikey.com/pdf/Data%20Sheets/Sumida%20PDFs/13324-T087_Spec.pdf)

# Notes on UC3843
Simulation model, UCC28C43_trans_unencrypted.lib, must be modified to be used in LTSPICE. In all 4 instances of .MODEL Sxxxx statements, replace VSWITCH with SW.
