# Schematic Updates

- GPIO 33-37 cannot be used for other purpose when external PSRAM or Flash is used.
- Power Supply Requirments: 3.3V, 500mA (minimum)
- Use VDD_SPI to supply power to PSRAM/Flash (recommended)
- Inductor connected too VDD3P3 should be rated above 500mA
- When writing the firmware refer to chip powerup and resest timing section in schematic cheklist. Also refer USB, Strapping Pins and GPIO section.
- Add RC circuit to USB according to guidlines
- Add capacitors to VDD_SPI


# Layout Updates

- Refer to RF section of Schematic and PCB Layout and make suggested changes in the RF circuit
- change position of crytal oscillator capacitors and add ground planes and vias stitching.
- Most of the layout is correct just need changes in oscillator and capacitor placement
- No signal traces under crystal and no vias on clock trace
- Do not place inductors near crystal.

# RF Design

Trace Width: 0.015 mm  
Trace Spacing: 0.0152 mm

# USB 

Trace Width: 0.38 mm  
Trace Spacing: 0.9 mm  
Traget Impedance: 45.3800  
Differential Impedance: 90.2300

# Power

Current: 2A  
Trace Width (Internal): 2.6695 mm  
Trace Width (External): 1.0261 mm