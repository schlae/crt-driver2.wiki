Cathode ray tubes require a (typically 6.3V) filament supply.

# Requirements

1. >1KV isolation voltage when the cathode is driven to a high negative voltage
2. 6.3V AC or DC
3. 0.6A output current (typical)

# Ideas

Could use forward converter topology with toroidal transformer.

Integrated 2nd winding into a Flyback to ~8V, then use a LM317 or like to do the final voltage?

Entire 2nd flyback transformer? Expensive but easy off the shelf components. Standard 12V->12V design would be fine with a modified duty cycle.


