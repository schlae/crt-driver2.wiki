Welcome to the crt-driver2 wiki! See the sidebar links for details on each component of the design.

# Purpose

This project is a refresh of my old [crt-driver](https://github.com/schlae/crt-driver) designs. They were originally designed around a CCFL transformer and numerous other parts that have become obsolete. The old design had a number of shortcomings that the new design should address.

The goal is to design a board to drive 2", 3", and 5" CRTs that are commonly used in old radio, test, and radar equipment. With modifications, the same circuits could be used to drive larger CRTs or other specialty CRTs such as Radechons, Monoscopes, storage tubes, and even Williams tube memories.

# Design Approach

The previous design used a grounded-grid approach to achieve higher video bandwidths at the expense of deflection speed and power dissipation. It required a high current 1KV power supply and deflection amplifiers that could level-shift the input signal up to the high positive acceleration voltage.

The new design approach is to set the average deflection plate voltages at zero so that they can be directly driven by medium-voltage amplifiers (+/- 100V or so) at higher bandwidths. This requires that the cathode be driven to a high negative voltage (-1KV or more) which implies a level-shifted video amplifier and a filament voltage supply with a high isolation voltage requirement.

Focus voltage can still be derived from a simple voltage divider.

The main high voltage supply still has a very tight ripple voltage requirement, since noise on this supply will blur the electron beam or add undesirable  artifacts on the screen.

A post-deflection power supply may also be designed for tubes that require it.