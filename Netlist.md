### Sample netlist file `inv.csim`
```spice
* This is an invertor

M0001 VDD IN001 OUT01 VDD PMOS		  ; This is the pull up network
M0002 OUT01 IN001 GND GND NMOS

* End of the file
```