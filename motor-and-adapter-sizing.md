## 1.) MOTOR SIZING :- 
We will be using only one DC motor in Subsystem 2 for crushing.
## REQUIRED FORMULAE :- 
### T = M x A x D /2
where;

T= Torque

M= Mass

A= Acceleration

D= Diameter
### REQUIRED INFORMATION :- 

| RATED RPM AT 12 V | RATED TORQUE IN Kg - Cm AT 12 V |
| - | - |
|1000 |0.12 |
|500 |0.25 |
|300 | 0.35|
| 200|0.5 |
| 150| 0.8|
|100 |1.2|
| 60| 2|
|30 | 4|
| 15| 8|
|10 | 12|
|3.5 | 30|
### CALCULATIONS :- 
Load mass= 50gm
 F = umg 
coefficient of friction between acrylic sheet and stone, u =0.3
f=0.3x0.05x9.81=0.14715 N
diameter of the disc=100mm
Torque= FD/2= 0.14715x0.1= 0.014715 Nm

 Safety factor= 1.5
 
Final Torque = 1.5 x 0.014715 = 0.0220725Nm
 
as we know ; 1 Nm = 10.1971kg - cm

 Therefore,
 
Torque in Kg-cm= 10.1971 x 0.0220725 = 0.22496 Kg-cm

 Now, by looking at the table we'll need a motor of 500 Rpm 



## 2). Adapter sizing
| Sl No. | Components | Quantity | Operating voltage | Current consumed |
|--------|------------|----------|-------------------|------------------|
|1| servo motor SG 90 |1| 5v|1x650=650mA|
|2| DC geared motor |1| 12V |300mA| 
|3| Arduino Mega2560 |1| 5-12V| 100mA |
|4| IR Sensor |3| 5V | 3x40=120mA |
|5| 2 channel relay |2| 5V | 2x80=160mA |
|6| ir size sensor|1| 5V| 40mA|

| 12V | 5V |
|-----|----|
| 300mA |1070 mA |

### Applying factor of safety :-
Safety factor = 1.2

|12V|5V|
|---|--|
|360mA|1284mA|

We can use a 12V adapter with the current rating of 0.5A and a 5V adapter with the current rating of 1.5A .