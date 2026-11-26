DX200 MAINTENANCE MANUAL 

DX200 MAINTENANCE MANUAL

(Volume 1)

• Upon receipt of the product and prior to initial operation, read these instructions below thor- oughly, and retain for future reference.

• This instruction consists of “Volume 1” and “Volume 2”.

MOTOMAN INSTRUCTIONS

MOTOMAN-□□□ INSTRUCTIONS DX200 INSTRUCTIONS DX200 OPERATOR’S MANUAL (for each purpose) DX200 MAINTENANCE MANUAL (Volume1)(Volume2)

The DX200 operator’s manual above corresponds to specific usage. Be sure to use the appropriate manual. The DX200 maintenance manual above corresponds consists of “Volume1” and “Volume2”.

MANUAL NO. RE-CHO-A113 14

Volume 1

MANDATORY

• This manual explains maintenance procedures of the DX200 system. Read this manual carefully and be sure to understand its contents before handling the DX200.

• General items related to safety are listed in Chapter 1: Safety of the DX200 INSTRUCTIONS. To ensure correct and safe operation, carefully read the DX200 Instructions before reading this manual.

CAUTION

• Some drawings in this manual are shown with the protective covers or shields removed for clarity. Be sure all covers and shields are replaced before operating this product.

• The drawings and photos in this manual are representative examples and differences may exist between them and the delivered product.

• YASKAWA may modify this model without notice when necessary due to product improvements, modifications, or changes in specifications. If such modification is made, the manual number will also be revised.

• If your copy of the manual is damaged or lost, contact a YASKAWA representative to order a new copy. The representatives are listed on the back cover. Be sure to tell the representative the manual number listed on the front cover.

• YASKAWA is not responsible for incidents arising from unauthorized modification of its products. Unauthorized modification voids your product’s warranty.

ii

Notes for Safe Operation

Read this manual carefully before maintenance or inspection of the DX200.

In this manual, the Notes for Safe Operation are classified as “DANGER”, “WARNING”, “CAUTION”, “MANDATORY”, or “PROHIBITED”.

DANGER

Indicates an imminent hazardous situation which, if not avoided, could result in death or serious injury to personnel.

WARNING

Indicates a potentially hazardous situation which, if not avoided, could result in death or serious injury to personnel.

CAUTION

Indicates a potentially hazardous situation which, if not avoided, could result in minor or moderate injury to personnel and damage to equipment. It may also be used to alert against unsafe practices.

MANDATORY

Always be sure to follow explicitly the items listed under this heading.

PROHIBITED

Must never be performed.

Even items described as “CAUTION” may result in a serious accident in some situations.

At any rate, be sure to follow these important items.

NOTE To ensure safe and efficient operation at all times, be sure

to follow all instructions, even if not designated as “DAN- GER”, “WARNING” and “CAUTION”.

iii

WARNING

• Before operating the manipulator, check that servo power is turned off when the emergency stop buttons on the front door of the DX200 and programing pendant are pressed. When the servo power is turned off, the SERVO ON LED on the programing pendant is turned off. Injury or damage to machinery may result if the emergency stop circuit cannot stop the manipulator during an emergency. The manipulator should not be used if the emergency stop buttons do not function. Fig. : Emergency Stop Button

• Once the emergency stop button is released, clear the cell of all items which could interfere with the operation of the manipulator. Then turn the servo power ON. Injury may result from unintentional or unexpected manipulator motion. Fig. : Release of Emergency Stop

TURN

• Observe the following precautions when performing teaching operations within the P-point maximum envelope of the manipulator: – Be sure to use a lockout device to the safeguarding when going inside. Also, display the sign that the operation is being performed inside the safeguarding and make sure no one closes the safeguarding. – View the manipulator from the front whenever possible. – Always follow the predetermined operating procedure. – Keep in mind the emergency response measures against the manipulator’s unexpected motion toward you. – Ensure that you have a safe place to retreat in case of emergency. Improper or unintended manipulator operation may result in injury.

• Confirm that no person is present in the P-point maximum envelope of the manipulator and that you are in a safe location before: – Turning on the power for the DX200. – Moving the manipulator with the programming pendant. – Running the system in the check mode. – Performing automatic operations. Injury may result if anyone enters the working envelope of the manipulator during operation. Always press an emergency stop button immediately if there are problems. The emergency stop button is located on the right of the front door of the DX200 and programing pendant.

iv

CAUTION

• Perform the following inspection procedures prior to conducting manipulator teaching. If problems are found, repair them immediately, and be sure that all other necessary processing has been performed.

– Check for problems in manipulator movement.

– Check for damage to insulation and sheathing of external wires.

• Always return the programming pendant to the hook on the DX200 cabinet after use.

The programming pendant can be damaged if it is left in the P-point maximum envelope of the manipulator, on the floor, or near fixtures.

• Read and understand the Explanation of Warning Labels in the DX200 Instructions before operating the manipulator.

Definition of Terms Used Often in This Manual

The MOTOMAN manipulator is the YASKAWA industrial robot product.

The MOTOMAN usually consists of the controller, the programming pendant, and supply cables.

In this manual, the equipment is designated as follows.

Equipment Manual Designation DX200 Controller DX200

DX200 Programming Pendant Programming Pendant

Cable between the manipulator and the controller

Manipulator cable

v

Descriptions of the programming pendant keys, buttons, and displays are shown as follows:

Equipment Manual Designation

Programming Pendant

Description of the Operation Procedure

In the explanation of the operation procedure, the expression “Select • • • ” means that the cursor is moved to the object item and the SELECT key is pressed, or that the item is directly selected by touching the screen.

Registered Trademark

In this manual, names of companies, corporations, or products are trademarks, registered trademarks, or brand names for each company or corporation. The indications of (R) and TM are omitted.

Character Keys /Symbol Keys

The keys which have characters or its symbol printed on them are denoted with \[ \]. ex. \[ENTER\] Axis Keys /Numeric Keys

\[Axis Key\] and \[Numeric Key\] are generic names for the keys for axis operation and number input. Keys pressed simultaneously

When two keys are to be pressed simultaneously, the keys are shown with a “+” sign between them, ex. \[SHIFT\]+\[COORD\] Displays The menu displayed in the programming

pendant is denoted with { }. ex. {JOB}

vi

Explanation of Warning Labels

DANGER

• The label described below is attached to the manipulator.

Observe the precautions on the warning labels.

Failure to observe this caution may result in injury or damage to equipment.

Fig. : Warning Labels

WARNING Label A:

WARNING Label B: WARNING

WARNING

Moving parts

Do not enter may cause

robot injury

work area.

• The following warning labels are attached to DX200.

Observe the precautions on the warning labels.

Failure to observe this warning may result in injury or damage to equipment.

Fig. : Location of Warning Labels

Internal Breaker

WARNING

WARNING

WARNING

High Voltage Do not open the door with power ON.

High Voltage Do not ope the cover.

May cause electric shock. Ground the earth terminal based on local and national electric code.

WARNING

High Voltage Do not ope the cover.

WARNING

May cause electric shock. Ground the earth terminal based on local and national electric code.

vii

Contents

Volume 1

1 Equipment Configuration................................................................................................................. 1-1

1.1 Arrangement of Units and Circuit Boards ..........................................................................1-1

1.1.1 Arrangement.........................................................................................................1-1 1.1.1.1 Small-Capacity DX200 Controller............................................................1-1 1.1.1.2 Medium and Large-Capacity DX200 Controller.......................................1-2

1.2 Power Flow ........................................................................................................................ 1-3

1.3 Signal Flow ........................................................................................................................ 1-4

2 Security System .............................................................................................................................. 2-1

2.1 Protection Through Security Mode Settings ......................................................................2-1

2.1.1 Security Mode....................................................................................................... 2-1 2.1.1.1 Changing the Security Mode ...................................................................2-6

2.1.2 User ID.................................................................................................................. 2-9 2.1.2.1 Changing a User ID.................................................................................2-9

2.1.3 Main CPU CF-ID.................................................................................................2-11

3 Inspections......................................................................................................................................3-1

3.1 Regular Inspections ........................................................................................................... 3-1

3.2 DX200 Inspections............................................................................................................. 3-2

3.2.1 Checking if the Doors are Firmly Closed ..............................................................3-2

3.2.2 Checking for Gaps or Damage in the Sealed Construction Section.....................3-2

3.3 Cooling Fan Inspections ...................................................................................................3-3

3.4 Emergency Stop Button Inspections..................................................................................3-6

3.5 Enable Switch Inspections ................................................................................................. 3-6

3.6 Battery Inspections ............................................................................................................ 3-7

3.7 Power Supply Voltage Confirmation ..................................................................................3-7

3.8 Open Phase Check............................................................................................................3-8

4 Preparation before Replacing Parts................................................................................................4-1

4.1 Creating a Check Program ................................................................................................4-3

5 Replacing Parts............................................................................................................................... 5-1

5.1 Replacing DX200 Parts......................................................................................................5-1

5.1.1 Replacing Parts of the CPU Unit ..........................................................................5-3 5.1.1.1 Replacing the Battery .............................................................................. 5-4 5.1.1.2 Replacing the CPU circuit board (JANCD-YCP21-E)..............................5-5

viii

Contents

5.1.1.3 Replacing the YPS Unit (JZNC-YPS21-E) .............................................. 5-6 5.1.1.4 Replacing the Machine Safety CPU circuit board (JANCD-YSF21-E) .... 5-7 5.1.1.5 Replacing the Robot I/F circuit board (JZNCD-YIF01- ☐ E) .................... 5-8 5.1.1.6 Replacing the Universal I/O Unit (JANCD-YIO21-E)............................. 5-12 5.1.1.7 Replacing the Power ON Unit (JZRCR-YPU5 ⃞-Δ).............................. 5-13 5.1.1.8 Replacing the Brake Circuit Board (JANCD-YBK21-3E)....................... 5-14 5.1.1.9 (JANCD-YSF22 Replacing the Machine ☐ -E)............................................................................5-16 Safety Logic Circuit board 5.1.2 Replacing the Amplifier Module.......................................................................... 5-17

5.1.3 Replacing the Converter (SRDA-COA ☐ A21 ☐ -E) ........................................... 5-20

5.1.4 Replacing the Major Axes Control Circuit Board (SRDA-EAXA21A).................. 5-22

5.1.5 Checking and Replacing Fuses.......................................................................... 5-23 5.1.5.1 Power ON Unit ...................................................................................... 5-23 5.1.5.2 Universal I/O Circuit Board.................................................................... 5-24 5.1.5.3 Machine Safety Logic Circuit Board ...................................................... 5-25 5.1.5.4 Brake Circuit Board ............................................................................... 5-26 5.1.5.5 Major Axes Control Circuit Board.......................................................... 5-27

5.1.6 Interior Circulation Fan ....................................................................................... 5-28 5.1.6.1 Replacing the Interior Circulation Fan................................................... 5-28 5.1.6.2 Replacing the Backside Duct Fan ......................................................... 5-30

5.1.7 Replacing the Capacitor Module ........................................................................ 5-31

5.2 DX200 Parts List.............................................................................................................. 5-32

5.3 Supplied Parts List........................................................................................................... 5-35

5.4 Recommended Spare Parts ............................................................................................ 5-36

6 Operations After Replacing Parts ................................................................................................... 6-1

6.1 Home Position Calibration ................................................................................................. 6-3

6.1.1 Home Position Calibration .................................................................................... 6-3

6.1.2 Calibrating Operation............................................................................................ 6-4 6.1.2.1 Registering All Axes at One Time ........................................................... 6-4 6.1.2.2 Registering Individual Axes..................................................................... 6-6 6.1.2.3 Changing the Absolute Data ................................................................... 6-7 6.1.2.4 Clearing Absolute Data ........................................................................... 6-8

6.1.3 Manipulator Home Position .................................................................................. 6-9

6.2 Position Deviation Check Using the Check Program....................................................... 6-10

6.3 Checking of the Check Program...................................................................................... 6-11

6.3.1 Motion of the Check Program............................................................................. 6-11

6.3.2 Checking of the Check Program......................................................................... 6-11

6.3.3 Home Position Data Correction.......................................................................... 6-12

6.4 Setting the Second Home Position (Check Point) ..........................................................6-13

ix

Contents

6.4.1 Purpose of Position Check Operation.................................................................6-15

6.4.2 Procedure for the Second Home Position Setting (Check Point) .......................6-17

6.4.3 Procedure after the Alarm...................................................................................6-18

7 System Diagnosis ........................................................................................................................... 7-1

7.1 System Version.................................................................................................................. 7-1

7.2 Manipulator Model ............................................................................................................. 7-1

7.3 Input/Output Status ............................................................................................................ 7-2

7.3.1 Universal Input...................................................................................................... 7-2 7.3.1.1 Universal Input Window...........................................................................7-2 7.3.1.2 Universal Input Simple Window...............................................................7-2

7.3.2 Universal Output ................................................................................................... 7-3 7.3.2.1 Universal Output Window ........................................................................ 7-3 7.3.2.2 Universal Output Simple Window............................................................7-3 7.3.2.3 Modifying the Output Status .................................................................... 7-4

7.3.3 Specific Input ........................................................................................................ 7-5 7.3.3.1 Specific Input Window ............................................................................. 7-5 7.3.3.2 Specific Input Simple Window ................................................................. 7-5

7.3.4 Specific Output ..................................................................................................... 7-6 7.3.4.1 Specific Output Window .......................................................................... 7-6 7.3.4.2 Specific Output Simple Window ..............................................................7-6

