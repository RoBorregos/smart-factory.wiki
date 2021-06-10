# Cobot's Safety

## Overview

### Actual state
The connections are investigated, they are continue in progress.
### Functionality
The main propose of this circuit is the connections of the safety module of the PLC of the Cobot

### Stop Emergeny PL d, e / SIL 2, 3
**Hardware**
| Component | N.°|  Reference| Not3 |
| -- | -- | -- | --|
CPU 1215FC DC/DC/RLY | 1 | 6ES7215-1HF40-0XB0 |From FW4.2
SM 1226 F-DI8 / 16xDC24V |1 |6ES7226-6BA32-0XB0|
SM 1226 F-DQ 4xDC24V|1 |6ES7 226-6DA32-0XB0|
Encapsulated pushbutton (NO)|1 |3SU1100-0AB40-1BA0 |Green, conexion by screw
Encapsulated pushbutton (NO)|1| 3SU1100-0AB40-1BA0| Blue, conexion by screw
Encapsulated pushbuttono (NC)|1| 3SU1100-0AB20-1CA0 |Red, conexion by screw
E-button (NC)|1| 3SU1100-1HB20-1CF0
2 NC pE-button|1 |3SU1400-1AA10-1CA0
Conectors| 2 |3RT2015-2BB42

**Software**
| Component | N.°|  Reference| Note |
| -- | -- | -- | --|
TEP 7 Basic V15| 1 |6ES7822-0AA05-0YA5| or well, STEP 7 Professional V15
STEP 7 Safety Basic| 1| 6ES7833-1FB15-0YA5| Or well, STEP 7 Safety 
V15|| | Advanced V15

**Wiring**

![image_2021-05-05_192839](https://user-images.githubusercontent.com/63430087/117225508-17df8d80-add8-11eb-800f-990f93ed27f2.png)

**Flow diagram**

![image_2021-05-05_192941](https://user-images.githubusercontent.com/63430087/117225568-3cd40080-add8-11eb-8c17-31086a5efb56.png)

## Additional modifications and improvements
The follow step, is connect everything and make test.
## Reference and support links
[Manual Safety PLC siemens 1200](https://support.industry.siemens.com/cs/document/109478932/safety-applications-with-s7-1200-fc-cpu?dti=0&lc=en-WW)

