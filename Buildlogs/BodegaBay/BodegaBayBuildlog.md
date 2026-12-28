Components: 

* CPU: AMD 9600X

* Mobo: Gigabyte MC13-LE1

* CPU Cooler: Dynatron A47 2U Cooler

* Ram: 2x G.Skill Flare X5 F5-6000J3636F16GX1-FX5 16GBx1

* Boot Drive: Kingston NV3 M.2 2280 1TB PCIe 4.0 x4

* Accelerator (GPU): Nvidia Blackwell PRO 2000

* Chassis: SilverStone RM23-502-MINI (with RMS07-20 Rails)

* PSU: Seasonic SSP-650RS

![Figure 1](https://github.com/ben8ding/homelab/blob/main/images/BodegaBay/IMG_4103.jpeg?raw=true)

Not pictured, Dynatron A47. See CinderCove.

Entire setup is essentially a desktop with concessions made to fit in a 2u form factor. A 4U server would be identical to a desktop except for the motherboard for BMC. Using consumer components also allows for more economical parts choices as a 5060ti 16gb is about half the price of a Blackwell 2000 for effectively comparable performance. 4U servers tend to have nicer rails too.

Motherboard manual lists slots as A0 A1 B0 B1 rather than A1 A2 B1 B2 but still prefers the 2nd and 4th slots furtherst from the CPU. Will not boot otherwise. 

![Figure 2](https://github.com/ben8ding/homelab/blob/main/images/BodegaBay/IMG_4091.jpeg?raw=true)

Blackwell PRO 2000 is the second best GPU for 2U chassis after the Blackwell PRO 4000 SFF (Citation Needed). Intake fan helps. To swap from the FH bracket to the HH bracket, you have to remove the two screws on the backplate closest to the IO side as the bracket hooks over them.

![Figure 3](https://github.com/ben8ding/homelab/blob/main/images/BodegaBay/IMG_4000.jpeg?raw=true)

![Figure 4](https://github.com/ben8ding/homelab/blob/main/images/BodegaBay/IMG_4001.jpeg?raw=true)

OS: Ubuntu Server 24.04 with ollama handling all LLM things.