7.3.5 RIN Input ..............................................................................................................7-7 7.3.5.1 RIN Input Window....................................................................................7-7

7.3.6 Signal Number Search..........................................................................................7-8 7.3.6.1 Direct Search on the Universal/Specified Input/Output Window .............7-8 7.3.6.2 Search from the Menu.............................................................................7-9

7.3.7 Relay Number Search ........................................................................................ 7-11 7.3.7.1 Direct Search on the Universal/Specified Input/Output Window ...........7-11 7.3.7.2 Search from the Menu...........................................................................7-12

7.3.8 Modification of the Signal Name.........................................................................7-14 7.3.8.1 Direct Modification on the Universal/Specified Input/Output Window....7-14 7.3.8.2 Modification from the Menu ................................................................... 7-15

7.4 System Monitoring Time Display .....................................................................................7-16

7.4.1 System Monitoring Time Display Window ..........................................................7-16

7.4.2 Individual Window of the System Monitoring Time Display ................................7-17

7.4.3 Clearing the System Monitoring Time Display....................................................7-18

7.5 Alarm History ................................................................................................................... 7-19

7.5.1 Alarm History Window ........................................................................................ 7-19

7.5.2 Change the Listing Order of Alarm History.........................................................7-20

x

Contents

7.5.3 Alarm History Detailed Information Window ....................................................... 7-20

7.5.4 Clearing the Alarm History.................................................................................. 7-22

7.6 I/O Message History ........................................................................................................ 7-23

7.6.1 I/O Message History Window ............................................................................. 7-23 7.6.1.1 Search...................................................................................................7-23

7.6.2 Clearing the I/O Message History....................................................................... 7-24

7.7 Position Data When Power is Turned ON/OFF ............................................................... 7-25

7.7.1 Power ON/OFF Position Window ....................................................................... 7-25

7.8 Current Position ............................................................................................................... 7-26

7.8.1 Current Position Window .................................................................................... 7-26

7.9 Servo Monitoring.............................................................................................................. 7-27

7.9.1 Servo Monitor Window ....................................................................................... 7-27 7.9.1.1 Changing the Monitor Items .................................................................. 7-28 7.9.1.2 Clearing Maximum Torque Data ........................................................... 7-30

7.10 The State of the Robot Drop Tolerance Error................................................................ 7-31

7.10.1 Check the Robot Drop Tolerance..................................................................... 7-31

7.10.2 Display of the Drop Value Number Window ..................................................... 7-31

7.10.3 Display of the Drop Value Check Window........................................................ 7-32

7.10.4 Clear the Times of the Drop Value Number ..................................................... 7-33

8 Alarm...............................................................................................................................................8-1

8.1 Outline of Alarm................................................................................................................. 8-1

8.2 Alarm Display..................................................................................................................... 8-2

8.2.1 Displaying and Releasing Alarm........................................................................... 8-2 8.2.1.1 Releasing Alarms .................................................................................... 8-2

8.2.2 Special Alarm Display........................................................................................... 8-3

8.3 Display of Alarm Details .................................................................................................... 8-5

8.3.1 Parameter.............................................................................................................8-5

8.3.2 Display of Alarm Detail Window .......................................................................... 8-5

8.3.3 Transition of Alarm Detail Window ....................................................................... 8-7

8.4 Alarm Message List ........................................................................................................... 8-8

9 Error ............................................................................................................................................... 9-1

9.1 Error Message ................................................................................................................... 9-1

9.1.1 System and General Operation............................................................................ 9-2

9.1.2 Editing .................................................................................................................. 9-5

xi

Contents

9.1.3 Job Defined Data .................................................................................................. 9-9

9.1.4 External Memory Equipment ..............................................................................9-13

9.1.5 Concurrent I/O .................................................................................................... 9-18

9.1.6 Maintenance Mode ............................................................................................. 9-19

9.2 Particular Error Message .................................................................................................9-21

9.2.1 Message.............................................................................................................9-21 9.2.1.1 Fatal Error .............................................................................................9-21 9.2.1.2 Application Transaction Error ................................................................ 9-22 9.2.1.3 Other Errors........................................................................................... 9-23

9.2.2 When the Error is Indicated ................................................................................9-24 9.2.2.1 Fatal Error .............................................................................................9-24 9.2.2.2 Application Transaction Error ................................................................ 9-24 9.2.2.3 Other Errors........................................................................................... 9-24

10 Job Data Simplified Restoration Function...................................................................................10-1

10.1 Outline ........................................................................................................................... 10-1

10.2 Job Data Restoration ..................................................................................................... 10-2

10.2.1 How to Check Job Data Inconsistent Status.....................................................10-2

10.2.2 Job Data Restoration Method...........................................................................10-4 10.2.2.1 In Case Same Position data is Chained..............................................10-4 10.2.2.2 In Case Not-Registered Position data is Chained ...............................10-7 10.2.2.3 In Case Not-Chained Position Data Exists........................................10-10

10.3 If Fail in Simplified Restoration ....................................................................................10-12

10.3.1 Rechecking Job Data......................................................................................10-12

10.3.2 If Data Inconsistency Alarm Occurs Again .....................................................10-13

10.4 Related Parameters ..................................................................................................... 10-14

10.5 Specific Output Signal..................................................................................................10-14

11 LED Indicator on Circuit Board....................................................................................................11-1

11.1 LED Indicator on YCP 21 Circuit Board.........................................................................11-2

11.2 LED Indicator on Robot I/F Circuit Board.......................................................................11-3

11.3 7 SEG-LED Indicator .....................................................................................................11-4

11.3.0.1 7 SEG-LED Indicator Status (1-digit indication) of Each Unit at Error Occurrence ................................................................................... 11-5 11.3.0.2 7 SEG-LED Indicator Status (4 digit-indication) of Each Unit at Error Occurrence ................................................................................... 11-6

11.4 LED Indicator ................................................................................................................. 11-9

12 Program Upload Function ........................................................................................................... 12-1

12.1 About Program Upload Function....................................................................................12-1

xii

Contents

12.1.1 When the System Program is Required ........................................................... 12-1

12.1.2 Applicable Version............................................................................................ 12-1

12.2 Program Upload Procedure ........................................................................................... 12-2

12.2.1 Preparation of Compact Flash.......................................................................... 12-2 12.2.1.1 Uploading............................................................................................12-2

12.3 Restoration Procedure 1 (Writing the Program) ............................................................ 12-4

12.3.1 Determining Failure of Compact Flash............................................................. 12-4

12.3.2 Preparation of Compact Flash for YCP21 ........................................................ 12-4

12.3.3 Preparation of Compact Flash for Wiring the Program..................................... 12-4

12.3.4 Writing the System Program............................................................................. 12-5

12.4 Restoration Procedure 2 (Loading the Batch Data)....................................................... 12-6

12.4.1 When the Batch Data is "CMOS.BIN" .............................................................. 12-6

12.4.2 When the Batch Data is "CMOSBK.BIN".......................................................... 12-8

12.5 In Case of the Compact Flash Failure ......................................................................... 12-10

12.5.1 Preparation of Compact flash for YCP21 ....................................................... 12-10

12.5.2 Program Upload ............................................................................................. 12-10

12.5.3 Backup the Batch Data................................................................................... 12-10

13 Trouble Shooting When Alarm is not Displayed ......................................................................... 13-1

Alarm List ............................................................................................................................ Alarm List-1

Alarm Number (0000 to 0999) .................................................................................. Alarm List-1

Alarm List ........................................................................................................................ Alarm List-187

Alarm Number (1000 to 1999) .............................................................................. Alarm List-187

Volume 2

Alarm List ........................................................................................................................ Alarm List-410

Alarm Number (4000 to 4999) .............................................................................. Alarm List-410

xiii

1 Equipment Configuration 1.1 Arrangement of Units and Circuit Boards

1 Equipment Configuration

The DX200 is comprised of individual units and modules (circuit boards). Malfunctioning components can generally be easily repaired after a failure by replacing a unit or a module. This section explains the configuration of the DX200 equipment.

SUPPLE -MENT

For the models not described in this manual, refer to the DX200 instructions supplement.

1.1 Arrangement of Units and Circuit Boards

1.1.1 Arrangement

The arrangements of units and circuit boards in small-capacity, medium- capacity, and large-capacity DX200s are shown.

1.1.1.1 Small-Capacity DX200 Controller

Fig. 1-1: Configuration for Small Capacity

Brake control circuit board

Amplifier module

CPU unit

1-1 Major Backside duct fan 4715MS-22T-B50-B00

Machine safety CPU circuit board JANCD-YSF21-E

axes control circuit board SRDA-EAXA21A

Machine safety I/O logic circuit board JANCD-YSF22 -E

Machine safety terminal block circuit board JANCD-YFC22-E

Universal I/O circuit board

A

AInside Controller Inside Controller Front Door Inside View

Model DX200

MA1440 ERER-MA1440/MH12-A00

MH12

Robot I/F circuit board JANCD-YIF01-2E

JANCD-YBK21-3E

(Refer to the table 5-3)

JANCD-YIO21-E

JZRCR-YPU51-1

4715MS-22T-B50-B00 Regenerative resistor

Sectional View A-A' Back View

JZNC-YRK21-1E Emergency Control power stop button supply unit

NF32-SVF

Power ON unit

Front View

HW1B-V404R

JZNC-YPS21-E

Breaker

