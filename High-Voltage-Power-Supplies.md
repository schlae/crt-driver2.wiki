CRTs need high voltage to operate. This page collects ideas and information on how to design such a power supply.

# Ideas

* Flyback - numerous off the shelf solutions available, but does require gapped transformer which can be tricky to design
* Forward - non-gapped but will require an additional capacitor multiplier circuit
* Push Pull - same problem as Forward, more components required
* Boost converter into a Forward - odd approach but may allow use of off the shelf components and straight off the transformer. 24:1 easily attainable, so ~42V into the primary would work. 

# Power supply chips
[LT8304](https://www.analog.com/media/en/technical-documentation/data-sheets/8304fa.pdf) - Flyback controller/driver with no feedback network required

Custom MCU based solution

# Transformers
[Wurth FLEX-HV transformers](https://www.we-online.com/catalog/en/WE-FLEXHV)

[Wurth WE-FB transformers](https://www.we-online.com/catalog/en/WE-FB)

[Sumida 13324-T087, for LT8304](https://media.digikey.com/pdf/Data%20Sheets/Sumida%20PDFs/13324-T087_Spec.pdf)
