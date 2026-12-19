# Open Mac Psu


_an open solution to replacing faulty power supplies in macintosh se and se/30s_





<img width="2374" height="1298" alt="A render of the Open Mac Psu with components added" src="https://github.com/Toucan45/Open-Mac-Psu/blob/c904903699c3811e623d9930f33029a003f4f494/images/OPENpsu305.png" />


## Gerbers
Gerbers can be found [here](https://github.com/Toucan45/Open-Mac-Psu/tree/573422227fe0c304fcaa28862943a276e656f22d/Gerbers) or in the /gerbers directory. You may also edit and generate gerbers however you may please with the KiCad files. <br>
I personally found that JLCPCB provided the cheapest prices as of 2026, but I encourage you to check multiple places. 

## BOM


Here you can find a BOM for the different power supply variations : <br>
[Mouser BOM/Cart link](https://www.mouser.com/Tools/SavedCart/Share?AccessID=ede8b16457) <br>
[Mouser BOM for power cord](https://www.mouser.com/Tools/SavedCart/Share?AccessID=fe829de712) <br>
[Hitachi PSU bom xlsx file](https://github.com/Toucan45/Open-Mac-Psu/blob/32ab051dbc95035807b1feb3e86211b6a79a08f5/BOM/AppleBom.xlsx) <br>
[Astec PSU bom xlsx file](https://github.com/Toucan45/Open-Mac-Psu/blob/32ab051dbc95035807b1feb3e86211b6a79a08f5/BOM/AstecBom.xlsx) <br>
[SONY PSU bom xlsx file](https://github.com/Toucan45/Open-Mac-Psu/blob/32ab051dbc95035807b1feb3e86211b6a79a08f5/BOM/SonyBom.xlsx) <br>
[Power Cord bom xlsx file](https://github.com/Toucan45/Open-Mac-Psu/blob/32ab051dbc95035807b1feb3e86211b6a79a08f5/BOM/J1Cord.xlsx) </p>

IRM-60-12 and IRM-60-5 may be replaced with IRM-45-12 and IRM-45-5 to save $3-4 or if one part is out of stock. Even with the IRM 45 series, the PSU outputs more amps on each rail than the original PSU. 

_(12/16/26) DigiKey seems to have all 3 power supplies in stock_ <br>
The IRM power supplies seem to be sporadically in stock on mouser and digikey. If they are out of stock on your favorite part supplier, consider shopping around. The xlsx BOM files can be imported to any of your favorite part supplier(s). <br>
The LED and associated resistor is optional. You may also be able to re use the fuse(not fuse holder) and/or mains connector from your old power supply.  </p>

## Assembly


Assembly is pretty straight forward. You may be able to de solder the original mains connector from your old power supply and re use the fuse depending on the PSU manufacturer. Soldering things like the mains imput, fuse, led(optional), and output connector first is easiest. 

# Right to resale or reproduction
Any consumer, industry, or company has the right to edit, modify, reproduce, and resell any files assosciated with this project, including schematics, pictures, BOMs, and finalized PCBs. <br>
"The person who associated a work with this deed has dedicated the work to the public domain by waiving all of his or her rights to the work worldwide under copyright law, including all related and neighboring rights, to the extent allowed by law.
You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission." <br>
"The person who associated a work with this deed makes no warranties about the work, and disclaims liability for all uses of the work, to the fullest extent permitted by applicable law." </p>

## Open Source
This project, pictures, files, and anything associated with the project is certified open source hardware
<img alt="[OSHW] US002893 | Certified open source hardware | oshwa.org/cert" src="https://github.com/Toucan45/Open-Mac-Psu/blob/141ef3bd8c55facf2453d51d541ba5527bc4290a/images/certification-mark-US002893-stacked(1).png" />