Capacitor module SRDA-CUA492AA SRDA-CUA662AA(Before middle of 2015）

Internal air circulation fan

Converter SMVK500W12R5J/R0.A6102A SMVK500W6R0J A6103(Before middle of 2015)

SRDA-COA12A21A-E SRDA-COA30A21B-E(Before middle of 2015)

1 Equipment Configuration 1.1 Arrangement of Units and Circuit Boards

1.1.1.2 Medium and Large-Capacity DX200 Controller

Fig. 1-2: Configuration of Medium and Large Capacity DX200 -A Controller (Standard)

Backside duct fan4715MS-22T-B50-B00 Machine safety I/O logic circuit board

JANCD-YSF22 -E

Machine terminal JANCD-YFC22-E

block safety circuit board

JANCD-YIF01-2E Robot circuit board I/F Universal I/O Amplifier module circuit board CPU unit JANCD-YIO21-E

JZNC-YRK21-1E

Control power AABack View

Front View

1-2

(Refer to the table 5-3)

Emergency stop XW1E-BV404MR button

supply unit JZNC-YPS21-E

Breaker NF32-SVF

Power ON unit JZRCR-YPU51-1

Capacitor module SRDA-CUA133AA

Regenerative resistor SMVK500W2R0J A5978

Converter SRDA-COA30A21B-EHeat exchanger TCSIP-16A4Y-0C

Inside Controller Sectional View A-A'

Inside Controller

Front Door Inside View Model DX200

MS210 ERER-MS210/MH225-A00 MH225

MS165 ERER-MS165/MH180-A00 MH180

1 Equipment Configuration 1.2 Power Flow

1.2 Power Flow

DX200 Robot Controller

Circuit breaker Power supply unit

Heat Excharnger JZRCR-YPU51-1 CN601 1KM

CN602 Fan Fan 1Z

CN608

FanFanFan

CN610

1,2FU

CN612 CN611

3,4FU CN606

AC200V φ1

CN603

CN605 CN604

AC200V φ1

JARCR-YPC21-1

CN607

CPS unit JZNC-YPS21-E

Machine terminal block safety board

JANCD-YBB21-E

BRK1-9

Manipulator

CN521

External axes

CNAX CNAX

1-3

Machine I/O logic board safety Universal I/O board

\+24V1

JANCD-YSF22 CN218 -E

JANCD-YIO21-E

JANCD-YFC22-E

Back board

CPU board

JANCD-YSF24-E

Machine CPU board

safety CN403

CN405 CN400

Robot board

I/F PN

CN303 CN306 CN307

CN308 CN309

AC200V φ1

\+24V3 +24V1,+24V2 +24V1,+24V2

\+5V

A NCANCCN151

CN216

CN152

CN153 CN154

\+24V1,+24V2

CN155 CN156 CN157

CN158 CN159

CN215

CN5

\+24V2 CN104 CN105 CN106

CN217

CN213

CN219

CN219

CN211

CN212

TB221

k clobl animreTCN214 CPU unit JZNC-YRK21-1E

JANCD-YCP21-E 1NC11/01NCCNB CNC

JANCD-YSF21-E

JANCD-YIF01-□E

2 NCCN113

PCI board raiser JANCD-YBB22-E

4 NCB 3NCCN107 CN103

Machine optional CNB I/O safety CNC

Machine terminal block safety board

CN102

board

CN101

(Opt.)

CN220

1NC2 NCJANCD-YFC24-E CN220TB222 l

ainmreTk colb6 NCE

ICPNCCN201

Brake board JANCD-YBK21-3E CN404

CN402 CN401 CN202

CN203

Major axes control board

SRDA-EAXA21A

Converter

CN555 CN513

Servo Capacitor Module

Motor

CN509 CN510 Functional boardsafety CN501

CN502

CN503

Servo Motor

CN504

PG5V CN505

BAT

CN506

External control board axes CN559 x xxPNCCN110

CN510 +24V1

CN554

CN557 CN551CN511

CN507

CN114

CN251

CN508

CN531

CN532

CN533

CN582 CN583 CN534 CN581 CN584

CN535

CN536

\+17V,5V

CN553

CN558

B A

CN552 CN552 CN556

PN Servo

AMP module

Motor

Servo JANCD-YSF25-E(Opt.)

CN582

CN583 Motor CN581 CN584 CN250

XBNCX BNCServo 3 NCMotor

CN537

CN538

CN522Servo Motor CN515 CN516

CN582 CN583 CN581 CN584

Servo

CN582

CN583 Motor CN581 CN584

CN582 CN583 CN581 CN584

PG5V

\+24V1

PG5V

PG5V

PG5V

SGDR-EFBA\*\* CN582

CN583 +24V1 CN581 CN584

DC/DC

CN582 CN583 CN581 CN584

CN582 CN583 SRDA-EAXB21A CN581 CN584

Servo Motor

CN582 CN583 CN581 CN584

Servo Motor

CN523 CN524

1 Equipment Configuration 1.3 Signal Flow

1.3 Signal Flow

DX200 Robot Controller

Powe supply unit JZRCR-YPU51-1

CN601 1KM

CN602

1Z

1,2FU3,4FU

CN605

JARCR-YPC21-1

CN604

JANCD-YIO21-E

JZNC-YPS21-E

CPU board JZNC-YRK21-1E

Back board JANCD-YBB21-E

CPU board JANCD-YCP21-E

Machine safety CPU board JANCD-YSF21-E

Robot I/F board JANCD-YIF01-□E

PCI raiser board JANCD-YBB22-E

External axes control board

1-4

Emergency

CN608

stop button

CN610 CN612 CN611

CN606

CN603

CN607

Universal I/O(DIx8,DOx8)

(For Teaching Pendant)

PWM1

PWM2

PWM3

PWM4

PWM5

PWM6 Machine PPESP,PPDSW PBESP

I/O logic board safety JANCD-YSF22 -E MODE1,MODE0,HOLD

CN218

Universal I/O board

CN303

A NCA

NCCN306

Universal I/O(DIx8,DOx8) CN307

CN308

Universal I/O(DIx12,DOx12) CPS unit

MCON,MCONFB CN309

Universal I/O(DIx12,DOx12)

ALMIN1,3-5 CN151

CN152

FANCTL1-3

SFRON1-4 CN216 KMMB1-4

CN217

Machine safety termnal block board

JANCD-YFC22-E

CN153

CN154

CN213

CN219

CN219

CN155

CN156

CN157 CN158 SAFF EXESP EXDSW SSP FST TB221 k colbl animreTEXSVON SYSRUN CN159

CN214

AXOUT1-2

CN215

OT1,SHOCK,LAMP

CN5

CNB CNB CNC

CNC Mchine safety terminal block board

CN104

CN105

CN220

JANCD-YFC24-E CN220TB222 l

animreTEXHOLD,EXSVON AXDIN1-6,AXDIN\_COM AXIN1-2,AXIN\_COM

Ethernet(10BASE-T/100BASE-TX)

CN211

CN212

PPESP ONEN1-4 GSIN1-2 PBESP BON,BONFB,SHOCK AXDIN1-6,AXDIN\_COM GSOUT1-2 GSEDM1-2 AXIN1-2,AXIN\_COM AXOUT1-2

OT2-4

ALMIN2

1NC1

1/01NCCN107

k colbXIN1-8 XOUT1-8 XEDM1-8 CN101

CN106

Brake board

CN403

CN405 CN400

Converter

Manipulator

2 NCCN113

4 NCB 3NCCN103 CN102

Machine optional board

I/O safety (Opt.)

JANCD-YSF24-E

6 NCE

ICPNCCN201 JANCD-YBK21-3E

CN404

CN402

CN401

CN202

Major axes control board CN203

SRDA-EAXA21A

CN555

CN559

CN513

CN554

CN557 x xxPNCCN510

CN551 CN110

CN511

CN507

CV I/F

CN553

CN558

Servo Motor

CN521 +24V1,+24V2

CN509

B A

CN552 CN552 CN556

CN510

Servo Motor

CN114

Servo Motor CN501

Servo

CN251

Motor

CN502

Servo Motor

CN503

Servo Motor

CN504

PG5V

1NCCN505

BAT

OT1 SHOCK,LAMP

CN506

2 NCPG×6,

CN508

External axes

SRDA-EAXB21A

Servo Motor

CN531

PWM7

CN532

PWM8

Servo

CN533

PWM9

Motor

CN582 CN583 CN534

PG7

CN581 CN584

Servo

CN535

PG8

Motor

CN536

PG9

CNAX CNAX

AMP module Functional safety board JANCD-YSF25-E(Opt.)

CN582 CN583 CN581 CN584

3 NCCN250

X BNCX BNCCN537

CN538

CN522CN515

CN516

CN582 CN583 CN581 CN584

CN582 CN583 CN581 CN584

CN582 CN583 CN581 CN584

CN582

CN583 +24V1

CN581 CN584

DC/DC

CN582 CN583 CN581 CN584

CN582 CN583 CN581 CN584

CN582 CN583 CN581 CN584

CN523

CN524

OT2

OT3

OT4

2 Security System 2.1 Protection Through Security Mode Settings

2 Security System

2.1 Protection Through Security Mode Settings

The DX200 modes setting are protected by a security system. The system allows operation and modification of settings according to operator clearance. Be sure operators have the correct level of training for each level to which they are granted access.

2.1.1 Security Mode

There are five security modes “operation mode, editing mode, management mode, safety mode and one time manage mode”. Editing mode, management mode and safety mode require a user ID. For the editing mode and the management mode, the user ID should be 4 or more and 16 or less characters with number(s) and symbol(s). As for the safety mode, it should be 9 or more and 16 or less characters with number(s) and symbol(s).

(Significant numbers and symbols: “0 to 9”, “-”, “.”.)

Operating the one time manage mode requires to enter the security code, which is issued by YASKAWA sales representative.

Table 2-1: Security Mode Descriptions

Security Mode Explanation Operation Mode This mode allows basic operation of the robot (stopping,

starting, etc.) for people operating the robot work on the line.

Editing Mode This mode allows the operator to teach and edit jobs and

robot settings.

Management Mode

2-1 This mode allows those authorized to set up and maintain robot system: parameters, system time and modifying user IDs. Safety Mode This mode allows the operator to setup the safety function,

and able to edit the files related to the safety function. When the optional function “functional safety” is valid, the security is changed to the safety mode to edit the some files, such as the tool file. Refer to “DX200 OPTIONS INSTRUCTIONS FOR FUNCTIONAL SAFETY BOARD OPERATION (HW1481991)” for more details.

One Time Manage Mode

This mode allows to operator to maintain the mode which is higher than the management mode. The loading limitation of the batch data (CMOS.BIN), the parameter batch data (ALL.PRM) and the functional definition parameter (FD.PRM) are removed.

2 Security System 2.1 Protection Through Security Mode Settings

Table 2-2: Menu & Security Mode (Sheet 1 of 4)

Main Menu Sub Menu Allowed Security Mode

DISPLAY EDIT JOB JOB Operation Edit

SELECT JOB Operation Operation CREATE NEW JOB1) Edit Edit MASTER JOB Operation Edit JOB CAPACITY Operation - RES. START (JOB)1) Edit Edit RES. STATUS2) Operation - CYCLE Operation Operation TRASH JOB LIST3) Edit Edit JOB EDIT (PLAY) Edit Edit PLAY EDIT JOB LIST Edit Edit VARIABLE BYTE Operation Edit INTEGER Operation Edit DOUBLE Operation Edit REAL Operation Edit STRING Operation Edit POSITION (ROBOT) Operation Edit POSITION (BASE) Operation Edit POSITION (ST) Operation Edit LOCAL VARIABLE Operation - IN/OUT EXTERNAL INPUT Operation Edit EXTERNAL OUTPUT Operation Edit UNIVERSAL INPUT Operation Operation UNIVERSAL OUTPUT Operation Operation SYSTEM INPUT Operation - SYSTEM OUTPUT Operation - RIN Operation - CPRIN Operation - REGISTER Operation Management AUXILIARY RELAY Operation - CONTROL INPUT Operation - PSEUDO INPUT SIG Operation Management NETWORK INPUT Operation - NETWORK OUTPUT Operation - ANALOG OUTPUT Operation - SV POWER STATUS Operation - LADDER PROGRAM Management Management I/O ALARM Management Management I/O MESSAGE Management Management TERMINAL Operation Edit I/O SIMULATION LIST Management Management SERVO ON FACTOR Management - SERVO OFF FACTOR Operation -

2-2

2 Security System 2.1 Protection Through Security Mode Settings

Table 2-2: Menu & Security Mode (Sheet 2 of 4)

Main Menu Sub Menu Allowed Security Mode

DISPLAY EDIT ROBOT CURRENT POSITION Operation - COMMAND POSITION Operation - SERVO MONITOR Management - WORK HOME POS Operation Edit SECOND HOME POS Operation Edit DROP AMOUNT Management Management POWER ON/OFF POS Operation - TOOL Edit Edit INTERFERENCE Management Management SHOCK SENS LEVEL Operation Edit USER COORDINATE Edit Edit HOME POSITION Management Management MANIPULATOR TYPE Management - ANALOG MONITOR Management Management OVERRUN\&S-SENSOR1) Operation Operation LIMIT RELEASE1) Edit Edit ARM CONTROL1) Management Management SHIFT VALUE Operation - SOFTLIMIT SETTING Management Management SHOCK SEN LV.(CURRENT) Operation - SYSTEM INFO VERSION Operation -

MONITORING TIME Operation Management ALARM HISTORY Operation Management I/O MSG HISTORY Operation Management USER DEFINITION MENU Operation Edit SECURITY Operation Operation EX.MEMORY LOAD Edit - SAVE Operation - VERIFY Operation - DELETE Operation - DEVICE Operation Operation FOLDER Operation Management INITIALIZE1) Operation -

2-3

2 Security System 2.1 Protection Through Security Mode Settings

Table 2-2: Menu & Security Mode (Sheet 3 of 4)

Main Menu Sub Menu Allowed Security Mode

DISPLAY EDIT PARAMETER S1CxG Management Management S2C Management Management S3C Management Management S4C Management Management A1P Management Management A2P Management Management A3P Management Management A4P Management Management A5P Management Management A6P Management Management A7P Management Management A8P Management Management RS Management Management S1E Management Management S2E Management Management S3E Management Management S4E Management Management S5E Management Management S6E Management Management S7E Management Management S8E Management Management SETUP TEACHING COND. Edit Edit

OPERATE COND. Management Management OPERATE ENABLE Management Management FUNCTION ENABLE Management Management JOG COND. Management Management PLAYBACK COND. Management Management FUNCTION COND. Management Management DISPLAY COLOR COND. Edit Edit DATE/TIME Management Management GRP COMBINATION2) Management Management SET WORD Edit Edit RESERVE JOB NAME Edit Edit USER ID Edit Edit SET SPEED Management Management KEY ALLOCATION Management Management JOG KEY ALLOC. Edit Management RES. START (CNCT) Management Management AUTO BACK SET Management Management WRONG DATA LOG Edit Management ENERGY SAVING FUNCTION Edit Management ENCODER MAINTENANCE Edit Management SAFETY FUNC. M-SAFETY SIGNAL ALLOC Operation Management TIMER DELAY SET Operation Management SAFETY LOGIC CIRCUIT Operation Management

2-4

2 Security System 2.1 Protection Through Security Mode Settings

Table 2-2: Menu & Security Mode (Sheet 4 of 4)

Main Menu Sub Menu Allowed Security Mode

DISPLAY EDIT PM PM (REDUCER) Operation Management INSPECTION RECORD Operation Management DISPLAY SETUP

2-5 CHANGE FONT Operation Operation CHANGE BUTTON Operation Operation INITIALIZE LAYOUT Operation Operation CHANGE WINDOW PATTERN Operation Operation

ARC WELDING ARC START COND. Operation Edit ARC END COND. Operation Edit ARC AUX COND. Operation Edit POWER SOURCE COND. Operation Edit ARC WELD DIAG. Operation Edit WEAVING Operation Edit ARC MONITOR Operation Edit ARC MONITOR (SAMPL) Operation - APPLI COND. Management Management HANDLING HANDLING DIAGNOSIS Operation Edit SPOT WELDING

WELD DIAGNOSIS Operation Edit I/O ALLOCATION Management Management GUN CONDITION Management Management SPOT POWER SOURCE COND.

Management Management

APPLICATION CONDITION SETTING

Management Management

SPOT WELDING (MOTOR GUN)

WELD DIAGNOSIS Operation Edit GUN PRESSURE Edit Edit PRESSURE Edit Edit I/O ALLOCATION Management Management GUN CONDITION Management Management CLEARANCE SETTING Operation Edit SPOT POWER SOURCE COND.

Management Management

TIP INSTALLATION Operation Management APPLICATION SETTING Management Management GENERAL WEAVING Operation Edit GENERAL DIAG. Operation Edit COMMON TO ALL APPLICATIONS

I/O VARIABLE CUSTOMIZE Operation Operation

1 Displayed in the teach mode only. 2 Displayed in the play mode only. 3 Displayed when the job reconstruction function is valid.

\*As for the menu and the security mode when the functional safety is valid, refer to “DX200 OPTIONS INSTRUCTIONS FOR FUNCTIONAL SAFETY BOARD OPERATION (HW1481991)” for more details.

2 Security System 2.1 Protection Through Security Mode Settings

2.1.1.1 Changing the Security Mode

1\. Select {SYSTEM INFO} under the main menu.

– The sub menu appears.

Note: Icons for the main menu such as arc welding system differ depending on the system being used.

2\. Select {SECURITY}.

– The selection window of security mode appears.

2-6

2 Security System 2.1 Protection Through Security Mode Settings

– Security mode can be selected from “OPERATION MODE”,

“EDITING MODE”, “MANAGEMENT MODE” or “SAFETY MODE”.

3\. Select the security mode to change.

– If the selected security mode is lower than the current security level,

the password will be required.

4\. Enter the password.

– The following user ID numbers are set as default.

Editing Mode: \[0000000000000000\] Management Mode: \[9999999999999999\] Safety Mode: \[5555555555555555\]

5\. Press \[ENTER\].

– If the password is correct, the security mode will be changed.

2-7

2 Security System 2.1 Protection Through Security Mode Settings

∎ Procedures to Change the Mode to the One Time Management Mode

1\. Change to the management mode.

– When changing to the management mode, security mode can be

selected from “OPERATION MODE”, “EDITING MODE”, “MANAGEMENT MODE”, “SAFETY MODE” or “ONE TIME MANAGE MODE”.

2\. Select “ONE TIME MANAGE MODE”.

– A character string input keypad is displayed. Input the one time

security code, which is issued by YASKAWA sales representative.

– If the password is correct, the security mode will be changed.

2-8

2 Security System 2.1 Protection Through Security Mode Settings

2.1.2 User ID

User ID is requested when Editing Mode, Management Mode or Safety Mode is operated.

The user ID should be 4 or more and 16 or less characters with number(s) and symbol(s) for the editing mode and the management mode. As for the safety mode, it should be 9 or more and 16 or less characters with number(s) and symbol(s).

(Significant numbers and symbols: “0 to 9”, “-”, “.”.)

2.1.2.1 Changing a User IDIn order to change the user ID, the DX200 must be in Editing Mode,

Management Mode or Safety Mode. Higher security modes can make changes the user ID of to lower security modes.

1\. Select {SETUP} under the main menu.

– The sub menu appears.

2\. Select {USER ID}.

– The USER ID window appears.

2-9

2 Security System 2.1 Protection Through Security Mode Settings

3\. Select the desired ID.

– The character input line appears, and a message "Input current ID

no. (4 or more digits)" appears. (As for the safety mode, 9 or more digits) Select the desired ID.

4\. Input the current ID and press \[ENTER\].

– When the correct user ID is entered, a new ID is requested to be

input. "Input new ID no.(4 or more digits)" appears. (As for the safety mode, 9 or more digits)

5\. Input new ID and press \[ENTER\].

– User ID is changed.

2-10

2 Security System 2.1 Protection Through Security Mode Settings

2.1.3 Main CPU CF-ID

To display the Main CPU CF-ID is described below.

The main CPU CF-ID is necessary to issue the one time security code.

1\. Change the security mode to the management mode.

2\. Select {SYSTEM INFO} in the main menu.

– The sub menu appears.

3\. Select {VERSION}.

– VERSION window appears.

2-11

2 Security System 2.1 Protection Through Security Mode Settings

4\. Select {UTILITY} under the pull-down menu.

– “CF Serial ID” appears.

5\. Select “CF Serial ID”.

– CF dialog of the main CPU appears.

2-12

3 Inspections 3.1 Regular Inspections

3 Inspections3.1 Regular Inspections

CAUTION

• Do not touch the cooling fan or other equipment while the power is turned ON.

Failure to observe this caution may result in electric shock or injury.

Carry out the following inspections.Inspection Equipment

3-1

Inspection Item Inspection

Frequency

Comments

DX200 Controller Check that the doors

are completely closed

Daily

Check for gaps or damage to the sealed construction

Monthly

Interior circulation fan, backside duct fan and fan for the heat exchanger

Check operation As required While power ON

Emergency stop button

Check operation As required While servo ON

Enable switch Check operation As required In teach mode

Battery Confirm battery alarm

or message is displayed or not

As required

Power Supply Check power supply

voltage is normal

As required

Circuit Breaker Lead Cables

Check falling out, loosing or breaking of the lead cables Check the correlate voltage

As required

3 Inspections 3.2 DX200 Inspections

3.2 DX200 Inspections

3.2.1 Checking if the Doors are Firmly Closed

• The DX200 has a fully sealed construction, designed to keep exter- nal air containing oil mist out of the DX200. Be sure to keep the DX200 doors fully closed at all times, even when the controller is not operating.

• When opening or closing the doors for maintenance, use the screw- driver after the main power is turned OFF. (CW: Open, CCW: Close) Make sure to push the door and turn the door-lock with the driver to open or close the door. When closing the door, turn the door lock until it clicks.

Fig. 3-1: DX200 Front View

3.2.2 Checking for Gaps or Damage in the Sealed Construction Section

• Open the door and check that the seal around the door is undam- aged.

• Check that the inside of the DX200 is not stained badly. If it is, deter- mine the cause, take measures and immediately clean it.

• Firmly lock each door and check that no excessive gaps exist around the edge of the door.

3-2

Main power switch

Primary Power Supply Cable

Door lock

Door lock

3 Inspections 3.3 Cooling Fan Inspections

3.3 Cooling Fan Inspections

Before the Cooling Fan Inspections

In principle, the door must not be opened to prevent electric shock while power is on. However, it is required to open the door if the cooling fan must be inspected. Exercise extreme care in this case.

WARNING

• To perform this operation, it is required to open the door of the control box while power is on.

• A heavy current (AC200V) flows inside the control box. Do not touch the internal unit.

Failure to observe this warning may result in electric shock.

• Close the door as soon as the maintenance work such as the inspection and check of cooling fan is completed.

Failure to observe this warning may result in electric shock.

\<How to Open and Close the Door\>\< Excerpt from information materials of manufacturers \>

Door Lock Mechanism The door of the control box can be opened at the OFF position. The door of the control box cannot be opened at the ON or trip position because it is locked at these positions. However, pressing the release section in the arrow direction with a tool (3mm wide, 1.8mm thick) makes it possible to open the door locked at the ON or trip position.

WARNING

• Close the door as soon as the maintenance work such as the inspection and check of cooling fan is completed.

Failure to observe this warning may result in electric shock.

3-3

release section

3 Inspections 3.3 Cooling Fan Inspections

Cooling Fan Inspections

Inspect the cooling fans as required. A defective fan can cause the DX200 to malfunction because of excessive high temperatures inside if the cooling fans and the heat exchanger do not operate efficiently.

The heat exchanger and the internal sir circulation fan normally operate while the power is tuned ON, and the backside duct fan normally operate while the servo power is turned ON. Check if the fans are operating correctly by visual inspection and by feeling air moving into the air inlet and from the outlet.

Fig. 3-2: Cooling Fan Construction for the Small Capacity

Interior circulation fan

Backside duct fan

Air intake

Air outlet

Fig. 3-3: Cooling Fan Construction for Medium and Large Capacity

Air intake Air intake

Air outlet

3-4

Heat exchanger

Backside duct fan

Air outlet

3 Inspections 3.3 Cooling Fan Inspections

When the message of the "Cooling fan in YPS power supply stopped. Exchange fan" is displayed, it may be caused by the error occurrence at the cooling fan (JZNC-YZU21-E) NOTE

inside the control power supply unit (JZNC-YPS21-E).

When the message of the "Cooling fan in YPS unit stopped, replace cooling fan" is displayed, carry out an inspection and the replacement of the cooling fan in the YPS unit as soon as possible.

3-5

3 Inspections 3.4 Emergency Stop Button Inspections

3.4 Emergency Stop Button Inspections

The emergency stop buttons are located on both the front door of the DX200 and the programming pendant. Before operating the manipulator, confirm that the servo power is ONFF by pressing the emergency stop button on the front door of the DX200 after the servo is ON.

3.5 Enable Switch Inspections

The programing pendant is equipped with a three-position enable switch. Perform the following operation to confirm the enable switch operates.

1\. Set the mode switch with key on the programming pendant to

"TEACH." Mode switch with key

2\. Press \[SERVO ON READY\] on the programming pendant. The

\[SERVO ON\] lamp blinks.

3\. When the enable switch is grasped lightly, the servo power is turned

ON. When the enable switch is grasped firmly or released, the servo power is turned OFF.

NOTE

3-6

REMOTE TEACH PLAYSERVO ON READY

Blinking SERVO ON If the \[SERVO ON\] lamp does not light in previous operation (2), check the following:

• The emergency stop button on the front door of the DX200 is pressed.

• The emergency stop button on the programming pendant is pressed.

• The emergency stop signal is input from external.

• If a major alarm is occurring.

3 Inspections 3.6 Battery Inspections

3.6 Battery Inspections

The DX200 has a battery that backs up the important program files for user data in the CMOS memory.

A battery alarm indicates when a battery has expired and must be replaced. The programming pendant display and the message "Memory battery weak" appears at the bottom of the display.

Please confirm that the above mentioned message is NOT indicated when inspecting.

The way to replace the battery is described in chapter 5.1.1.1 “Replacing the Battery” .

3.7 Power Supply Voltage Confirmation

Check the voltage of 1, 3, 5 terminal of the circuit breaker (QF1) with an electric tester.

Table 3-1: Power Supply Voltage Confirmation

Measuring Items Terminals Correct Value

Correlate voltage Between 1 and 3, 3

and 5, 1 and 5

Fig. 3-4: Circuit Breaker (QF1)

3-7

200 to 220V (+10%, -15%)

Voltage between earth (phase-S ground)

Between 1 and E, 5 and E

200 to 220V (+10%, -15%)

Between 3 and E About 0V

Breaker

3 Inspections 3.8 Open Phase Check

3.8 Open Phase Check

Table 3-2: Open Phase Check List

Check Item Contents

Lead Cable Check Confirm if the lead cable for the power supply is wired as shown in the following without any falling out, looseness or breaking from the connecting part.

Input Power Supply

Check the open phase voltage of input power supply Check

with an electric tester. (Normal value: 200-220VAC (+10%, -15%))

Circuit Breaker (QF1) Check

3-8

Turn ON the breaker and check the open phase voltage of “2, 4, 6” of the circuit breaker (QF1) with an electric tester. If abnormal, replace the circuit breaker (QF1).

200/220V AC input

RST

1 3 5

Breaker (QF1) 2 4 6

Power supply unit

Converter Contactor CN601 (1KM) CN602 CN555 12 312

3122 436

135

4 Preparation before Replacing Parts

4 Preparation before Replacing Parts

WARNING

• Before operating the manipulator, check that the SERVO ON lamp turns OFF when the emergency stop buttons on the front door of the DX200 and the programming pendant are pressed.

Injury or damage to machinery may result if the manipulator cannot be stopped in case of an emergency.

• Observe the following precautions when performing teaching operations within the P-point maximum envelope of the manipulator:

– Be sure to use a lockout device to the safeguarding when going inside. Also, display the sign that the operation is being performed inside the safeguarding and make sure no one closes the safeguarding. – View the manipulator from the front whenever possible. – Always follow the predetermined operating procedure. – Keep in mind the emergency response measures against the manipulator’s unexpected motion toward you. – Ensure that you have a safe place to retreat in case of emergency. Improper or unintended manipulator operation may result in injury.

• Confirm that no persons are present in the P-point maximum envelope of the manipulator and that you are in a safe location before:

– Turning ON the DX200 power.

– Moving the manipulator with the programming pendant

Injury may result if anyone enters the P-point maximum envelope of the manipulator during operation.Always press the emergency stop button immediately if there are problems. Emergency stop buttons are located at the upper right corner of the front door of the DX200 and on the upper right of the programming pendant.

4-1

4 Preparation before Replacing Parts

4-2

CAUTION

• Perform the following inspection procedures prior to conducting manipulator teaching. If problems are found, repair them immediately, and be sure that all other necessary processing has been performed.

– Check for problems in manipulator movement.

– Check for damage to insulation and sheathing of external

wires.

– Always return the programming pendant to the hook on the

DX200 cabinet after use.

The programming pendant can be damaged if it is left in the P-point maximum envelope of the manipulator, on the floor, or near fixtures.

The following flowchart shows the operations for replacing parts.

Start

Creating a check program

: Chapter 4

Replacing parts

: Chapter 5

Home position calibration

: Chapter 6

Confirm by the check program

No

OK?

Yes

End

This chapter describes how to create a check program as a preparation for replacing parts. The check program is a program to check the position deviation. If positions are deviated, home position calibration is required. For the calibration, this program data is used to correct the home position data. In the following cases particularly, the home position calibration using the check program is needed. Be sure to create a check program referring to chapter 4.1 “Creating a Check Program” .

4 Preparation before Replacing Parts 4.1 Creating a Check Program

• Change in the combination of the manipulator and DX200

• Replacement of the motor or absolute encoder

• Clearing stored memory (by replacement of YCP21 board, weak bat- tery, etc.)

• Home position deviation caused by hitting the manipulator against a workpiece, etc.

4.1 Creating a Check Program

To check position deviation whenever necessary, create a program in which a check point is taught (the job for the check point). In the job for the check point, teach two points; one as a check point and the other as the point to approach the check point. This program checks for any deviation between the tool tip position and the check point.

Fig. 4-1: \<Enlarged View\>

4-3

5 Replacing Parts 5.1 Replacing DX200 Parts

5 Replacing Parts

5.1 Replacing DX200 Parts

WARNING

• Turn OFF the power supply before opening the DX200 doors.

Failure to observe this warning may result in electric shock.

• After turning OFF the power supply, wait at least 5 minutes before replacing a YPS unit. Do not touch any terminals during this period.

Failure to observe this warning may result in electric shock.

• After turning OFF the power supply, wait at least 5 minutes before replacing an amplifier module, a converter, and a capacitor unit. Also, ensure that the charge lamp (red LED) is OFF. (\*)

The remaining charged voltage in the capacitor may cause an electric shock or an injury.

(\*) If the charge lamp does not go out for a long time, there is a possibility that abnormal power shutdown (such as breaker off or power outage during servo on) occurs. In that case, discharge is possible by turning ON the breaker in the state that the primary power supply is being supplied. Ensure that the charge lamp is turned OFF, and then turn OFF the breaker switch.

Charge lamp

5-1

Converter

5 Replacing Parts 5.1 Replacing DX200 Parts

5-2

WARNING

• To prevent anyone inadvertently turning ON the power supply during maintenance, put up a warning sign such as “DO NOT TURN ON THE POWER” at the primary power supply (knife switch, wiring circuit breaker, etc.) and at the DX200 and related controllers and use accepted lockout/tagout Procedure.

Failure to observe this caution may result in electric shock or injury.

• Do not touch the regeneration resistors. They are very hot.

Failure to observe this caution may result in burn injuries.

• After maintenance is completed, carefully check that no tools are left inside the DX200 and that the doors are securely closed.

Failure to observe this caution may result in electric shock or injury.

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1 Replacing Parts of the CPU Unit

CPU unit (JZNC-YRK21-1E) is consisted of the various circuit boards, CPU circuit board (JANCD-YCP21-E), machine safety CPU circuit board (JANCD-YSF21-E), and robot I/F circuit board (JANCD-YIF01-□E). CPS unit (JZNC-YPS21-E) is a separated unit and it is arranged to the left side of CPU unit.

Fig. 5-1: Configuration of CPU unit and CPS unit

(JZNC-YRK21, JZNC-YPS21-E)

Specified PCI slot for the sensor circuit board X1

(CN113) Drive I/F (communication with major axes control board)

Grounding connecton terminal

5-3 Machine (CN114) IO I/F (communication with the optional I/O)

Robot JANCD-YIF01-□E

I/F circuit board

safety CPU circuit board JANCD-YSF21-E

CPU circuit board JANCD-YCP21-E

Connector 1 for connecting with CPU (CN158)

LED

Connector 2 for connecting with CPU(CN159)

(CN156/CN157) +24V2 Power supply output

(CN107) Monitor, CompactFlash alarm display LED

(CN154/CN155) +24V1/+24V2 Power supply output

(CN106) USB (CN105)

(CN153)

For programming pendant

\+24V3 Power supply output

(CN151) AC power supply input

(CN152) Remote control connector

CPU unit

(CN203) Battery

I/O I/F (communication with the machine safety circuit board)

PCI Slot X2 Control power supply unit

(CN202) I/O I/F (communication with the machine safety I/O logic circuit board: 2ch side) (CN201) I/O I/F (communication with the machine safety I/O logic circuit board: 1ch side)

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.1 Replacing the BatteryThe battery must be replaced as soon as the message "Memory battery

weak" appears at the programming pendant display. Replace the battery within two hours after the breaker turns OFF.

∎ Replacement Procedure

1\. Loosen the screws on the battery connector holder and slide it to the

right.

2\. Remove the battery connector (CN110/BAT) on the robot I/F circuit

board (JANCD-YIF01-□E) and loosen the fixing screws below the battery to remove the battery.

3\. Mount a new battery on the robot I/F circuit board and connect the

connector (CN110/BAT).

4\. Slide the battery connector holder to the left and fix it with the screws.

5\. Please confirm that the above mentioned message is not indicated at

the programming pendant display after battery replacement.

NOTE

5-4 Although the CMOS memory is backed up by super capaci- tor, the battery must be replaced as soon as the message "Memory battery weak" appears.

The job data and other data may be lost if the message "Memory battery weak" appears and the breaker is turned OFF for more than 2 hours.

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.2 Replacing the CPU circuit board (JANCD-YCP21-E)

Turn OFF the power before replacing a circuit board.

∎ Replacement Procedure

1\. Disconnect all cables connected to the circuit board.

2\. Remove screws fixing the circuit board from upper and lower side.

(one part at each side)

3\. Pull out the circuit board from the rack.

4\. Remove the Compact Flash from the removed circuit board and insert

the Compact Flash into a new circuit board.

5\. Mount the new circuit board to the rack.

6\. Tighten upper and lower screws.

Connect all disconnected cables.

Fig. 5-2: CPU circuit board (JANCD-YCP21-E)

Control circuit board JANCD-YCP21-E

(CN107) CompactFlash

5-5

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.3 Replacing the YPS Unit (JZNC-YPS21-E)

CAUTION

• After turning OFF the power supply, wait at least 5 minutes before replacing a control power supply. Do not touch any terminals during this period. Confirm all monitor lights are turned OFF.

Failure to observe this caution may result in electric shock or injury.

∎ Replacement Procedure

1\. Disconnect all cables connected to the YPS unit.

2\. Loosen upper screws (2 places) fixing the YPS unit to the controller.

3\. Hold to remove the YPS unit itself by pulling out from the controller.

4\. Insert the lower part flange of the new YPS unit into the fixing jig which

is at the bottom of the controller.

5\. Tighten upper screws.

6\. Connect all the disconnected cables.

Fig. 5-3: CPS Unit (JZNC-YPS21-E)Control power supply unit

JZNC-YPS21-E

5-6

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.4 Replacing the Machine Safety CPU circuit board (JANCD-YSF21-E)

Turn OFF the power before replacing a circuit board.

∎ Replacement Procedure

1\. Disconnect all the cables connected to the circuit board.

2\. Remove two screws fixing the circuit board to the rack.

3\. Pull out the circuit board from the rack.

4\. Insert a new circuit board into the slot of the rack, along with the ditch.

5\. Tighten upper and lower screws.

6\. Connect all the cables disconnected in the procedure 1.

7\. Start up the system in maintenance mode and change the security

mode to management mode.

8\. Select {FILE} ⇒ {INITIALIZE}.

9\. Move the cursor and select {Machine Safety Board FLASH Reset}.

10\. Select {YES} when a confirmation dialog box appeared.

– Data of the machine safety circuit board is reset. When resetting is

completed, a buzzer sounds in a few seconds.

11\. Turn ON the control power supply.

Fig. 5-4: Machine Safety CPU circuit board (JANCD-YSF21-E)

Machine Safety CPU circuit board JANCD-YSF21-E

5-7

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.5 Replacing the Robot I/F circuit board (JZNCD-YIF01- ☐ E)

NOTE

5-8

• Turn OFF the power before replacing the robot I/F circuit board.

• Be sure to back up robot data before replacing the circuit board since the robot I/F circuit board contains important data such as robot jobs and parameters.

• There are two memory sizes to the robot I/F circuit board: 2 MB and 4 MB. Check the used memory size and the mounted memory size in maintenance mode before replacing the robot I/F circuit board.

Normal : JANCD-YIF01-4E (memory size: 2MB) Optional : JANCD-YIF01-2E (memory size: 4MB)

\*As for the JANCD-YIF01-2E circuit board, it may be used as 2MB even if its mounted memory size is 4MB.

• There are some versions which require maker mode operations after replacing the robot I/F circuit board.

• Contact your Yaskawa representative for maker mode operations.

5 Replacing Parts 5.1 Replacing DX200 Parts

∎ Check Procedure of Used Memory Size and Mounted Memory Size

1\. Start up the system in maintenance mode, and select {SYSTEM} →

{SETUP} → {CMOS MEMORY}.

2\. Check “USED SIZE” and “MOUNTED SIZE” in the CMOS MEMORY

window.

\<Pattern 1\>

\[JANCD-YIF01-4E circuit board is used\]

It can be replaced with “JANCD-YIF01-4E” or “JANCD-YIF01-2E”.

\*If replace it with “JANCD-YIF01-2E”, it is used as its memory size is 2MB.

5-9

5 Replacing Parts 5.1 Replacing DX200 Parts

\<Pattern 2\>

\[JANCD-YIF01-2E circuit board is used\]

It can be replaced with “JANCD-YIF01-4E” or “JANCD-YIF01-2E”.

\*If replace it with “JANCD-YIF01-2E”, it is used as its memory size is 2MB.

\<Pattern 3\>

\[JANCD-YIF01-2E circuit board is used\]

It can be replaced with “JANCD-YIF01-2E”.

If replace it with “JANCD-YIF01-4E” and the CMOS.BIN data is loaded, the following error occurs.

ERROR 3230 : System not matched

5-10

5 Replacing Parts 5.1 Replacing DX200 Parts

∎ Replacement Procedure

1\. Back up the robot data.

Insert a CF card for backup to the programming pendant, and start the system in maintenance mode. Select {EX.MEMORY} ⇒ {SAVE} ⇒ "BATCH CMOS" to save the CMOS data. Backup all the individual data for safe.

2\. Turn OFF the power after making backup.

3\. Disconnect all cables on the robot I/F circuit board.

4\. Remove two screws fixing the robot I/F circuit board and rack.

5\. Pull out the robot I/F circuit board from the rack.

6\. Insert new robot I/F circuit board into the slot of the rack.

7\. Tighten upper and lower screws of the robot I/F circuit board.

8\. Connect all the cables disconnected in the procedure 3.

9\. Set the rotary switch as the same value as the original I/F circuit board.

10\. Start up the system in maintenance mode and insert the CF card with

the backed up data in procedure 1 to the programming pendant. Change the mode from security mode to management mode. Select {EX.MEMORY} ⇒ {LOAD} ⇒ "BATCH CMOS" to start loading the data. After loading, the state returns to the state as before the replacement.

Fig. 5-5: Robot I/F circuit board (JANCD-YIF01- ☐ E)

Rotary switch

5-11

Robot JANCD-YIF01-□E

I/F circuit board

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.6 Replacing the Universal I/O Unit (JANCD-YIO21-E)

NOTE Turn OFF the power before replacing the unit.

∎ Replacement Procedure

1\. Remove the back circuit board from the upper back of the DX200.

2\. Remove the cover over the universal I/O circuit board.

3\. Remove the all cables connected to the universal I/O circuit board.

4\. Loosen the screws (six places) fixing to the universal I/O circuit board.

5\. Remove the universal I/O circuit board from the machine safety I/O

logic circuit board (JANCD-YSF22□-E).

6\. Insert the new universal I/O circuit board connector (CNA) into the

machine safety I/O logic circuit board (JANCD-YSF22□-E) connector (CNA).

7\. Tighten the six fixing screws of the universal I/O circuit board firmly.

8\. Reinstall the all disconnected cables from the universal I/O circuit

board.

9\. Replace the cover on the universal I/O circuit board.

10\. Replace the back circuit board on the upper back of the DX200.

Fig. 5-6: Universal I/O circuit board (JANCD-YIO21-E)

(CN303)

F1,F2 For switching external

Power supply protective power supply connector

fuse 3.15A/250A

(CN304) Power supply output connector

(CN307) Digital I/O connector

(CN306) Digital I/O connector (CN308)

Digital I/O connector

5-12

(CN309) Digital I/O connector

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.7 Replacing the Power ON Unit (JZRCR-YPU5 ⃞-Δ)

NOTE Turn OFF the power before replacing the unit.

∎ Replacement Procedure

1\. Remove the cover of the power ON unit.

2\. Disconnect all the cables connected to the power supply unit.

Loosen the upper and lower side screws (four places) fixing the power ON unit to the controller, and remove the power ON unit. \*Do not hold the circuit board only, but hold it together with the unit since it may cause damages to the circuit board or injury.

3\. Remove the power supply unit from the control circuit board by holding up the upper and lower side cover. \*Do not hold the circuit board only, but hold it together with the unit since it may cause damages to the circuit board or injury.

4\. Tighten upper and lower side screws (4 places) firmly to fix the power supply unit. \*Do not hold the circuit board only, but hold it together with the unit since it may cause damages to the circuit board or injury.

5\. Connect all the disconnected cables.

6\. Reinstall the removed cover from the power supply unit. Fig. 5-7: Configuration of Power ON Unit (JZRCR-YPU5□- ∆ )

(CN607) Contactor control input connectors

(CN608) Brake interlock output connectors

(1FU),(2FU) AC control power supply fuse 0215010MXP(10A 250V)

(CN601) Main power input connectors

5-13 (CN603,CN604,CN605) (3FU),(4FU) Fuse for AC cooling fan

AC control power supply connectors GP25(2.5A 250V)

(CN606) AC cooling fan connectors

(CN602) Converter output connectors

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.8 Replacing the Brake Circuit Board (JANCD-YBK21-3E)

NOTE Turn OFF the power before replacing the circuit board.

∎ Replacement Procedure

1\. Turn OFF the breaker and the primary power supply and wait at least 5

minutes before replacement. Do not touch any terminals during this period.

2\. Verify that the converter (SRDA-COA30A21B-E) charge lamp (red

LED) is unlit.

3\. Remove the cover for the EAXA major axes control circuit board.

4\. Disconnect the all cables from the out side connected to the servo

pack. If there are external axes, follow the Procedure from ④ to ⑦ .

– SRDA-EAXA21A

① Encoder signal connector (CN508)

② CPS input connector (CN509)

③ DC control power connector (CN510)

– SRDA-EAXB21A (with the external axes)

④ AMP I/F connector 7th axis (CN531)

⑤ AMP I/F connector 8th axis (CN532)

⑥ AMPI/F connector 9th axis (CN533)

⑦ Encoder signal connector 7th axis (CN534)

⑧ Encoder signal connector 8th axis (CN535)

⑨ Encoder signal connector 9th axis (CN536)

5\. Remove the two screws fixing the base of the EAXA circuit board by

pulling.

6\. Open the base for the EAXA circuit board.

7\. Remove the two screws of the brake circuit board cover fixing the back

of the EAXA circuit board.

8\. Remove the all cables connected to the brake circuit board.

\*Do not disconnect the jumper wiring connector in the CN404 at this time.

9\. Remove the six screws fixing to the brake circuit board, and remove

the circuit board.

10\. Mount the new brake circuit board with the six screws described above

fixing to the EAXA circuit board firmly.

11\. Remove the jumper wiring connector from the old brake circuit board,

and reinstall it to the new brake circuit board.

12\. Reinstall the other removed cables, screws and the cover as follow the

Procedure from step 7. to 3.

5-14

5 Replacing Parts 5.1 Replacing DX200 Parts

Fig. 5-8: Brake Circuit Board (JANCD-YBK21-3E)

(CN405) Connector for the axes control circuit board I/F (CN404)

Connector for the external brake power supply input

(CN403) Connector for the brake power supply input

(F1:For external axes) Brake power supply fuse 3.15A/250V (CN403) Connector for the auxiliary contact outputly input

(CN401) Connector for the manual brake release unit I/F

(CN400) Brake output connector

5-15

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.1.9 Replacing the Machine Safety Logic Circuit board (JANCD-YSF22 ☐ -E)

NOTE Turn OFF the power before replacing the circuit board.

∎ Replacement Procedure

1\. Remove the back circuit board in the upper location of the back.

2\. Remove the cover on the universal I/O circuit board.

3\. Disconnect all the cables connected to the machine safety logic circuit

board.

4\. Loosen four screws fixing the machine safety logic circuit board to the

controller, and remove the circuit board.

5\. Loosen six screws fixing the universal I/O circuit board, and remove

the circuit board.

6\. Remove the universal I/O circuit board from the machine safety logic

circuit board (JANCD-YSF22□-E).

7\. Install the new machine safety logic circuit board to the universal I/O

circuit board. (Use the same spigot stud adapter female screw and fixing screws.)

8\. Tighten four screws to fix the machine safety logic circuit board.

9\. Connect the all disconnected cables at procedure step 3.

10\. Reinstall the cover to the universal I/O circuit board.

11\. Reinstall the back circuit board to the back.

Fig. 5-9: Machine Safety Logic Circuit Board (JANCD-YSF22□-E)

(F1)

(F2) Fuse for protecting

Fuse for protecting the power supply

the power supply 1A/250V

2A/250V

Machine safety terminal circuit board I/F connector

(CN212)

(CN218) PP I/F connector

(CN217) Contactor control

5-16

(CN215) OT,SHOCK,LAMP

output connector

(CN216) FANALM,FANCTL

(CN213) Power supply input connector

(S1/S2) Rotary switch

(CN219)

(CN211) I/O I/F (Communication with the

CPU unit: 1ch side)

Connction terminal for the grounding

I/O I/F (Communication with the

CPU unit: 2ch side) (CN214) Major axes control circuit board I/F connector

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.2 Replacing the Amplifier Module

∎ Replacement Procedure

1\. Turn OFF the breaker and the primary power supply and wait at least 5

minutes before replacement. Do not touch any terminals during this period.

2\. Verify that the converter charge lamp (red LED) is unlit.

3\. Remove the cover to the EAXA major axes control circuit board.

4\. Disconnect all the cables connected externally to the control circuit

board. If there are external axes, follow the Procedure from ④ to ⑦ .

– SRDA-EAXA21A

① Encoder signal connector (CN508)

② CPS input connector (CN509)

③ DC control power connector (CN510)

– SRDA-EAXB21A (with the external axes)

④ AMP I/F connector 7th axis (CN531)

⑤ AMP I/F connector 8th axis (CN532)

⑥ AMPI/F connector 9th axis (CN533)

⑦ Encoder signal connector 7th axis (CN534)

⑧ Encoder signal connector 8th axis (CN535)

⑨ Encoder signal connector 9th axis (CN536)

5\. Loosen the two snap-in latches fixing the base of the EAXA circuit

board by pulling.

6\. Open the base for the EAXA circuit board.

7\. DIsconnect the all cables connected to the amplifier to be replaced. 8. Remove screws fixing the amplifier.

\*03 to 21 amplifier: Remove upper left and lower right screws

(2 places). \*35 to 71 amplifier: Remove IPM fixing screws (2 places) besides

the four corners screws (4 places).

9\. Mount thermal sheet to the new amplifier. (Refer to Thermal Sheet Mounting Instruction.) 10. Mount the new amplifier.

11\. Connect all the disconnected cables to the new amplifier. 12. Reinstall the other removed cables, screws and the cover as follow the Procedure from step 6. to 3.

5-17

WARNING

• After turning OFF the power supply, wait at least 5 minutes before replacing an amplifier module. Do not touch any terminals during this period.

Failure to observe this warning may result in electric shock.

5 Replacing Parts 5.1 Replacing DX200 Parts

Fig. 5-10: Amplifier Module

(CN583)

Amplifier fixing screw

Main circuit power supply input

(CN583) Main circuit power supply input

Amplifier fixing screw

(CN582)

IPM fixing screw Control power supply input (CN582)

Control power supply input

IPM fixing screw

Amplifier fixing screw

SRDA-SDA03 to 21 Amplifier SRDA-SDA35 and 71 Amplifier

Fig. 5-11: Amplifier Module Arrangement Sample

AMP1

5-18

(CN581) (CN581)

PWM signal PWM signal

(CN584) Motor power output (CN584)

Motor power output

AMP8

AMP7 AMP9

AMP2

AMP5

AMP4

AMP6

AMP3

5 Replacing Parts 5.1 Replacing DX200 Parts

Fig. 5-12: Thermal Sheet Mounting Instruction

"Thermal sheet mounting instruction"

Affix the thermal sheet to the bottom of the amplifier along the ditches.

Amplifier : SRDA-SDA03A01A-E\~SRDA-SDA21A01A-E

Affix the thermal sheet to the bottom of the amplifier along its ditches.

Amplifier : SRDA-SDA35A01A-E\~SRDA-SDA71A01A-E

True up the edges of the IMP frame and its ditches that are at the bottom of the amplifier, then affix the thermal sheet along the edge.

SRDA-SDA03A01A-E to

SRDA-SDA35A01A-E to SRDA-SDA21A01A-E

SRDA-SDA71A01A-E Bottom of the amplifier

Ditches

Dich of the IPM

Thermal sheet

Thermal sheet

Dich of the IPM

Bottom of the amplifier

Edge of the thermal sheet

Details of ditch part on IPM

Thermal sheet : 400-007-166-01

Thermal sheet : 400-007-165-01 Fig. 5-13: Major Axes Control Circuit Board (SRDA-EAXA21A)

(CN511)Machine safety I/O I/F

(CN509)

(CN513)

(CN521) Control power supply input

Brake control signal

STO control signal I/F

(CN515)

(CN507)

5-19

LED

Control communication

Converter I/F

(CN516) (CN510)Control communication DC control power supply

(CN508) Encoder signal (S1) Rotary switch

(CN519) Analog monitor I/F

(CN501)

(CN502)

(CN503)

PWM amplifier 2 I/F

(CN504) PWM amplifier 4 I/F

(CN506)

PWM amplifier 6 I/F

PWM amplifier 1 I/F

PWM amplifier 3 I/F

(CN505) PWM amplifier 5 I/F

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.3 Replacing the Converter (SRDA-COA ☐ A21 ☐ -E)

WARNING

• After turning OFF the power supply, wait at least 5 minutes before replacing a converter. Do not touch any terminals during this period.

Failure to observe this warning may result in electric shock.

∎ Replacement Procedure

1\. Turn OFF the breaker and the primary power supply and wait at least 5

minutes before replacement. Do not touch any terminals during this period.

2\. Verify that the converter charge lamp (red LED) is unlit.

3\. Disconnect all the cables connected externally to the converter.

(1) Ground fault detection input connector (CN554)

(2) Converter control signal connector (CN553)

(3) DC Control power supply connector (CN551)

(4) Main circuit power supply input connector (CN555)

(5) Regeneration register connected connector (CN557)

(6) Main circuit power supply output connector for 6-axis amplifier (CN556)

(7) Control power supply output connector for 6-axis amplifier

(CN552A)

Disconnect the following connectors when they are connected.

(8) Power regenerative unit Connection(CN559)

(9) Control power supply connector for external axis amplifier (CN552B)

(10) External axes main circuit connector(CN558)

4\. Remove the grounding wire connected to the converter.

5\. Remove the two upper screws fixing the converter. Loosen the lower

screws fixing the converter.

6\. Hold the top grip and lift it to pull out the converter by supporting the button by hand.

7\. Install the new converter and reconnect the connectors in the reverse

order of the removing procedure. (Connect the grounding wires firmly.)

Table of Compatible

Before After (SRDA-xx) (SRDA-xx) CUA133AA CUA133AA CUA662AA CUA662AA CUA492AA CUA492AA CUA662AA CUA492AA

5-20

5 Replacing Parts 5.1 Replacing DX200 Parts

Fig. 5-14: Converter

(CN555) Connector for the main circuit power supply input

(CN554) Connector for the grounding detection input

(CN557) Connector for the regenerative resistor connection

(CN553) Connector for converter control signal

Monitor / Alarm (CN556) displaying LED Connector for the main circuit power supply output

(CN551) Connector for DC power supply

(CN559) Power supply regenerative unit Connection (Only MIdium and Large capacity)

(CN552A) Control power supply output (CN558) connector for 6-axis amplifier External axes main circuit connector

(CN552B) Control power supply Charge lamp output connector for external axis amplifier Grounding terminal

5-21

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.4 Replacing the Major Axes Control Circuit Board (SRDA-EAXA21A)

NOTE Turn OFF the power before replacing the circuit board.

∎ Replacement Procedure

1\. Turn OFF the breaker and the primary power supply and wait at least 5

minutes before replacement. Do not touch any terminals during this period.

2\. Verify that the converter charge lamp (red LED) is unlit.

3\. Remove the cover to the EAXA major axes control circuit board.

4\. Disconnect all the cables connected externally to the control circuit

board. At this time, do not forget to pull out the converter I/F connector (CN507).

5\. Remove the screws (12 places) fixing the control circuit board.

6\. Remove the control circuit board from the EAXA circuit board base.

7\. Install the new circuit board in the reverse order of the removing

procedure.

8\. Set the rotary switch to the same value as the removed circuit board’s

rotary switch.

9\. Connect the all disconnected cables in the step 4.

10\. Reinstall the removed cover in the step 3 to the EAXA major axes

control circuit board.

Fig. 5-15: Major Axes Control Circuit Board Replacement Procedure

EAXA Cover

EAXA Cover

EAXA circuit board

Screws

Screws Screws 5-22

Screws

Screws

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.5 Checking and Replacing Fuses

5.1.5.1 Power ON Unit

The types of fuses on power supply ON unit (JZRCR-YPU5□- ∆ ) are as follows.

Parts No. Fuse Name Specification

1FU, 2FU AC Control power supply

fuse

Fig. 5-16: Power ON Unit (JZRCR-YPU5□- ∆ )

If the fuse is blown, replace it with the same type of fuse (supplied or spare parts).

5-23

0215010MXP 10A, 250V, Time lag fuse (LITTEL)

3FU,4FU AC cooling fan fuse GP25, 2.5A, 250V

(Daito Communication Apparatus Co., Ltd.)

(1FU),(2FU) Fuse for the AC control power supply 0215010MXP (10A, 250V)

(3FU),(4FU) Fuse for the cooling fan GP25 (2.5A 250V)

NOTE If the fuse seems to be blown, be sure to investigate its cause, or blown again after the replacement.

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.5.2 Universal I/O Circuit Board

The types of fuses on the universal I/O circuit board (JANCD-YIO21-E) are as follows.

Parts No. Fuse Name Specification

F1, F2 24VDC fuse for I/O 02173.15P, 250V,3.15A,

Rapid cut fuse (LITTEL)

Fig. 5-17: Universal I/O Circuit Board (JANCD-YIO21-E)

F1,F2 Power supply protective fuse 3.15A/250V

If the fuse is blown, replace it with the same type of fuse (supplied or spare parts).

NOTE If the fuse seems to be blown, be sure to investigate its cause, or blown again after the replacement.

5-24

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.5.3 Machine Safety Logic Circuit Board

The types of fuses on the machine safety logic circuit board (JANCD- YSF22□-E) are as follows.

Parts No. Fuse Name Specification

F1 24VDC fuse for I/O 0217001P, Rapid cut fuse

(LITTEL)

F2 24VDC fuse for I/O 0217002P, Rapid cut fuse

(LITTEL)

Fig. 5-18: Machine Safety Logic Circuit Board (JANCD-YSF22□-E)

(F2) Power supply protective fuse 2A/250V

(F1) Power supply protective fuse 1A/250V

If the fuse is blown, replace it with the same type of fuse (supplied or spare parts).

• If the fuse seems to be blown, be sure to investigate its cause, or blown again after the replacement. NOTE

• If the F1 fuse becomes blown, it will cause a damage on the inner circuit of the board. Replace the board instead of replacing the fuse. (There is no attached spare of the fuse.)

5-25

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.5.4 Brake Circuit BoardThe types of fuse on the brake circuit board (JANCD-YBK21-3E) is as

follows.

Parts No. Fuse Name Specification

F1 Brake power supply fuse for

the external axis

Fig. 5-19: Brake Circuit Board (JANCD-YBK21-3E)

If the fuse is blown, replace it with the same type of fuse (supplied or spare parts).

5-26

02173.15P, 250V,3.15A, Rapid cut fuse (LITTEL)

(F1: For the external axes) Brake power supply fuse 3.15A/250V

NOTE If the fuse seems to be blown, be sure to investigate its cause, or blown again after the replacement.

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.5.5 Major Axes Control Circuit Board

There is a following fuse in the major axes control circuit board (SRDA- EAXA21A).

Parts No. Name Specification

F1 PG power supply

protective fuse

Fig. 5-20: Replacement Fuse of

the Major Axes Control Circuit Board (SRDA-EAXA21A)

If the fuse is blown, replace it with the same type of fuse (supplied or spare parts).

5-27

HM10 250V, 1A Daito Communication Apparatus Cp.,Ltd

(F1) PG power supply protective fuse HM10 (1A 250V)

NOTE If the fuse seems to be blown, be sure to investigate its cause, or blown again after the replacement.

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.6 Interior Circulation Fan

5.1.6.1 Replacing the Interior Circulation Fan

NOTE Turn OFF the power before replacing the fan.

∎ Replacement Procedure (for the Interior Air Circulation Fan)

1\. Open the door.

2\. Disconnect the lead wire connected to the fan.

3\. Remove the two screws of the fan, and remove the interior air

circulation fan.

4\. Install the new fan and reinstall the screws and the lead wire as follow

the Procedure from step 3. to 2.

∎ Replacement Procedure (for the Interior Fan of the Heat Exchanger)

1\. Open the door.

2\. Disconnect the lead wire connected to the terminal block of the heat

exchanger.

3\. Remove the six nuts in the both right and left in the heat exchanger.

4\. Remove the screws fixing to the inside fan base of the heat exchanger.

5\. Disconnect the lead wire connected to the inside terminal block of the

heat exchanger.

6\. Remove the two screws of the fan, and remove the interior fan.

7\. Install the new heat exchanger and reinstall the nuts and the lead wire

as follow the Procedure from step 6. to 2.

∎ Replacement Procedure (for the Exterior Fan of the Heat Exchanger)

1\. Open the door.

2\. Disconnect the lead wire connected to the terminal block of the heat

exchanger.

3\. Remove the six nuts in the both right and left in the heat exchanger.

4\. Remove the screws fixing to the outside fan base of the heat

exchanger.

5\. Disconnect the lead wire connected to the inside terminal block of the

heat exchanger.

6\. Remove the two screws of the fan, and remove the interior fan.

7\. Install the new heat exchanger and reinstall the nuts and the lead wire

as follow the Procedure from step 6. to 2.

The area around the lead wire is applied with the dust/water-proof in order to separate the air circulation of the both inside and the outside. When replace the fan, follow the replacement procedure correctly.

5-28

5 Replacing Parts 5.1 Replacing DX200 Parts

Fig. 5-21: Replacement of Interior Circulation Fan

Fig. 5-22: Exterior Fan (Heat Exchanger)

5-29

Interior circulation fan 4715MS-22W-B50-BA2

Exterior fan 4715TS-22W-B50-BA1

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.6.2 Replacing the Backside Duct Fan

NOTE Turn OFF the power before replacing the fan.

∎ Replacement Procedure

1\. Remove the back circuit board.

2\. Disconnect plug cables connected to the fan.

(Remove the grounding wires screwed to the fan.)

3\. Remove the screws (2 places) fixing the fan.

4\. Uninstall the fan from the controller.

5\. Install the new fan to the controller.

6\. Tighten the screws (2 places) to fix the fan.

7\. Connect all the disconnected cables.

(Connect the grounding wire firmly.)

8\. Mount the back circuit board.

Fig. 5-23: Replacement of Backside Duct Fan

Backside duct fan 4715MS-22T-B50-B00 or 11938MB-B2N-EA-01

Back cover

5-30

(Air inlet)

Back View (without cover)

5 Replacing Parts 5.1 Replacing DX200 Parts

5.1.7 Replacing the Capacitor Module

∎ Replacement Procedure

1\. Turn OFF the breaker and the primary power supply and wait at least 5

minutes before replacement. Do not touch any terminals during this period.

2\. Verify that the converter charge lamp (red LED) is unlit.

3\. Disconnect all the cables connected to the CN556 of the converter.

4\. Remove two upper screws and loosen two lower screws fixing the

capacitor module, and remove the capacitor module from the control circuit board by pulling.

5\. Remove the two screws fixing the cover to the back board of the

capacitor module, and remove the cover.

6\. Remove the two screws of the cable connected to the capacitor

terminal, and disconnect the cable.

7\. Reinstall the other removed cables, screws and the cover as follow the Procedure from step 6. to 3.

Fig. 5-24: Capacitor Module

5-31

WARNING

• After turning OFF the power supply, wait at least 5 minutes before replacing a capacitor module. Do not touch any terminals during this period.

Failure to observe this warning may result in electric shock.

Table of Compatible

Before After (SRDA-xx) 㸦SRDA-xx) CUA133AA CUA133AA CUA662AA CUA662AA CUA492AA CUA492AA CUA662AA CUA492AA

Medium and Large capacity

Small capacity

5 Replacing Parts 5.2 DX200 Parts List

5.2 DX200 Parts List

SUPPLE -MENT

5-32 For the models not described in this manual, refer to the DX200 instructions supplement.

Table 5-1: DX200 Parts List (For Medium and Large Capacity)

No. Name Model Comment 1 Amplifier Module 1) 2 Control power supply unit JZNC-YPS21-E

3 Converter SRDA-COA30A21B-E 4 CPU unit JZNC-YRK21-1E

CPU circuit board JANCD-YCP21-E Back board JANCD-YBB21-E

PCI raiser board JANCD-YBB22-E 5 Robot I/F circuit board JANCD-YIF01-□E

6 Machine safety CPU circuit board JANCD-YSF21-E 7 Machine safety I/O logic circuit board JANCD-YSF22□-E

8 Machine safety terminal circuit board JANCD-YFC22-E

9 Universal I/O circuit board JANCD-YIO21-E 10 Power ON unit JZRCR-YPU5□- ∆

11 Major axes control circuit board SRDA-EAXA21A 12 Brake circuit board JANCD-YBK21-3E

13 Heat exchanger TCSIP-16A4Y-0C

Interior fan 4715MS-22W-B50-BA2 Exterior fan 4715TS-22W-B50-BA2

14 Backside duct fan 4715MS-22T-B50-B00 or

11938MB-B2N-EA-01

15 Power ON unit fuse 0215010MXP 10A, 250V Time lag fuse

GP25 2.5A, 250V Alarm Fuse Universal I/O circuit board fuse 02173.15P 3.15A, 250V Rapid cut fuse

Machine safety logic circuit board fuse 0217001P 1A, 250V Rapid cut fuse 0217002P 2A, 250V Rapid cut fuse

Brake circuit board fuse 02173.15P 3.15A, 250V Rapid cut fuse Major axes control circuit board fuse HM10 1A, 250V Micro fuse

16 Battery ER6VC3N 3.6V

1 The type of the amplifier module depends on the manipulator model. For details, see the table “Amplifier Module

List.”

5 Replacing Parts 5.2 DX200 Parts List

Table 5-2: DX200 Parts List (For Small Capacity)

No. Name Model Comment 1 Amplifier Module 1)

2 Control power supply unit JZNC-YPS21-E 3 Converter SRDA-COA12A21A-E

SRDA-COA30A21B-E(Before middle of 2015)

4 CPU unit JZNC-YRK21-1E

CPU circuit board JANCD-YCP21-E

Back board JANCD-YBB21-E PCI raiser board JANCD-YBB22-E 5 Robot I/F circuit board JANCD-YIF01-□E

6 Machine safety CPU circuit board JANCD-YSF21-E 7 Machine safety I/O logic circuit board JANCD-YSF22□-E

8 Machine safety terminal circuit board JANCD-YFC22□-E

9 Universal I/O circuit board JANCD-YIO21-E 10 Power ON unit JZRCR-YPU5□- ∆

11 Major axes control circuit board SRDA-EAXA21A 12 Brake circuit board JANCD-YBK21-3E

13 Interior fan 4715MS-22T-B50-B00 or

11938MB-B2N-EA-01 14 Backside duct fan 4715MS-22T-B50-B00 or

11938MB-B2N-EA-01 15 Power ON unit fuse 0215010MXP 10A, 250V Time lag fuse

GP25 2.5A, 250V Alarm Fuse Universal I/O circuit board fuse 02173.15P 3.15A, 250V Rapid cut fuse

Machine safety logic circuit board fuse 0217001P 1A, 250V Rapid cut fuse 0217002P 2A, 250V Rapid cut fuse

Brake circuit board fuse 02173.15P 3.15A, 250V Rapid cut fuse Major axes control circuit board fuse HM10 1A, 250V Micro fuse

16 Battery ER6VC3N 3.6V

1 The type of the amplifier module depends on the manipulator model. For details, see the table

“Amplifier Module List.”

5-33

5 Replacing Parts 5.2 DX200 Parts List

Table 5-3: Amplifier Module List

Component MA1440 MH12 MS210

Amplifier module

5-34 AMP1 S SRDA-SDA14A01A-E SRDA-SDA14A01A-E SRDA-SDA71A01A-E

AMP2 L SRDA-SDA21A01A-E SRDA-SDA21A01A-E SRDA-SDA71A01A-E AMP3 U SRDA-SDA14A01A-E SRDA-SDA14A01A-E SRDA-SDA71A01A-E

AMP4 R SRDA-SDA06A01A-E SRDA-SDA06A01A-E SRDA-SDA35A01A-E AMP5 B SRDA-SDA06A01A-E SRDA-SDA06A01A-E SRDA-SDA35A01A-E

AMP6 T SRDA-SDA06A01A-E SRDA-SDA06A01A-E SRDA-SDA35A01A-E Capacitor module SRDA-CUA492AA

SRDA-CUA662AA(Before middle of 2015)

SRDA-CUA492AA SRDA-CUA662AA(Before middle of 2015)

SRDA-CUA133AA

Component MH225 MS165 MH180

Amplifier module

AMP1 S SRDA-SDA71A01A-E SRDA-SDA71A01A-E SRDA-SDA71A01A-E

AMP2 L SRDA-SDA71A01A-E SRDA-SDA71A01A-E SRDA-SDA71A01A-E AMP3 U SRDA-SDA71A01A-E SRDA-SDA71A01A-E SRDA-SDA71A01A-E

AMP4 R SRDA-SDA35A01A-E SRDA-SDA35A01A-E SRDA-SDA35A01A-E AMP5 B SRDA-SDA35A01A-E SRDA-SDA35A01A-E SRDA-SDA35A01A-E

AMP6 T SRDA-SDA35A01A-E SRDA-SDA35A01A-E SRDA-SDA35A01A-E Capacitor module SRDA-CUA133AA SRDA-CUA133AA SRDA-CUA133AA

5 Replacing Parts 5.3 Supplied Parts List

5.3 Supplied Parts List

The supplied parts of DX200 are as follows.

Parts No.1 to 5 are used for fuse for replacement and No. 6, 7 and 8 are used as a tool for connected the I/O.

Table 5-4: Supplied Parts List

No Parts Name Dimensions Pcs Model Application 1 10A

Glass-Tube fuse

5-35

JZRCR-YPU5□-Δ (1FU, 2FU)

2 3.15A

Glass-Tube fuse

2 0215010MXP

10A, 250V (LITTEL)

3 02173.15P

3.15A, 250V (LITTEL)

JANCD-YSF22□-E (F1, F2) JANCD-YBK21-3E (F1) JANCD-YIO21-E (F1, F2)

3 2.5A

Alarm fuse

2 GP25 2.5A 2.5A, 250V (Daito Communication Apparatus Co., Ltd.)

JZRCR-YPU5□-Δ (3FU,4FU)

4 Micro fuse 1 HM10 1.0A 250V

(Daito Communication Apparatus Co., Ltd.)

SRDA-EAXA21A (F1)

5 2AGlass-Tube fuse

JANCD-YSF-22□-E(F2)

6 WAGO

Connector wiring tool

1 0217002P

2A, 250V

2 231-131

(WAGO Company of Japan, Ltd.)

JZNC-YPS21-E-CN152

7 WAGO

Connector wiring tool

1 734-230

(WAGO Company of Japan, Ltd.)

JANCD-YIO21-E-CN303 JANCD-YSF22□-E- CN211

8 WAGO

Terminal block wiring tool

1 210-119SB

(WAGO Company of Japan, Ltd.)

JANCD-YFC22-E

9 Cable support 1 HB1400753-1 Back panel of the DX200

5 Replacing Parts 5.4 Recommended Spare Parts

5.4 Recommended Spare Parts

It is recommended that the following parts and components be kept in stock as spare parts for the DX200. The spare parts list for the DX200 is shown below. Product performance can not be guaranteed when using spare parts from any company other than Yaskawa. To buy the spare parts which are ranked B or C, inform the manufacturing number (or order number) of DX200 to Yaskawa representative. The spare parts are ranked as follows:

• Rank A: Expendable and frequently replaced parts

• Rank B: Parts for which replacement may be necessary as a result

of frequent operation

• Rank C: Drive unit

NOTE For replacing parts in Rank B or Rank C, contact your Yas-

kawa representative.

SUPPLE -MENT

5-36 For the models not described in this manual, refer to the DX200 instructions supplement.

5 Replacing Parts 5.4 Recommended Spare Parts

Table 5-5: Recommended Spare Parts List of DX200 for MA1440, MH12

Rank Parts

Name Type Manufacturer Qty Qty

Remarks

No.

per

Unit A 1 Battery ER6VC3N 3.6V TOSHIBA BATTERY

CO., LTD.

5-37

1 1

A 2 Control Power

Supply Unit Cooling Fan

1 1

A 3 Interior Circulation Fan

JZNC-YZU21-E Yaskawa Electric

Corporation

4715MS-22T-B50-B00 or

Minebea Co., Ltd 1 1 11938MB-B2N-EA-01 A 4 Backside Duct Fan 4715MS-22T-B50-B00 or

11938MB-B2N-EA-01

Minebea Co., Ltd 3 3

A 5 AC Control Power

Supply Fuse

0215010MXP LITTEL 2 2

A 6 AC Cooling Fan

Fuse

22

A 7 24VDC Fuse for I/O

Brake Power Supply Fuse for External Axes

GP25 2.5A,250V Daito

Communication Apparatus Co., Ltd. 02173.15P 3.15A,250V LITTEL 3 3

A 8 PG Power Supply

Fuse

1 1

A 9 DC24V Fuse for

I/O

HM10 1A,250V Daito

Communication Apparatus Co., Ltd. 0217002P 2A,250V LITTEL

B 10 Amplifier 1, 3 SRDA-SDA14A01A-E Yaskawa Electric

Corporation

2 2

B 11 Amplifier 2 SRDA-SDA21A01A-E Yaskawa Electric

Corporation

1 1

B 12 Amplifier 4,5,6 SRDA-SDA06A01A-E Yaskawa Electric

Corporation

3 3

B 13 Major Axes Control

Circuit Board

SRDA-EAXA21A Yaskawa Electric

1 1 Corporation B 14 CPU Circuit Board JANCD-YCP21-E Yaskawa Electric

Corporation

1 1

B 15 Robot I/F Circuit

Board

1 1

B 16 Machine Safety

CPU Circuit Board

JANCD-YIF01-□E Yaskawa Electric

Corporation

1 1

B 17 Machine Safety I/O

Logic Circuit Board JANCD-YSF21-E Yaskawa Electric

Corporation JANCD-YSF22□-E Yaskawa Electric

Corporation

1 1

B 18 Universal I/O Circuit Board

1 1

B 19 Brake Circuit

Board

JANCD-YIO21-E Yaskawa Electric

Corporation JANCD-YBK21-3E Yaskawa Electric

1 1 Corporation C 20 Converter SRDA-COA12A21A-E Yaskawa Electric

Corporation

1 1

C 21 CPU Unit JZNC-YRK21-1E Yaskawa Electric

Corporation

1 1

C 22 Power ON Unit JZRCR-YPU5□-Δ Yaskawa Electric

Corporation

1 1

C 23 Control Power

Supply Unit

JZNC-YPS21-E Yaskawa Electric

1 1 Corporation C 24 Capacitor Module SRDA-CUA492AA Yaskawa Electric

Corporation

1 1

C 25 Programming

Pendant

JZRCR-YPP-21-1 Yaskawa Electric

1 1 With Cable Corporation

(8M)

5 Replacing Parts 5.4 Recommended Spare Parts

Table 5-6: Recommended Spare Parts List of DX200 for MS210

Rank Parts

Name Type Manufacturer Qty Qty

Remarks

No.

per

Unit A 1 Battery ER6VC3N 3.6V TOSHIBA BATTERY

CO., LTD.

5-38

1 1

A 2 Control Power

Supply Unit Cooling Fan

1 1

A 3 Fan for the Heat

Exchanger

JZNC-YZU21-E Yaskawa Electric

Corporation

4715MS-22W-B50-BA2 Minebea Co., Ltd 2 2

A 4 Backside Duct Fan 4715MS-22T-B50-B00 or

11938MB-B2N-EA-01

Minebea Co., Ltd 3 3

A 5 AC Control Power

Supply Fuse

0215010MXP LITTEL 2 2

A 6 AC Cooling Fan

Fuse

2 2

A 7 24VDC Fuse for I/O

Brake Power Supply Fuse for External Axes

GP25 2.5A, 250V Daito

Communication Apparatus Co., Ltd. 02173.15P 3.15A, 250V LITTEL 3 3

A 8 PG Power Supply

Fuse

1 1

A 9 DC24V Fuse for

I/O

HM10 1A, 250V Daito

Communication Apparatus Co., Ltd. 0217002P 2A, 250V LITTEL 1 1

B 10 Amplifier 1, 2, 3 SRDA-SDA71A01A-E Yaskawa Electric

Corporation

2 2

B 11 Amplifier 4, 5, 6 SRDA-SDA35A01A-E Yaskawa Electric

Corporation

3 3

B 12 Major Axes Control

Circuit Board

SRDA-EAXA21A Yaskawa Electric

1 1 Corporation B 13 CPU Circuit Board JANCD-YCP21-E Yaskawa Electric

Corporation

1 1

B 14 Robot I/F Circuit

Board

1 1

B 15 Machine Safety

CPU Circuit Board

JANCD-YIF01-□E Yaskawa Electric

Corporation

1 1

B 16 Machine Safety I/O Logic Circuit Board

JANCD-YSF21-E Yaskawa Electric

Corporation

1 1

B 17 Universal I/O Circuit Board

JANCD-YSF22□-E Yaskawa Electric

Corporation

1 1

B 18 Brake Circuit

Board

JANCD-YIO21-E Yaskawa Electric

Corporation JANCD-YBK21-3E Yaskawa Electric

1 1 Corporation B 19 Converter SRDA-COA30A21B-E Yaskawa Electric

Corporation

1 1

C 20 CPU Unit JZNC-YRK21-1E Yaskawa Electric

Corporation

1 1

C 21 Power ON Unit JZRCR-YPU5□-Δ Yaskawa Electric

Corporation

1 1

C 22 Control Power

Supply Unit

JZNC-YPS21-E Yaskawa Electric

1 1 Corporation C 23 Capacitor Module SRDA-CUA133AA Yaskawa Electric

Corporation

1 1

C 24 Programming

Pendant

JZRCR-YPP-21-1 Yaskawa Electric

1 1 With Cable Corporation

(8M)

6 Operations After Replacing Parts

6 Operations After Replacing Parts

WARNING

• Before operating the manipulator, check that the SERVO ON lamp turns OFF when the emergency stop buttons on the front door of the DX200 and the programming pendant are pressed.

Injury or damage to machinery may result if the manipulator cannot be stopped in case of an emergency.

• Observe the following precautions when performing teaching operations within the P-point maximum envelope of the manipulator:

– Be sure to use a lockout device to the safeguarding when going inside. Also, display the sign that the operation is being performed inside the safeguarding and make sure no one closes the safeguarding. – View the manipulator from the front whenever possible. – Always follow the predetermined operating procedure. – Keep in mind the emergency response measures against the manipulator’s unexpected motion toward you. – Ensure that you have a safe place to retreat in case of emergency. Improper or unintended manipulator operation may result in injury.

• Confirm that no persons are present in the P-point maximum envelope of the manipulator and that you are in a safe location before:

– Turning ON the DX200 power.

– Moving the manipulator with the programming pendant

Injury may result if anyone enters the P-point maximum envelope of the manipulator during operation.

• Always press the emergency stop button immediately if there are problems.

Emergency stop buttons are located at the upper right corner of the front door of the DX200 and on the upper right of the programming pendant.

6-1

6 Operations After Replacing Parts

6-2

CAUTION

• Perform the following inspection procedures prior to conducting manipulator teaching. If problems are found, repair them immediately, and be sure that all other necessary processing has been performed.

– Check for problems in manipulator movement.

– Check for damage to insulation and sheathing of external

wires.

– Always return the programming pendant to the hook on the

DX200 cabinet after use.

The programming pendant can be damaged if it is left in the P-point maximum envelope of the manipulator, on the floor, or near fixtures.

[\#14](#14)   
[\#14](#14)   
[\#14](#14)   
[\#14](#14)   
[\#15](#15)   
[\#16](#16)   
[\#17](#17)   
[\#18](#18)   
[\#18](#18)   
[\#18](#18)   
[\#23](#23)   
[\#26](#26)   
[\#26](#26)   
[\#28](#28)   
[\#30](#30)   
[\#30](#30)   
[\#31](#31)   
[\#31](#31)   
[\#31](#31)   
[\#32](#32)   
[\#35](#35)   
[\#35](#35)   
[\#36](#36)   
[\#36](#36)   
[\#37](#37)   
[\#38](#38)   
[\#40](#40)   
[\#41](#41)   
[\#41](#41)   
[\#43](#43)   
[\#44](#44)   
[\#45](#45)   
[\#46](#46)   
[\#47](#47)   
[\#48](#48)   
[\#52](#52)   
[\#53](#53)   
[\#54](#54)   
[\#56](#56)   
[\#56](#56)   
[\#57](#57)   
[\#60](#60)   
[\#62](#62)   
[\#63](#63)   
[\#63](#63)   
[\#64](#64)   
[\#65](#65)   
[\#66](#66)   
[\#67](#67)   
[\#68](#68)   
[\#68](#68)   
[\#70](#70)   
[\#71](#71)   
[\#72](#72)   
[\#75](#75)   
[\#76](#76)   
[\#79](#79)   
[\#81](#81)   
[\#81](#81)   
[\#82](#82)   
[\#82](#82)   
[\#84](#84)   
[\#85](#85)   
[\#86](#86)   
[\#87](#87)   
[\#88](#88)   
[\#89](#89)   
[\#89](#89)   
[\#89](#89)   
[\#90](#90)   
[\#91](#91)   
[\#93](#93)   
[\#95](#95)   
[\#96](#96)   
[\#98](#98)   
[\#98](#98)   
[\#98](#98)   
[\#99](#99)   
[\#99](#99)   
[\#99](#99)   
[\#99](#99)   
[\#100](#100)   
[\#100](#100)   
[\#100](#100)   
[\#101](#101)   
[\#102](#102)   
[\#102](#102)   
[\#102](#102)   
[\#103](#103)   
[\#103](#103)   
[\#103](#103)   
[\#104](#104)   
[\#104](#104)   
[\#105](#105)   
[\#105](#105)   
[\#106](#106)   
[\#108](#108)   
[\#108](#108)   
[\#109](#109)   
[\#111](#111)   
[\#111](#111)   
[\#112](#112)   
[\#113](#113)   
[\#113](#113)   
[\#114](#114)   
[\#115](#115)   
[\#116](#116)   
[\#116](#116)   
[\#117](#117)   
[\#117](#117)   
[\#119](#119)   
[\#120](#120)   
[\#120](#120)   
[\#120](#120)   
[\#121](#121)   
[\#122](#122)   
[\#122](#122)   
[\#123](#123)   
[\#123](#123)   
[\#124](#124)   
[\#124](#124)   
[\#125](#125)   
[\#127](#127)   
[\#128](#128)   
[\#128](#128)   
[\#128](#128)   
[\#129](#129)   
[\#130](#130)   
[\#131](#131)   
[\#131](#131)   
[\#132](#132)   
[\#132](#132)   
[\#132](#132)   
[\#133](#133)   
[\#135](#135)   
[\#135](#135)   
[\#135](#135)   
[\#137](#137)   
[\#138](#138)   
[\#139](#139)   
[\#139](#139)   
[\#140](#140)   
[\#143](#143)   
[\#147](#147)   
[\#151](#151)   
[\#156](#156)   
[\#157](#157)   
[\#159](#159)   
[\#159](#159)   
[\#159](#159)   
[\#160](#160)   
[\#161](#161)   
[\#162](#162)   
[\#162](#162)   
[\#162](#162)   
[\#162](#162)   
[\#163](#163)   
[\#163](#163)   
[\#164](#164)   
[\#164](#164)   
[\#166](#166)   
[\#166](#166)   
[\#169](#169)   
[\#172](#172)   
[\#174](#174)   
[\#174](#174)   
[\#175](#175)   
[\#176](#176)   
[\#176](#176)   
[\#177](#177)   
[\#178](#178)   
[\#179](#179)   
[\#180](#180)   
[\#181](#181)   
[\#181](#181)   
[\#182](#182)   
[\#182](#182)   
[\#185](#185)   
[\#186](#186)   
[\#186](#186)   
[\#186](#186)   
[\#186](#186)   
[\#187](#187)   
[\#187](#187)   
[\#187](#187)   
[\#189](#189)   
[\#189](#189)   
[\#189](#189)   
[\#189](#189)   
[\#190](#190)   
[\#191](#191)   
[\#191](#191)   
[\#193](#193)   
[\#195](#195)   
[\#195](#195)   
[\#195](#195)   
[\#195](#195)   
[\#196](#196)   
[\#210](#210)   
[\#210](#210)   
[\#396](#396)   
[\#396](#396)   
[\#633](#633)   
[\#633](#633)   
  
  
  
  
  
  
[\#44](#44)   
[\#44](#44)   
[\#40](#40)   
