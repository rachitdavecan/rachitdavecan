DX200 OPTIONS INSTRUCTIONS

FOR CONCURRENT I/O

Upon receipt of the product and prior to initial operation, read these instructions thoroughly, and retain for future reference.

MOTOMAN INSTRUCTIONS

MOTOMAN-□□□ INSTRUCTIONS DX200 INSTRUCTIONS DX200 OPERATOR’S MANUAL (for each purpose) DX200 MAINTENANCE MANUAL (Volume1)(Volume2)

The DX200 operator’s manual above corresponds to specific usage. Be sure to use the appropriate manual. The DX200 maintenance manual above corresponds consists of “Volume1” and “Volume2”.

MANUAL NO. RE-CKI-A465 6

MANDATORY

• This manual explains the Concurrent I/O of the DX200 system. Read this manual carefully and be sure to understand its contents before handling the DX200.

• General items related to safety are listed in Chapter 1: Safety of the DX200 Instructions. To ensure correct and safe operation, carefully read the DX200 Instructions before reading this manual.

CAUTION

• Some drawings in this manual are shown with the protective covers or shields removed for clarity. Be sure all covers and shields are replaced before operating this product.

• The drawings and photos in this manual are representative examples and differences may exist between them and the delivered product.

• YASKAWA may modify this model without notice when necessary due to product improvements, modifications, or changes in specifications.

• If such modification is made, the manual number will also be revised.

• If your copy of the manual is damaged or lost, contact a YASKAWA representative to order a new copy. The representatives are listed on the back cover. Be sure to tell the representative the manual number listed on the front cover.

• YASKAWA is not responsible for incidents arising from unauthorized modification of its products. Unauthorized modification voids your product's warranty.

ii

Notes for Safe Operation

Read this manual carefully before installation, operation, maintenance, or inspection of the DX200.

In this manual, the Notes for Safe Operation are classified as “DANGER”, “WARNING”, “CAUTION”, “MANDATORY” or ”PROHIBITED”.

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

• Confirm that no person is present in the P-point maximum envelope of the manipulator and that you are in a safe location before: - Turning ON the DX200 power - Moving the manipulator with the programming pendant - Running the system in the check mode - Performing automatic operations

Injury may result if anyone enters the P-point maximum envelope of the manipulator during operation. Always press an emergency stop button immediately if there are problems.The emergency stop buttons are located on the right of the front door of the DX200 and the programming pendant.

• Observe the following precautions when performing teaching operations within the P-point maximum envelope of the manipulator: - Be sure to use a lockout device to the safeguarding when going

inside. Also,display the sign that the operation is being performed inside the safeguarding and make sure no one closes the safeguarding. - View the manipulator from the front whenever possible. - Always follow the predetermined operating procedure. - Ensure that you have a safe place to retreat in case of

emergency.

Improper or unintended manipulator operation may result in injury.

• Before operating the manipulator, check that servo power is turned OFF when the emergency stop buttons on the front door of the DX200 and programming pendant are pressed. When the servo power is turned OFF, the SERVO ON LED on the programming pendant is turned OFF.

Injury or damage to machinery may result if the emergency stop circuit cannot stop the manipulator during an emergency. The manipulator should not be used if the emergency stop buttons do not function.

Fig. : Emergency Stop Button

• Once the emergency stop button is released, clear the cell of all items which could interfere with the operation of the manipulator. Then turn the servo power ON.

Injury may result from unintentional or unexpected manipulator motion.

Fig. : Release of Emergency Stop

TURN

iv

CAUTION

• Perform the following inspection procedures prior to conducting manipulator teaching. If problems are found, repair them immediately, and be sure that all other necessary processing has been performed. -Check for problems in manipulator movement. -Check for damage to insulation and sheathing of external wires.

• Always return the programming pendant to the hook on the DX200 cabinet after use.

The programming pendant can be damaged if it is left in the P-point maximum envelope of the manipulator’s work area, on the floor, or near fixtures.

• Read and understand the Explanation of the Warning Labels before operating the manipulator.

Definition of Terms Used Often in This Manual

The MOTOMAN is the YASKAWA industrial robot product.

The MOTOMAN usually consists of the manipulator, the controller, the programming pendant, and supply cables.

In this manual, the equipment is designated as follows.

Equipment Manual Designation

DX200 controller DX200

DX200 programming pendant Programming pendant Cable between the manipulator and the controller

Manipulator cable

v

Descriptions of the programming pendant keys, buttons, and displays are shown as follows:

Equipment Manual Designation

Programming Pendant

Description of the Operation Procedure

In the explanation of the operation procedure, the expression "Select • • • " means that the cursor is moved to the object item and \[SELECT\] is pressed, or that the item is directly selected by touching the screen.

Registered Trademark

In this manual, names of companies, corporations, or products are trademarks, registered trademarks, or brand names for each company or corporation. The indications of (R) and TM are omitted.

Character Keys /Symbol Keys

The keys which have characters or its symbol printed on them are denoted with \[ \]. ex. \[ENTER\] Axis Keys /Numeric Keys

\[Axis Key\] and \[Numeric Key\] are generic names for the keys for axis operation and number input. Keys pressed simultaneously

When two keys are to be pressed simultaneously, the keys are shown with a “+” sign between them, ex. \[SHIFT\]+\[COORD\] Displays The menu displayed in the programming

pendant is denoted with { }. ex. {JOB}

vi

Contents

1 Concurrent I/O ................................................................................................................................ 1-1

1.1 Features of Concurrent I/O................................................................................................ 1-1

1.2 Construction and Specifications of the Concurrent I/O...................................................... 1-2

2 Classification of I/O Signals ............................................................................................................ 2-1

2.1 I/O Signals ......................................................................................................................... 2-2

2.1.1 Meaning of Number.............................................................................................. 2-2

2.2 Register ............................................................................................................................. 2-4

3 Configuration of I/O Signals............................................................................................................ 3-1

3.1 Arc Welding ....................................................................................................................... 3-1

3.2 Handling, Spot Welding, and General-Purpose Applications ............................................ 3-2

4 Specific I/O Signals......................................................................................................................... 4-1

4.1 Specific Input Signals for All Applications.......................................................................... 4-1

4.2 Specific Input Signals for Arc Welding............................................................................. 4-13

4.2.1 Device 1 ............................................................................................................. 4-13

4.2.2 Device 2 ............................................................................................................. 4-14

4.2.3 Device 3 ............................................................................................................. 4-15

4.2.4 Device 4 ............................................................................................................. 4-16

4.2.5 Device 5 ............................................................................................................. 4-17

4.2.6 Device 6 ............................................................................................................. 4-18

4.2.7 Device 7 ............................................................................................................. 4-19

4.2.8 Device 8 ............................................................................................................. 4-20

4.3 Specific Input Signals for Handling.................................................................................. 4-21

4.3.1 Device 1 ............................................................................................................. 4-21

4.3.2 Device 2 ............................................................................................................. 4-22

4.3.3 Device 3 ............................................................................................................. 4-23

4.3.4 Device 4 ............................................................................................................. 4-24

4.3.5 Device 5 ............................................................................................................. 4-25

4.3.6 Device 6 ............................................................................................................. 4-26

4.3.7 Device 7 ............................................................................................................. 4-27

4.3.8 Device 8 ............................................................................................................. 4-28

4.4 Specific Input Signals for Spot Welding........................................................................... 4-29

4.4.1 Device 1 ............................................................................................................. 4-29

4.4.2 Device 2 ............................................................................................................. 4-30

vii

Contents

4.4.3 Device 3.............................................................................................................. 4-31

4.4.4 Device 4.............................................................................................................. 4-32

4.4.5 Device 5.............................................................................................................. 4-33

4.4.6 Device 6.............................................................................................................. 4-34

4.4.7 Device 7.............................................................................................................. 4-35

4.4.8 Device 8.............................................................................................................. 4-36

4.5 Specific Input Signals for General-Purpose Applications.................................................4-37

4.5.1 Device 1.............................................................................................................. 4-37

4.5.2 Device 2.............................................................................................................. 4-38

4.5.3 Device 3.............................................................................................................. 4-39

4.5.4 Device 4.............................................................................................................. 4-40

4.5.5 Device 5.............................................................................................................. 4-41

4.5.6 Device 6.............................................................................................................. 4-42

4.5.7 Device 7.............................................................................................................. 4-43

4.5.8 Device 8.............................................................................................................. 4-44

4.6 Specific Input Signals: Explanation..................................................................................4-45

4.6.1 Alarm and Message Display...............................................................................4-45

4.6.2 Selecting Mode/Cycle and Calling Master Job ...................................................4-48

4.6.3 Start and Stop Signals........................................................................................4-50

4.6.4 Operating Instructions......................................................................................... 4-52

4.6.5 General Signals .................................................................................................. 4-57

4.6.6 Independent Control Signals (Optional)..............................................................4-58

4.6.7 Signals for Arc Welding ......................................................................................4-59

4.6.8 Signals for Handling............................................................................................4-63

4.6.9 Signals for Spot Welding ....................................................................................4-64

4.6.10 Signals for General-Purpose Applications........................................................4-65

4.7 Specific Output Signals for All Applications .....................................................................4-66

4.8 Specific Output Signals for Arc Welding ..........................................................................4-82

4.8.1 Device 1.............................................................................................................. 4-82

4.8.2 Device 2.............................................................................................................. 4-83

4.8.3 Device 3.............................................................................................................. 4-84

4.8.4 Device 4.............................................................................................................. 4-85

4.8.5 Device 5.............................................................................................................. 4-86

4.8.6 Device 6.............................................................................................................. 4-87

4.8.7 Device 7.............................................................................................................. 4-88

viii

Contents

4.8.8 Device 8 ............................................................................................................. 4-89

4.9 Specific Output Signals for Handling ............................................................................... 4-90

4.9.1 Device 1 ............................................................................................................. 4-90

4.9.2 Device 2 ............................................................................................................. 4-91

4.9.3 Device 3 ............................................................................................................. 4-92

4.9.4 Device 4 ............................................................................................................. 4-93

4.9.5 Device 5 ............................................................................................................. 4-94

4.9.6 Device 6 ............................................................................................................. 4-95

4.9.7 Device 7 ............................................................................................................. 4-96

4.9.8 Device 8 ............................................................................................................. 4-97

4.10 Specific Output Signals for Spot Welding...................................................................... 4-98

4.10.1 Device 1 ........................................................................................................... 4-98

4.10.2 Device 2 ........................................................................................................... 4-99

4.10.3 Device 3 ......................................................................................................... 4-100

4.10.4 Device 4 ......................................................................................................... 4-101

4.10.5 Device 5 ......................................................................................................... 4-102

4.10.6 Device 6 ......................................................................................................... 4-103

4.10.7 Device 7 ......................................................................................................... 4-104

4.10.8 Device 8 ......................................................................................................... 4-105

4.11 Specific Output Signals for General-Purpose Applications.......................................... 4-106

4.11.1 Device 1 ......................................................................................................... 4-106

4.11.2 Device 2 ......................................................................................................... 4-107

4.11.3 Device 3 ......................................................................................................... 4-108

4.11.4 Device 4 ......................................................................................................... 4-109

4.11.5 Device 5 ......................................................................................................... 4-110

4.11.6 Device 6 ......................................................................................................... 4-111

4.11.7 Device 7 ......................................................................................................... 4-112

4.11.8 Device 8 ......................................................................................................... 4-113

4.12 Specific Output Signals: Explanation........................................................................... 4-114

4.12.1 Alarms and Messages Display ....................................................................... 4-114

4.12.2 Setting of Mode / Cycle and Particular Play Operation .................................. 4-116

4.12.3 Start and Stop Signals.................................................................................... 4-117

4.12.4 Interference Signals ....................................................................................... 4-121

4.12.5 Arithmetic Instruction Signal........................................................................... 4-122

4.12.6 General Signals .............................................................................................. 4-122

ix

Contents

4.12.7 Signals During Operation and for Jog Offset Junction (Optional)...................4-124

4.12.8 Signals for Servo Float Function (Optional)....................................................4-126

4.12.9 Signals for Arc Welding ..................................................................................4-127

4.12.10 Signals for Handling......................................................................................4-131

4.12.11 Signals for Spot Welding .............................................................................4-132

4.12.12 Signals for General-Purpose Applications....................................................4-133

5 Internal Signal Used in Standard Ladder ........................................................................................5-1

5.1 Signals for Arc Welding......................................................................................................5-1

5.2 Signals for Handling...........................................................................................................5-3

5.3 Signals for Spot Welding....................................................................................................5-4

5.4 Signals for General-Purpose Applications .........................................................................5-5

6 Internal Control Status Signals........................................................................................................6-1

6.1 Internal Control Status Signals ..........................................................................................6-1

6.1.1 Internal Control Status Signal (Monitor)..............................................................6-15

7 Pseudo Input Signals ...................................................................................................................... 7-1

7.1 Pseudo Input Signals.........................................................................................................7-1

8 Network I/O Signals ........................................................................................................................ 8-1

9 Interface Panel Signals ................................................................................................................... 9-1

10 I/O Except Concurrent I/O...........................................................................................................10-1

10.1 Hardware Specific Input.................................................................................................10-1

10.2 I/O Except Concurrent I/O: Explanation.........................................................................10-2

11 Register.......................................................................................................................................11-1

11.1 Common Usage for All Applications ..............................................................................11-1

11.1.1 General Register............................................................................................... 11-1

11.1.2 System Register ............................................................................................... 11-3

11.2 Arc Welding.................................................................................................................... 11-5

11.3 Handling.........................................................................................................................11-7

11.4 General Purposes .......................................................................................................... 11-9

11.5 Spot Welding................................................................................................................ 11-11

12 Standard Ladder Program...........................................................................................................12-1

12.1 List of Usable Instructions..............................................................................................12-1

x

Contents

12.2 Instruction Description ................................................................................................... 12-7

12.2.1 STR Instruction................................................................................................. 12-7

12.2.2 STR-NOT Instruction ........................................................................................ 12-7

12.2.3 AND Instruction ................................................................................................ 12-8

12.2.4 AND-NOT Instruction........................................................................................ 12-8

12.2.5 OR Instruction .................................................................................................. 12-8

12.2.6 OR-NOT Instruction.......................................................................................... 12-9

12.2.7 AND-STR Instruction ........................................................................................ 12-9

12.2.8 OR-STR Instruction ........................................................................................ 12-10

12.2.9 OUT Instruction .............................................................................................. 12-10

12.2.10 PART Instruction .......................................................................................... 12-11

12.2.11 END Instruction ............................................................................................ 12-11

12.2.12 TMR Instruction ............................................................................................ 12-12

12.2.13 CNT Instruction............................................................................................. 12-13

12.2.14 GSTR Instruction / GOUT Instruction........................................................... 12-14

12.2.15 PLS Instruction ............................................................................................. 12-15

12.2.16 PLF Instruction ............................................................................................. 12-16

12.2.17 ADD Instruction ............................................................................................ 12-17

12.2.18 SUB Instruction ............................................................................................ 12-18

12.2.19 MUL Instruction ............................................................................................ 12-19

12.2.20 DIV Instruction .............................................................................................. 12-20

12.2.21 MOD Instruction............................................................................................ 12-21

12.2.22 BIN Instruction .............................................................................................. 12-22

12.2.23 BCD Instruction ............................................................................................ 12-23

12.2.24 MOV Instruction............................................................................................ 12-24

12.2.25 WAND Instruction ......................................................................................... 12-25

12.2.26 WOR Instruction ........................................................................................... 12-26

12.2.27 WXOR Instruction......................................................................................... 12-27

12.2.28 WNOT Instruction ......................................................................................... 12-28

12.2.29 SHL Instruction ............................................................................................. 12-29

12.2.30 SHR Instruction ............................................................................................ 12-30

12.2.31 ROL Instruction ............................................................................................ 12-31

12.2.32 ROR Instruction ............................................................................................ 12-32

12.2.33 BMOV Instruction ......................................................................................... 12-33

12.2.34 CMP Instruction ............................................................................................ 12-34

xi

Contents

12.3 Arithmetic Flag ............................................................................................................. 12-35

12.3.1 Flag Type........................................................................................................ 12-35

12.3.2 Flag Transition Under Scanning .....................................................................12-35

12.4 Arc Welding.................................................................................................................. 12-36

12.4.1 Ladder Program List ....................................................................................... 12-36

12.4.2 I/O Alarm......................................................................................................... 12-49

12.4.3 I/O Message ................................................................................................... 12-50

12.4.4 USER OPEN SIGNALS .................................................................................. 12-51

12.5 Handling.......................................................................................................................12-54

12.5.1 LADDER PROGRAM LIST ............................................................................. 12-54

12.5.2 I/O ALARM...................................................................................................... 12-59

12.5.3 I/O Message ................................................................................................... 12-60

12.6 Spot Welding................................................................................................................ 12-61

12.6.1 Ladder Program List ....................................................................................... 12-61

12.6.2 I/O Alarm......................................................................................................... 12-66

12.6.3 I/O Message ................................................................................................... 12-67

12.7 General-Purpose Applications ..................................................................................... 12-68

12.7.1 LADDER PROGRAM LIST ............................................................................. 12-68

12.7.2 I/O ALARM...................................................................................................... 12-72

12.7.3 I/O MESSAGE ................................................................................................ 12-73

13 How to Monitor Signals ............................................................................................................... 13-1

13.1 Monitoring I/O Signals....................................................................................................13-1

13.1.1 I/O Windows ..................................................................................................... 13-1

13.2 I/O Status Window ......................................................................................................... 13-3

13.2.1 Signal Name Registration ................................................................................. 13-4

13.2.2 Changing Signal Status from Universal Output Status Window .......................13-6

13.2.3 Changing Signal Status from Universal Input Status Window..........................13-7 13.2.3.1 Batch Selection of SIM ...................................................................... 13-10 13.2.3.2 Batch Cancellation of SIM ................................................................. 13-11 13.2.3.3 IO Simulation Search.........................................................................13-12

13.2.4 Changing Signal Status from External Output Status Window.......................13-15 13.2.4.1 Batch Selection of SIM ...................................................................... 13-18 13.2.4.2 Batch Cancellation of SIM ................................................................. 13-19 13.2.4.3 IO Simulation Search.........................................................................13-20

13.2.5 Changing Signal Status from External Input Status Window..........................13-23 13.2.5.1 Batch Selection of SIM ...................................................................... 13-26

xii

Contents

13.2.5.2 Batch Cancellation of SIM................................................................. 13-27 13.2.5.3 IO Simulation Search ........................................................................ 13-28

13.3 Pseudo Input Signal Window....................................................................................... 13-31

13.3.1 Check of Pseudo Input Signal State............................................................... 13-31

13.3.2 Change of Pseudo Input Signal State ............................................................ 13-32

13.3.3 Signal Name Registration............................................................................... 13-33

13.4 Register Window.......................................................................................................... 13-35

13.4.1 Check Registers ............................................................................................. 13-35

13.4.2 Register Setting .............................................................................................. 13-36

13.4.3 Signal Name Registration............................................................................... 13-38

13.5 Servo Power Status Window ....................................................................................... 13-40

13.6 Analog Output Window................................................................................................ 13-41

13.6.1 OPERATION .................................................................................................. 13-42

13.7 I/O Messages and I/O Alarms..................................................................................... 13-43

13.7.1 Displayed for User Section............................................................................. 13-43

13.7.2 Registered User Section................................................................................. 13-44

13.8 Ladder Program Window............................................................................................. 13-45

13.9 IO Simulation List Window........................................................................................... 13-48

14 Editing Ladder Programs ............................................................................................................ 14-1

14.1 Flow of Data by Ladder Programs................................................................................. 14-1

14.2 Editing by Mnemonic and Ladder Editor Program......................................................... 14-3

14.3 Mnemonic Editing Window ............................................................................................ 14-4

14.3.1 Basic Operation ................................................................................................ 14-4

14.3.2 Editing Operation.............................................................................................. 14-6 14.3.2.1 Inserting Instruction ............................................................................. 14-6 14.3.2.2 Changing Instructions ......................................................................... 14-8 14.3.2.3 Delete Instructions ............................................................................ 14-10 14.3.2.4 Editing Operands .............................................................................. 14-11 14.3.2.5 Cancelling Editing ............................................................................. 14-13

14.3.3 Compile .......................................................................................................... 14-14

14.3.4 Search............................................................................................................14-15 14.3.4.1 Top Line, End Line ............................................................................ 14-16 14.3.4.2 Search for Line No. and Block No..................................................... 14-16 14.3.4.3 Search for Relay No. and Register No.............................................. 14-17

14.4 Loading a Ladder Program with Different System Section.......................................... 14-18

15 Clearing Signals.......................................................................................................................... 15-1

xiii

Contents

15.1 Clearing the Universal Output Signals...........................................................................15-1

15.1.1 Clearing Signals When Powering ON...............................................................15-1

15.1.2 Clearing Signals When Changing the Teach/Play Mode..................................15-2

15.2 Clearing the Interface Panel Signals..............................................................................15-9

15.2.1 Clearing Signals When Powering ON...............................................................15-9

15.3 Clearing the Auxiliary Relay Signals............................................................................15-10

15.3.1 Clearing Signals When Powering ON.............................................................15-10

15.4 Clearing the Universal Register ................................................................................... 15-14

15.4.1 Clearing Registers When Powering ON .........................................................15-14

xiv

1 Concurrent I/O 1.1 Features of Concurrent I/O

1 Concurrent I/O

Concurrent I/O control is an I/O control function that processes controls relative to the DX200 I/O independent of the manipulator operation (in parallel with manipulator operation).

1.1 Features of Concurrent I/O

Terminals and connectors to which I/O signals are connected can be used effectively.

Terminals and connectors are provided for connecting I/O signals. Although the number of connections is limited, the terminals can be used effectively because only the necessary signals can be selected and connected to the desired terminal.

Instructions relative to the I/O (Robot Language: INFORM III) can be simplified for smooth manipulator operation.

Fixed procedures relative to the I/O can be registered as independent ladder programs, thus enabling simplification of I/O instructions of the job (operation program) and reducing interruptions.

Reserved signals can be accepted while the manipulator is operating.

Reserved signals can be accepted during operation since manipulator operation processing and I/O processing can be executed at the same time.

1-1

1 Concurrent I/O 1.2 Construction and Specifications of the Concurrent I/O

1.2 Construction and Specifications of the Concurrent I/O

The Concurrent I/O consists of the following two blocks.

Fig. 1-1: Construction of Concurrent I/O Ladder Program

System Ladder Section

1-2

SYSTEM LADDER SECTION (PART 1)

USER LADDER SECTION (PART 2)

A standard ladder selected for your applications is prepared at the factory. For more information, see chapter 12 “Standard Ladder Program” The ladder program cannot be edited. User Ladder Section

Specification of signal connections and interface signal with system ladder are prepared at the factory. The ladder program can be edited including these signals.

1 Concurrent I/O 1.2 Construction and Specifications of the Concurrent I/O

Table 1-1: Concurrent I/O Specifications

Item Contents Control Method Scan control by stored program

Programming Relay ladder program symbology Scan Time 4 msec

Memory Capacity 20000 steps Number of Instructions 35 types

General Input Port 4096 points (Concurrent I/O → Manipulator Control Section) General Output Port 4096 points (Concurrent I/O ← Manipulator Control Section)

Specific Input Port 1280 points including unspecified signals (Concurrent I/O → Manipulator Control

Section) Specific Output Port 2400 points including unspecified signals (Concurrent I/O ← Manipulator Control

Section) Hardware Status Signal Points

1-3 1600 points (Concurrent I/O ← Manipulator Control Section)

Auxiliary Relays 7992 points External Inputs 4096 points

External Outputs 4096 points Register

(Numeric Data)

General Register 560 points (0-65535) System Register 360 points (0-65535) Analog output register 40 points (0-65535) Analog input register 40 points (0-65535) Pseudo Input Signal Points 160 points (Concurrent I/O ← System Parameter)

Power Failure Protective Function

Ladder Program (Battery Back-Up) Output status is reset. Diagnostic Functions Error Detection of CPU, system program and ladder programs.

Ladder programming error detection as follows: Double Use of Output Relay No END Instruction Circuit Error Format Error Exceeded Program Capacity

Monitor Function Monitor each signal status in concurrent I/O ON CRT window.

NOTE

• Although the scan time is as mentioned above, please keep ON or OFF status of the inputting signal sufficiently longer than the scan time so that the signal is correctly recognized.

• When sending or receiving multiple-bit binary data, unex- pected data may be sent or received due to an improper signal caused by a board failure, etc. When sending or receiving binary data, confirm the setting of parity check and check the signal in the JOB.

2 Classification of I/O Signals

2 Classification of I/O Signals

Table 2-1: Classification of I/O Signals

Logic Name

2-1 Classification Description Range

0 xxxx General Input Referenced with input instruction of the job 00010 - 05127 (4096 signals)

1 xxxx General Output Referenced with output instruction of the job 10010 - 15127 (4096 signals) 2 xxxx External Input Signal No. corresponding to the input terminal 20010 - 25127 (4096 signals) 3 xxxx External Output Signal No. corresponding to the output

terminal

30010 - 35127 (4096 signals)

4 xxxx Specific Input Signal to change the operating condition of the robot 40010 - 41607 (1280 signals) 5 xxxx Specific Output Signal notifying the operating condition of the robot 50010 - 53007 (2400 signals) 6 xxxx Interface Panel

Input

Signal notifying the operating condition of the interface panel

60010 - 60647 (512 signals)

7 xxxx Auxiliary Relay Auxiliary relay in the concurrent I/O 70010 - 79997 (7992 signals) 80 xxx/ 81 xxx/ 82 xxx

Control Status Monitoring of the hardware signal status of the robot

control section

80010 - 82007 (1600 signals)

82 xxx Pseudo Input Pseudo input relay reading from the system

parameter

82010 - 82207 (160 signals)

27 xxx Network Input Input signal from the network device 27010 - 29567 (2048 signals)

37 xxx Network Output Input signal to the network device 37010 - 39567 (2048 signals) M xxx Register 1 word data (16 bits)

General Register: M000 - M559 Analog Output Register: M560 - M599 Analog Input Register: M600 - M639 System Register: M640 - M999

M000 - M999 (1000 signals)

2 Classification of I/O Signals 2.1 I/O Signals

2.1 I/O Signals

2.1.1 Meaning of Number

The I/O processing part and the manipulator operation processing part are connected by "Logical I/O". However, for the function, they are separated as a quite independent function. How to handle each signal is also different from the manipulator operation processing part.

In ladder programming, to specify each signal unitedly, the number is set to as follows. "Relay number" is specified by the numerical value of five digits. This numerical value is composed of the following three information.

0 0 20 3

(c) Relay No. in Specified Channel

(b) Specified Channel No. (a) Specified Block No.

1\. Specified Block Number

This is divided into the following block.

\[0\] General Input

\[1\] General Output

\[2 (0-5)\] Input Terminal

\[3 (0-5)\] Output Terminal

\[4\] Specified Input

\[5\] Specified Output

\[8 (2)\] Pseudo Input

\[2 (7-9)\] Network Input

\[3 (7-9)\] Network Output

\[7\] Auxiliary Relay

(Internal Relay)

\[8 (0/1)\] Control Input

2-2

Logic I/O

Physical I/O

\[6\] Interface Panel Input

I/O Internal Processing

Hard Signal Monitor

2 Classification of I/O Signals 2.1 I/O Signals

2\. Specified Channel Number

Eight signals are defined as one channel.

\[001\] Last eight signals

\[nnn\] Last eight signals

Refer to the under mentioned table for concrete channel number.

3\. Relay Number in Specified Channel

One of eight signals is specified by numerical value (0-7).

Channel No. nnn

7 6 5 4 3 2 1 0

Bit No. (Relay No.) m As for each block, a minimum digit is specified by the numerical value to 0-7 for a relay number as understood from the table. In a word, it is a serial number which omits 8 and 9. Moreover, the first relay number of each block starts from xxx10 because channel number enters between digits of 10, 100, and 1000. The relay number will be specified by the numerical value of the fifth digit in the frame. Block Number: 0 Relay Number: 0 nnn m

nn:

Channel01

00019 00018 00017 00016 00015 00014 00013 00012 00011 00010

Channel02

00029 00028 00027 00026 00025 00024 00023 00022 00021 00020

Channel03

00039 00038 00037 00036 00035 00034 00033 00032 00031 00030

Channel04

00049 00048 00047 00046 00045 00044 00043 00042 00041 00040

Channel05

00059 00058 00057 00056 00055 00054 00053 00052 00051 00050

Channel06

00069 00068 00067 00066 00065 00064 00063 00062 00061 00060

There are no relays which correspond to these numbers. (These numbers cannot be used.)

NOTE The relay is occasionally treated by the units (8 bits) of the byte (channel) or the units (16bits) of the word.

2-3

2 Classification of I/O Signals 2.2 Register

2.2 Register

The register is data of each every word (16 bits).

General register (M000 - M559) and analog output register (M560 - M599) are readable and writable.

System register (M640 - M999) and analog input register (M600 - M639) are readable only, and the data is set by the system.

The register is treated by the unit of one word (16 bits). NOTE

Therefore, it is not possible to handle it by the bit specifica- tion instruction (STR, AND, OR, and OUT, etc.) and the PLS instructions, etc.

1\. General Register

This is composed of one word (16 bits). Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0 M000

M001

: : M559

2\. System Register

This is composed of one word (16 bits). Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0

M640 M641

: : M999

3\. Analog Output Register

This is composed of one word (16 bits). The analog output registers (M560 - M599) correspond to the analog outputs 1 to 40. Since an ana- log output board with different digital resolution (D/A circuit) is used in common with the analog output register, the data below the resolution is cut off at output. Analog

Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0 output

AOUT01 M560 AOUT02 M561

: : : AOUT40 M599

2-4

2 Classification of I/O Signals 2.2 Register

4\. Resolution and Valid Data

8-bit resolution : Bit 8 to Bit 15 are valid data. 12-bit resolution: Bit 4 to Bit 15 are valid data. 16-bit resolution: Bit 0 to Bit 15 are valid data. Resolution Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0 8-bit

12-bit 16-bit

Regardless of the resolution, the register value per 1 V is:

1 (V) = 32767 (7fffH) / 14 (V) =

2340 (924H)

Output Voltage

\+14 V

8000 H

0 V

7fffH Register Value (Hexadecimal)

\-14 V

SUPPLE -MENT

5\. Analog Input Register

This is composed of one word (16 bits). The analog input registers (M600 - M639) correspond to the analog inputs 1 to 40.

2-5

0000 H

Analog output board (JANCD-YEW01-□, JANCD-XEW01-

□, JANCD-XEW02) uses a 12-bit resolution D/A circuit.

Analog input

Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0

AIN01 M600

AIN02 M601 : : :

AIN40 M639

2 Classification of I/O Signals 2.2 Register

The register value per 1 V is:

1 (V) = 32767 (7fffH) / 5 (V) =

6553 (1999H)

Input Voltage

\+5 V

8000 H

0 V

7fffH Register Value (Hexadecimal)

\-5 V

6\. Numeric Data

Binary number is the one that the numeric data was expressed by 1(ON) and 0(OFF). Internal data of a usual computer is expressed by the binary number. On the other hand, BCD (Binary Code Decimal) makes one digit of the decimal number by using four bits of the binary number, that is, four digits, combines these, and shows the decimal number. The equipment connected with DX200 occasionally uses BCD as an input and a output signal. When transferring the data between these, it is necessary to convert BCD into the binary number when DX200 receives the data, and it is necessary to convert the binary num- ber into BCD when outputting the data to the equipment. It is possible to convert the data by BIN and the BCD instruction in the concurrent I/O function.

Table 2-2: Binary Number

Table 2-3: BCD

Table 2-4: Binary Number and BCD Expression of the Decimal Number

2-6

0000 H

Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0

215 214 213 212 211 210 29 28 27 26 25 24 23 22 21 20

←Digit of 1000→ ←Digit of 100→ ←Digit of 10→ ←Digit of 1→ Bit 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0

23 22 21 20 23 22 21 20 23 22 21 20 23 22 21 20

Decimal Number Binary BCD 1 0000 0000 0000 0001 0000 0000 0000 0001

12 0000 0000 0000 1100 0000 0000 0001 0010

123 0000 0000 0111 1011 0000 0001 0010 0011 1234 0000 0100 1101 0010 0001 0010 0011 0100

3 Configuration of I/O Signals 3.1 Arc Welding

3 Configuration of I/O Signals

3.1 Arc Welding

DX200

JANCD-YCP21

Control (Hardware) Status Processing Section

Control Status Signal Area

80XXX/81XXX

Operating Status/ 5XXXX Condition Processing Section

4XXXX Instruction 1XXXX Processing Section (JOB)

0XXXX

82XXX

27XXX

37XXX

MXXX

How to Monitor Signal Status

To monitor a signal, verify the signal status of the signal logic number in the I/O monitor window (refer to chapter 13.1.1 “I/O Windows” ).

3-1

Data For Analog Voltage Specific I/O Board JANCD-YEW01 34970 - 35127 24970 - 25127

m argorPr eddaLGeneral I/O Board JANCD-YIO21 30010 - 30057 20010 - 20057 O /It nerrucnoC3XXXX 2XXXX Specific I/O Area

General I/O Area

System Parameter 3XXXX

Area

Network Processing Section

2XXXX Network I/O Area

Option I/O Board

30060 - 34967 Register 20060 - 24967 Area

Programming Pendant Interface Panel

Interface Panel Area

6XXXX

3 Configuration of I/O Signals 3.2 Handling, Spot Welding, and General-Purpose Applications

3.2 Handling, Spot Welding, and General-Purpose

Applications

DX200

JANCD-YCP21

Control (Hardware) Status Processing

Control Status Signal Area Section

80XXX/81XXX

Operating Status/ Condition Processing Section

5XXXX Specific I/O Area

4XXXX

Instruction Processing Section (JOB)

General 1XXXX I/O Area

0XXXX

System 82XXX Parameter Area

Network 27XXX I/O Area

37XXX

MXXX

How to Monitor Signal Status

To monitor a signal, verify the signal status of the signal logic number in the I/O monitor window (refer to chapter 13.1.1 “I/O Windows” ).

3-2

m argorPr eddaLGeneral I/O Board JANCD-YIO21 30010 - 30057 20010 - 20057

3XXXX

Network Processing O /It nerrucnoC2XXXX

Option I/O Board Section

30060 - 35127 Register 20060 - 25127 Area

Programming Pendant Interface Panel

Interface Panel Area

6XXXX

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

4 Specific I/O Signals

4.1 Specific Input Signals for All Applications

40017 40016 40015 40014 40013 40012 40011 40010 SIN\#008 SIN\#007 SIN\#006 SIN\#005 SIN\#004 SIN\#003 SIN\#002 SIN\#001

SAFETY SPEED ALARM RESET

4-1

USER MESSAGERE QUEST

SYSTEM MESSAGERE QUEST

SYSTEM ALARM REQUEST

40027 40026 40025 40024 40023 40022 40021 40020 SIN\#016 SIN\#015 SIN\#014 SIN\#013 SIN\#012 SIN\#011 SIN\#010 SIN\#009

SUB TASK 7 ALARM REQUEST

USER ALARM REQUEST

SUB TASK 6 ALARM REQUEST

SUB TASK 5 ALARM REQUEST

SUB TASK 4 ALARM REQUEST

SUB TASK 3 ALARM REQUEST

SUB TASK 2 ALARM REQUEST

SUB TASK 1 ALARM REQUEST

40037 40036 40035 40034 40033 40032 40031 40030 SIN\#024 SIN\#023 SIN\#022 SIN\#021 SIN\#020 SIN\#019 SIN\#018 SIN\#017

SUB TASK 15 ALARM REQUEST

SUB TASK 14 ALARM REQUEST

SUB TASK 13 ALARM REQUEST

SUB TASK 12 ALARM REQUEST

SUB TASK 11 ALARM REQUEST

SUB TASK 10 ALARM REQUEST

SUB TASK 9 ALARM REQUEST

SUB TASK 8 ALARM REQUEST

40047 40046 40045 40044 40043 40042 40041 40040 SIN\#032 SIN\#031 SIN\#030 SIN\#029 SIN\#028 SIN\#027 SIN\#026 SIN\#025

PROHIBIT WEAVING

CHECK RUN

EXT SERVO ON

EXT START

CMD REMOTE SELECT

PLAY MODE SEL

TEACH MODE SEL

40057 40056 40055 40054 40053 40052 40051 40050 SIN\#040 SIN\#039 SIN\#038 SIN\#037 SIN\#036 SIN\#035 SIN\#034 SIN\#033

PROHIBIT I/O

EXT SERVO PROHIBIT

OFF 3 PP

(E-STOP CATEGORY 1)

CONTINUE CYCLE SELECT

1 CYCLE SELECT

STEP CYCLE SELECT

40067 40066 40065 40064 40063 40062 40061 40060 SIN\#048 SIN\#047 SIN\#046 SIN\#045 SIN\#044 SIN\#043 SIN\#042 SIN\#041

EXT HOLD

EXT SERVO OFF 2 (E-STOP CATEGORY 0)

EXT SERVO

OT OFF 1

RELEASE HOLD STOP REQ

SHOCK EDIT LOCK

DETECTION INVALID

MACHINE LOCK

40077 40076 40075 40074 40073 40072 40071 40070 SIN\#056 SIN\#055 SIN\#054 SIN\#053 SIN\#052 SIN\#051 SIN\#050 SIN\#049

SUB MASTER JOB 7 CALL

SUB MASTER JOB 6 CALL

SUB MASTER JOB 5 CALL

SUB MASTER JOB 4 CALL

SUB MASTER JOB 3 CALL

SUB MASTER JOB 2 CALL

SUB MASTER JOB 1 CALL

MASTER JOB CALL

40087 40086 40085 40084 40083 40082 40081 40080 SIN\#064 SIN\#063 SIN\#062 SIN\#061 SIN\#060 SIN\#059 SIN\#058 SIN\#057

SUB MASTER JOB 15 CALL

SUB MASTER JOB 14 CALL

SUB MASTER JOB 13 CALL

SUB MASTER JOB 12 CALL

SUB MASTER JOB 11 CALL

SUB MASTER JOB 10 CALL

SUB MASTER JOB 9 CALL

SUB MASTER JOB 8 CALL

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40097 40096 40095 40094 40093 40092 40091 40090 SIN\#072 SIN\#071 SIN\#070 SIN\#069 SIN\#068 SIN\#067 SIN\#066 SIN\#065

STEP BACK R8J

4-2 STEP BACK R7J

STEP BACK R6J

STEP BACK R5J

STEP BACK R4J

STEP BACK R3J

STEP BACK R2J

STEP BACK R1J

40107 40106 40105 40104 40103 40102 40101 40100 SIN\#080 SIN\#079 SIN\#078 SIN\#077 SIN\#076 SIN\#075 SIN\#074 SIN\#073

40117 40116 40115 40114 40113 40112 40111 40110 SIN\#088 SIN\#087 SIN\#086 SIN\#085 SIN\#084 SIN\#083 SIN\#082 SIN\#081

40127 40126 40125 40124 40123 40122 40121 40120 SIN\#096 SIN\#095 SIN\#094 SIN\#093 SIN\#092 SIN\#091 SIN\#090 SIN\#089

40137 40136 40135 40134 40133 40132 40131 40130 SIN\#104 SIN\#103 SIN\#102 SIN\#101 SIN\#100 SIN\#099 SIN\#098 SIN\#097

WAIT JOB SEQ R8J

WAIT JOB SEQ R7J

WAIT JOB SEQ R6J

WAIT JOB SEQ R5J

WAIT JOB SEQ R4J

WAIT JOB SEQ R3J

WAIT JOB SEQ R2J

WAIT JOB SEQ R1J

40147 40146 40145 40144 40143 40142 40141 40140 SIN\#112 SIN\#111 SIN\#110 SIN\#109 SIN\#108 SIN\#107 SIN\#106 SIN\#105

WAIT JOB SEQ STATION 8J

WAIT JOB SEQ STATION 7J

WAIT JOB SEQ STATION 6J

WAIT JOB SEQ STATION 5J

WAIT JOB SEQ STATION 4J

WAIT JOB SEQ STATION 3J

WAIT JOB SEQ STATION 2J

WAIT JOB SEQ STATION 1J

40157 40156 40155 40154 40153 40152 40151 40150 SIN\#120 SIN\#119 SIN\#118 SIN\#117 SIN\#116 SIN\#115 SIN\#114 SIN\#113

WAIT JOB SEQ STATION 16J

WAIT JOB SEQ STATION 15J

WAIT JOB SEQ STATION 14J

WAIT JOB SEQ STATION 13J

WAIT JOB SEQ STATION 12J

WAIT JOB SEQ STATION 11J

WAIT JOB SEQ STATION 10J

WAIT JOB SEQ STATION 9J

40167 40166 40165 40164 40163 40162 40161 40160 SIN\#128 SIN\#127 SIN\#126 SIN\#125 SIN\#124 SIN\#123 SIN\#122 SIN\#121

WAIT JOB SEQ STATION 24J

WAIT JOB SEQ STATION 23J

WAIT JOB SEQ STATION 22J

WAIT JOB SEQ STATION 21J

WAIT JOB SEQ STATION 20J

WAIT JOB SEQ STATION 19J

WAIT JOB SEQ STATION 18J

WAIT JOB SEQ STATION 17J

40177 40176 40175 40174 40173 40172 40171 40170 SIN\#136 SIN\#135 SIN\#134 SIN\#133 SIN\#132 SIN\#131 SIN\#130 SIN\#129

OPE ORG RET R8

OPE ORG RET R7

OPE ORG RET R6

OPE ORG RET R5

OPE ORG RET R4

OPE ORG RET R3

OPE ORG RET R2

OPE ORG RET R1

40187 40186 40185 40184 40183 40182 40181 40180 SIN\#144 SIN\#143 SIN\#142 SIN\#141 SIN\#140 SIN\#139 SIN\#138 SIN\#137

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40197 40196 40195 40194 40193 40192 40191 40190 SIN\#152 SIN\#151 SIN\#150 SIN\#149 SIN\#148 SIN\#147 SIN\#146 SIN\#145

40207 40206 40205 40204 40203 40202 40201 40200 SIN\#160 SIN\#159 SIN\#158 SIN\#157 SIN\#156 SIN\#155 SIN\#154 SIN\#153

40217 40216 40215 40214 40213 40212 40211 40210 SIN\#168 SIN\#167 SIN\#166 SIN\#165 SIN\#164 SIN\#163 SIN\#162 SIN\#161

SYSTEM ALARM CODE (BINARY)

d5 d4 d3 d2 d1 d0

40227 40226 40225 40224 40223 40222 40221 40220 SIN\#176 SIN\#175 SIN\#174 SIN\#173 SIN\#172 SIN\#171 SIN\#170 SIN\#169

USER ALARM CODE (BINARY)

d5 d4 d3 d2 d1 d0

40237 40236 40235 40234 40233 40232 40231 40230 SIN\#184 SIN\#183 SIN\#182 SIN\#181 SIN\#180 SIN\#179 SIN\#178 SIN\#177

SYSTEM MESSAGE CODE (BINARY)

d5 d4 d3 d2 d1 d0

40247 40246 40245 40244 40243 40242 40241 40240 SIN\#192 SIN\#191 SIN\#190 SIN\#189 SIN\#188 SIN\#187 SIN\#186 SIN\#185

USER MASSAGE CODE (BINARY)

d5 d4 d3 d2 d1 d0

40257 40256 40255 40254 40253 40252 40251 40250 SIN\#200 SIN\#199 SIN\#198 SIN\#197 SIN\#196 SIN\#195 SIN\#194 SIN\#193

SUB 7 EXT START

4-3 SUB 6 EXT START

SUB 5 EXT START

SUB 4 EXT START

SUB 3 EXT START

SUB 2 EXT START

SUB 1 EXT START

MASTER EXT START

40267 40266 40265 40264 40263 40262 40261 40260 SIN\#208 SIN\#207 SIN\#206 SIN\#205 SIN\#204 SIN\#203 SIN\#202 SIN\#201

SUB 15 EXT START

SUB 14 EXT START

SUB 13 EXT START

SUB 12 EXT START

SUB 11 EXT START

SUB 10 EXT START

SUB 9 EXT START

SUB 8 EXT START

40277 40276 40275 40274 40273 40272 40271 40270 SIN\#216 SIN\#215 SIN\#214 SIN\#213 SIN\#212 SIN\#211 SIN\#210 SIN\#209

SUB 7 EXT HOLD

SUB 6 EXT HOLD

SUB 5 EXT HOLD

SUB 4 EXT HOLD

SUB 3 EXT HOLD

SUB 2 EXT HOLD

SUB 1 EXT HOLD

MASTER EXT HOLD

40287 40286 40285 40284 40283 40282 40281 40280 SIN\#224 SIN\#223 SIN\#222 SIN\#221 SIN\#220 SIN\#219 SIN\#218 SIN\#217

SUB 15 EXT HOLD

SUB 14 EXT HOLD

SUB 13 EXT HOLD

SUB 12 EXT HOLD

SUB 11 EXT HOLD

SUB 10 EXT HOLD

SUB 9 EXT HOLD

SUB 8 EXT HOLD

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40297 40296 40295 40294 40293 40292 40291 40290 SIN\#232 SIN\#231 SIN\#230 SIN\#229 SIN\#228 SIN\#227 SIN\#226 SIN\#225

40307 40306 40305 40304 40303 40302 40301 40300 SIN\#240 SIN\#239 SIN\#238 SIN\#237 SIN\#236 SIN\#235 SIN\#234 SIN\#233

40317 40316 40315 40314 40313 40312 40311 40310 SIN\#248 SIN\#247 SIN\#246 SIN\#245 SIN\#244 SIN\#243 SIN\#242 SIN\#241

40327 40326 40325 40324 40323 40322 40321 40320 SIN\#256 SIN\#255 SIN\#254 SIN\#253 SIN\#252 SIN\#251 SIN\#250 SIN\#249

40337 40336 40335 40334 40333 40332 40331 40330 SIN\#264 SIN\#263 SIN\#262 SIN\#261 SIN\#260 SIN\#259 SIN\#258 SIN\#257

40347 40346 40345 40344 40343 40342 40341 40340 SIN\#272 SIN\#271 SIN\#270 SIN\#269 SIN\#268 SIN\#267 SIN\#266 SIN\#265

40357 40356 40355 40354 40353 40352 40351 40350 SIN\#280 SIN\#279 SIN\#278 SIN\#277 SIN\#276 SIN\#275 SIN\#274 SIN\#273

40367 40366 40365 40364 40363 40362 40361 40360 SIN\#288 SIN\#287 SIN\#286 SIN\#285 SIN\#284 SIN\#283 SIN\#282 SIN\#281

40377 40376 40375 40374 40373 40372 40371 40370 SIN\#296 SIN\#295 SIN\#294 SIN\#293 SIN\#292 SIN\#291 SIN\#290 SIN\#289

40387 40386 40385 40384 40383 40382 40381 40380 SIN\#304 SIN\#303 SIN\#302 SIN\#301 SIN\#300 SIN\#299 SIN\#298 SIN\#297

4-4

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40397 40396 40395 40394 40393 40392 40391 40390 SIN\#312 SIN\#311 SIN\#310 SIN\#309 SIN\#308 SIN\#307 SIN\#306 SIN\#305

40407 40406 40405 40404 40403 40402 40401 40400 SIN\#320 SIN\#319 SIN\#318 SIN\#317 SIN\#316 SIN\#315 SIN\#314 SIN\#313

40417 40416 40415 40414 40413 40412 40411 40410 SIN\#328 SIN\#327 SIN\#326 SIN\#325 SIN\#324 SIN\#323 SIN\#322 SIN\#321

40427 40426 40425 40424 40423 40422 40421 40420 SIN\#336 SIN\#335 SIN\#334 SIN\#333 SIN\#332 SIN\#331 SIN\#330 SIN\#329

40437 40436 40435 40434 40433 40432 40431 40430 SIN\#344 SIN\#343 SIN\#342 SIN\#341 SIN\#340 SIN\#339 SIN\#338 SIN\#337

40447 40446 40445 40444 40443 40442 40441 40440 SIN\#352 SIN\#351 SIN\#350 SIN\#349 SIN\#348 SIN\#347 SIN\#346 SIN\#345

40457 40456 40455 40454 40453 40452 40451 40450 SIN\#360 SIN\#359 SIN\#358 SIN\#357 SIN\#356 SIN\#355 SIN\#354 SIN\#353

40467 40466 40465 40464 40463 40462 40461 40460 SIN\#368 SIN\#367 SIN\#366 SIN\#365 SIN\#364 SIN\#363 SIN\#362 SIN\#361

40477 40476 40475 40474 40473 40472 40471 40470 SIN\#376 SIN\#375 SIN\#374 SIN\#373 SIN\#372 SIN\#371 SIN\#370 SIN\#369

40487 40486 40485 40484 40483 40482 40481 40480 SIN\#384 SIN\#383 SIN\#382 SIN\#381 SIN\#380 SIN\#379 SIN\#378 SIN\#377

4-5

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40497 40496 40495 40494 40493 40492 40491 40490 SIN\#392 SIN\#391 SIN\#390 SIN\#389 SIN\#388 SIN\#387 SIN\#386 SIN\#385

40507 40506 40505 40504 40503 40502 40501 40500 SIN\#400 SIN\#399 SIN\#398 SIN\#397 SIN\#396 SIN\#395 SIN\#394 SIN\#393

40517 40516 40515 40514 40513 40512 40511 40510 SIN\#408 SIN\#407 SIN\#406 SIN\#405 SIN\#404 SIN\#403 SIN\#402 SIN\#401

40527 40526 40525 40524 40523 40522 40521 40520 SIN\#416 SIN\#415 SIN\#414 SIN\#413 SIN\#412 SIN\#411 SIN\#410 SIN\#409

PP BUZZER

40537 40536 40535 40534 40533 40532 40531 40530 SIN\#424 SIN\#423 SIN\#422 SIN\#421 SIN\#420 SIN\#419 SIN\#418 SIN\#417

40547 40546 40545 40544 40543 40542 40541 40540 SIN\#432 SIN\#431 SIN\#430 SIN\#429 SIN\#428 SIN\#427 SIN\#426 SIN\#425

40557 40556 40555 40554 40553 40552 40551 40550 SIN\#440 SIN\#439 SIN\#438 SIN\#437 SIN\#436 SIN\#435 SIN\#434 SIN\#433

40567 40566 40565 40564 40563 40562 40561 40560 SIN\#448 SIN\#447 SIN\#446 SIN\#445 SIN\#444 SIN\#443 SIN\#442 SIN\#441

AUTO BACKUP

40577 40576 40575 40574 40573 40572 40571 40570 SIN\#456 SIN\#455 SIN\#454 SIN\#453 SIN\#452 SIN\#451 SIN\#450 SIN\#449

40587 40586 40585 40584 40583 40582 40581 40580 SIN\#464 SIN\#463 SIN\#462 SIN\#461 SIN\#460 SIN\#459 SIN\#458 SIN\#457

ENERGY SAVER PROHIBITION

4-6

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40597 40596 40595 40594 40593 40592 40591 40590 SIN\#472 SIN\#471 SIN\#470 SIN\#469 SIN\#468 SIN\#467 SIN\#466 SIN\#465

40607 40606 40605 40604 40603 40602 40601 40600 SIN\#480 SIN\#479 SIN\#478 SIN\#477 SIN\#476 SIN\#475 SIN\#474 SIN\#473

ARC MONITOR LOGGING BACKUP CLEAR

4-7

ARC MONITOR LOGGING BACKUP SIGNAL

IO TRACE START

40617 40616 40615 40614 40613 40612 40611 40610 SIN\#488 SIN\#487 SIN\#486 SIN\#485 SIN\#484 SIN\#483 SIN\#482 SIN\#481

40627 40626 40625 40624 40623 40622 40621 40620 SIN\#496 SIN\#495 SIN\#494 SIN\#493 SIN\#492 SIN\#491 SIN\#490 SIN\#489

40637 40636 40635 40634 40633 40632 40631 40630 SIN\#504 SIN\#503 SIN\#502 SIN\#501 SIN\#500 SIN\#499 SIN\#498 SIN\#497

40647 40646 40645 40644 40643 40642 40641 40640 SIN\#512 SIN\#511 SIN\#510 SIN\#509 SIN\#508 SIN\#507 SIN\#506 SIN\#505

40657 40656 40655 40654 40653 40652 40651 40650 SIN\#520 SIN\#519 SIN\#518 SIN\#517 SIN\#516 SIN\#515 SIN\#514 SIN\#513

40667 40666 40665 40664 40663 40662 40661 40660 SIN\#528 SIN\#527 SIN\#526 SIN\#525 SIN\#524 SIN\#523 SIN\#522 SIN\#521

40677 40676 40675 40674 40673 40672 40671 40670 SIN\#536 SIN\#535 SIN\#534 SIN\#533 SIN\#532 SIN\#531 SIN\#530 SIN\#529

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40687 40686 40685 40684 40683 40682 40681 40680 SIN\#544 SIN\#543 SIN\#542 SIN\#541 SIN\#540 SIN\#539 SIN\#538 SIN\#537

40697 40696 40695 40694 40693 40692 40691 40690 SIN\#552 SIN\#551 SIN\#550 SIN\#549 SIN\#548 SIN\#547 SIN\#546 SIN\#545

40707 40706 40705 40704 40703 40702 40701 40700 SIN\#560 SIN\#559 SIN\#558 SIN\#557 SIN\#556 SIN\#555 SIN\#554 SIN\#553

40717 40716 40715 40714 40713 40712 40711 40710 SIN\#568 SIN\#567 SIN\#566 SIN\#565 SIN\#564 SIN\#563 SIN\#562 SIN\#561

40727 40726 40725 40724 40723 40722 40721 40720 SIN\#576 SIN\#575 SIN\#574 SIN\#573 SIN\#572 SIN\#571 SIN\#570 SIN\#569

40737 40736 40735 40734 40733 40732 40731 40730 SIN\#584 SIN\#583 SIN\#582 SIN\#581 SIN\#580 SIN\#579 SIN\#578 SIN\#577

40747 40746 40745 40744 40743 40742 40741 40740 SIN\#592 SIN\#591 SIN\#590 SIN\#589 SIN\#588 SIN\#587 SIN\#586 SIN\#585

40757 40756 40755 40754 40753 40752 40751 40750 SIN\#600 SIN\#599 SIN\#598 SIN\#597 SIN\#596 SIN\#595 SIN\#594 SIN\#593

40767 40766 40765 40764 40763 40762 40761 40760 SIN\#608 SIN\#607 SIN\#606 SIN\#605 SIN\#604 SIN\#603 SIN\#602 SIN\#601

40777 40776 40775 40774 40773 40772 40771 40770 SIN\#616 SIN\#615 SIN\#614 SIN\#613 SIN\#612 SIN\#611 SIN\#610 SIN\#609

4-8

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40787 40786 40785 40784 40783 40782 40781 40780 SIN\#624 SIN\#623 SIN\#622 SIN\#621 SIN\#620 SIN\#619 SIN\#618 SIN\#617 SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 8 SPIN8

4-9 SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 7 SPIN7

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 6 SPIN6

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 5 SPIN5

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 4 SPIN4

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 3 SPIN3

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 2 SPIN2

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 1 SPIN1

40797 40796 40795 40794 40793 40792 40791 40790 SIN\#632 SIN\#631 SIN\#630 SIN\#629 SIN\#628 SIN\#627 SIN\#626 SIN\#625 SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 16 SPIN16

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 15 SPIN15

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 14 SPIN14

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 13 SPIN13

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 12 SPIN12

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 11 SPIN11

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 10 SPIN10

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 9 SPIN9

40807 40806 40805 40804 40803 40802 40801 40800 SIN\#640 SIN\#639 SIN\#638 SIN\#637 SIN\#636 SIN\#635 SIN\#634 SIN\#633 SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 24 SPIN24

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 23 SPIN23

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 22 SPIN22

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 21 SPIN21

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 20 SPIN20

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 19 SPIN19

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 18 SPIN18

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 17 SPIN17

40817 40816 40815 40814 40813 40812 40811 40810 SIN\#648 SIN\#647 SIN\#646 SIN\#645 SIN\#644 SIN\#643 SIN\#642 SIN\#641 SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 32 SPIN32

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 31 SPIN31

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 30 SPIN30

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 29 SPIN29

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 28 SPIN28

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 27 SPIN27

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 26 SPIN26

SAFETY LOGIC CIRCUIT SPECIFIC INPUTS 25 SPIN25

40827 40826 40825 40824 40823 40822 40821 40820 SIN\#656 SIN\#655 SIN\#654 SIN\#653 SIN\#652 SIN\#651 SIN\#650 SIN\#649

40837 40836 40835 40834 40833 40832 40831 40830 SIN\#664 SIN\#663 SIN\#662 SIN\#661 SIN\#660 SIN\#659 SIN\#658 SIN\#657

40847 40846 40845 40844 40843 40842 40841 40840 SIN\#672 SIN\#671 SIN\#670 SIN\#669 SIN\#668 SIN\#667 SIN\#666 SIN\#665

40857 40856 40855 40854 40853 40852 40851 40850 SIN\#680 SIN\#679 SIN\#678 SIN\#677 SIN\#676 SIN\#675 SIN\#674 SIN\#673

40867 40866 40865 40864 40863 40862 40861 40860 SIN\#688 SIN\#687 SIN\#686 SIN\#685 SIN\#684 SIN\#683 SIN\#682 SIN\#681

40877 40876 40875 40874 40873 40872 40871 40870 SIN\#696 SIN\#695 SIN\#694 SIN\#693 SIN\#692 SIN\#691 SIN\#690 SIN\#689

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40887 40886 40885 40884 40883 40882 40881 40880 SIN\#704 SIN\#703 SIN\#702 SIN\#701 SIN\#700 SIN\#699 SIN\#698 SIN\#697

40897 40896 40895 40894 40893 40892 40891 40890 SIN\#712 SIN\#711 SIN\#710 SIN\#709 SIN\#708 SIN\#707 SIN\#706 SIN\#705

40907 40906 40905 40904 40903 40902 40901 40900 SIN\#720 SIN\#719 SIN\#718 SIN\#717 SIN\#716 SIN\#715 SIN\#714 SIN\#713

40917 40916 40915 40914 40913 40912 40911 40910 SIN\#728 SIN\#727 SIN\#726 SIN\#725 SIN\#724 SIN\#723 SIN\#722 SIN\#721

40927 40926 40925 40924 40923 40922 40921 40920 SIN\#736 SIN\#735 SIN\#734 SIN\#733 SIN\#732 SIN\#731 SIN\#730 SIN\#729

40937 40936 40935 40934 40933 40932 40931 40930 SIN\#744 SIN\#743 SIN\#742 SIN\#741 SIN\#740 SIN\#739 SIN\#738 SIN\#737

40947 40946 40945 40944 40943 40942 40941 40940 SIN\#752 SIN\#751 SIN\#750 SIN\#749 SIN\#748 SIN\#747 SIN\#746 SIN\#745

40957 40956 40955 40954 40953 40952 40951 40950 SIN\#760 SIN\#759 SIN\#758 SIN\#757 SIN\#756 SIN\#755 SIN\#754 SIN\#753

40967 40966 40965 40964 40963 40962 40961 40960 SIN\#768 SIN\#767 SIN\#766 SIN\#765 SIN\#764 SIN\#763 SIN\#762 SIN\#761

40977 40976 40975 40974 40973 40972 40971 40970 SIN\#776 SIN\#775 SIN\#774 SIN\#773 SIN\#772 SIN\#771 SIN\#770 SIN\#769

4-10

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

40987 40986 40985 40984 40983 40982 40981 40980 SIN\#784 SIN\#783 SIN\#782 SIN\#781 SIN\#780 SIN\#779 SIN\#778 SIN\#777

40997 40996 40995 40994 40993 40992 40991 40990 SIN\#792 SIN\#791 SIN\#790 SIN\#789 SIN\#788 SIN\#787 SIN\#786 SIN\#785

41007 41006 41005 41004 41003 41002 41001 41000 SIN\#800 SIN\#799 SIN\#798 SIN\#797 SIN\#796 SIN\#795 SIN\#794 SIN\#793

41017 41016 41015 41014 41013 41012 41011 41010 SIN\#808 SIN\#807 SIN\#806 SIN\#805 SIN\#804 SIN\#803 SIN\#802 SIN\#801

41027 41026 41025 41024 41023 41022 41021 41020 SIN\#816 SIN\#815 SIN\#814 SIN\#813 SIN\#812 SIN\#811 SIN\#810 SIN\#809

41037 41036 41035 41034 41033 41032 41031 41030 SIN\#824 SIN\#823 SIN\#822 SIN\#821 SIN\#820 SIN\#819 SIN\#818 SIN\#817

41047 41046 41045 41044 41043 41042 41041 41040 SIN\#832 SIN\#831 SIN\#830 SIN\#829 SIN\#828 SIN\#827 SIN\#826 SIN\#825

41057 41056 41055 41054 41053 41052 41051 41050 SIN\#840 SIN\#839 SIN\#838 SIN\#837 SIN\#836 SIN\#835 SIN\#834 SIN\#833

41067 41066 41065 41064 41063 41062 41061 41060 SIN\#848 SIN\#847 SIN\#846 SIN\#845 SIN\#844 SIN\#843 SIN\#842 SIN\#841

41077 41076 41075 41074 41073 41072 41071 41070 SIN\#856 SIN\#855 SIN\#854 SIN\#853 SIN\#852 SIN\#851 SIN\#850 SIN\#849

4-11

4 Specific I/O Signals 4.1 Specific Input Signals for All Applications

41087 41086 41085 41084 41083 41082 41081 41080 SIN\#864 SIN\#863 SIN\#862 SIN\#861 SIN\#860 SIN\#859 SIN\#858 SIN\#857

41097 41096 41095 41094 41093 41092 41091 41090 SIN\#872 SIN\#871 SIN\#870 SIN\#869 SIN\#868 SIN\#867 SIN\#866 SIN\#865

41107 41106 41105 41104 41103 41102 41101 41100 SIN\#880 SIN\#879 SIN\#878 SIN\#877 SIN\#876 SIN\#875 SIN\#874 SIN\#873

41117 41116 41115 41114 41113 41112 41111 41110 SIN\#888 SIN\#887 SIN\#886 SIN\#885 SIN\#884 SIN\#883 SIN\#882 SIN\#881

41127 41126 41125 41124 41123 41122 41121 41120 SIN\#896 SIN\#895 SIN\#894 SIN\#893 SIN\#892 SIN\#891 SIN\#890 SIN\#889

4-12

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2 Specific Input Signals for Arc Welding

4.2.1 Device 1

41137 41136 41135 41134 41133 41132 41131 41130 SIN\#904 SIN\#903 SIN\#902 SIN\#901 SIN\#900 SIN\#899 SIN\#897 SIN\#897

ANTI-STICK REQUEST

4-13 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME MEASURE

WORK END ANSWER

WORK START ANSWER

41147 41146 41145 41144 41143 41142 41141 41140

SIN\#912 SIN\#911 SIN\#910 SIN\#909 SIN\#908 SIN\#907 SIN\#906 SIN\#905

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41157 41156 41155 41154 41153 41152 41151 41150 SIN\#920 SIN\#919 SIN\#918 SIN\#917 SIN\#916 SIN\#915 SIN\#914 SIN\#913

WELDING POWER ERROR OCCURRED

START LIFT

41167 41166 41165 41164 41163 41162 41161 41160

SIN\#928 SIN\#927 SIN\#926 SIN\#925 SIN\#924 SIN\#923 SIN\#922 SIN\#921

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41177 41176 41175 41174 41173 41172 41171 41170

SIN\#936 SIN\#935 SIN\#934 SIN\#933 SIN\#932 SIN\#931 SIN\#930 SIN\#929

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41187 41186 41185 41184 41183 41182 41181 41180

SIN\#944 SIN\#943 SIN\#942 SIN\#941 SIN\#940 SIN\#939 SIN\#938 SIN\#937

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.2 Device 2

41197 41196 41195 41194 41193 41192 41191 41190 SIN\#952 SIN\#951 SIN\#950 SIN\#949 SIN\#948 SIN\#947 SIN\#946 SIN\#945

ANTI-STICK REQUEST

4-14 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME

MEASURE

WORK END ANSWER

WORK START ANSWER

41207 41206 41205 41204 41203 41202 41201 41200

SIN\#960 SIN\#959 SIN\#958 SIN\#957 SIN\#956 SIN\#955 SIN\#954 SIN\#953

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41217 41216 41215 41214 41213 41212 41211 41210 SIN\#968 SIN\#967 SIN\#966 SIN\#965 SIN\#964 SIN\#963 SIN\#962 SIN\#961

WELDING POWER ERROR OCCURRED

START LIFT

41227 41226 41225 41224 41223 41222 41221 41220

SIN\#976 SIN\#975 SIN\#974 SIN\#973 SIN\#972 SIN\#971 SIN\#970 SIN\#969

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41237 41236 41235 41234 41233 41232 41231 41230

SIN\#984 SIN\#983 SIN\#982 SIN\#981 SIN\#980 SIN\#979 SIN\#978 SIN\#977

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41247 41246 41245 41244 41243 41242 41241 41240

SIN\#992 SIN\#991 SIN\#990 SIN\#989 SIN\#988 SIN\#987 SIN\#986 SIN\#985

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.3 Device 3

41257 41256 41255 41254 41253 41252 41251 41250 SIN\#1000 SIN\#999 SIN\#998 SIN\#997 SIN\#996 SIN\#995 SIN\#994 SIN\#993

ANTI-STICK REQUEST

4-15 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME

MEASURE

WORK END ANSWER

WORK START ANSWER

41267 41266 41265 41264 41263 41262 41261 41260

SIN\#1008 SIN\#1007 SIN\#1006 SIN\#1005 SIN\#1004 SIN\#1003 SIN\#1002 SIN\#1001

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41277 41276 41275 41274 41273 41272 41271 41270 SIN\#1016 SIN\#1015 SIN\#1014 SIN\#1013 SIN\#1012 SIN\#1011 SIN\#1010 SIN\#1009

WELDING POWER ERROR OCCURRED

START LIFT

41287 41286 41285 41284 41283 41282 41281 41280

SIN\#1024 SIN\#1023 SIN\#1022 SIN\#1021 SIN\#1020 SIN\#1019 SIN\#1018 SIN\#1017

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41297 41296 41295 41294 41293 41292 41291 41290

SIN\#1032 SIN\#1031 SIN\#1030 SIN\#1029 SIN\#1028 SIN\#1027 SIN\#1026 SIN\#1025

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41307 41306 41305 41304 41303 41302 41301 41300

SIN\#1040 SIN\#1039 SIN\#1038 SIN\#1037 SIN\#1036 SIN\#1035 SIN\#1034 SIN\#1033

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.4 Device 4

41317 41316 41315 41314 41313 41312 41311 41310 SIN\#1048 SIN\#1047 SIN\#1046 SIN\#1045 SIN\#1044 SIN\#1043 SIN\#1042 SIN\#1041

ANTI-STICK REQUEST

4-16 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME

MEASURE

WORK END ANSWER

WORK START ANSWER

41327 41326 41325 41324 41323 41322 41321 41320

SIN\#1056 SIN\#1055 SIN\#1054 SIN\#1053 SIN\#1052 SIN\#1051 SIN\#1050 SIN\#1049

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41337 41336 41335 41334 41333 41332 41331 41330 SIN\#1064 SIN\#1063 SIN\#1062 SIN\#1061 SIN\#1060 SIN\#1059 SIN\#1058 SIN\#1057

WELDING POWER ERROR OCCURRED

START LIFT

41347 41346 41345 41344 41343 41342 41341 41340

SIN\#1072 SIN\#1071 SIN\#1070 SIN\#1069 SIN\#1068 SIN\#1067 SIN\#1066 SIN\#1065

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41357 41356 41355 41354 41353 41352 41351 41350

SIN\#1080 SIN\#1079 SIN\#1078 SIN\#1077 SIN\#1076 SIN\#1075 SIN\#1074 SIN\#1073

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41367 41366 41365 41364 41363 41362 41361 41360

SIN\#1088 SIN\#1087 SIN\#1086 SIN\#1085 SIN\#1084 SIN\#1083 SIN\#1082 SIN\#1081

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.5 Device 5

41377 41376 41375 41374 41373 41372 41371 41370 SIN\#1096 SIN\#1095 SIN\#1094 SIN\#1093 SIN\#1092 SIN\#1091 SIN\#1090 SIN\#1089

ANTI-STICK REQUEST

4-17 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME MEASURE

WORK END ANSWER

WORK START ANSWER

41387 41386 41385 41384 41383 41382 41381 41380

SIN\#1104 SIN\#1103 SIN\#1102 SIN\#1101 SIN\#1100 SIN\#1099 SIN\#1098 SIN\#1097

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41397 41396 41395 41394 41393 41392 41391 41390 SIN\#1112 SIN\#1111 SIN\#1110 SIN\#1109 SIN\#1108 SIN\#1107 SIN\#1106 SIN\#1105

WELDING POWER ERROR OCCURRED

START LIFT

41407 41406 41405 41404 41403 41402 41401 41400

SIN\#1120 SIN\#1119 SIN\#1118 SIN\#1117 SIN\#1116 SIN\#1115 SIN\#1114 SIN\#1113

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41417 41416 41415 41414 41413 41412 41411 41410

SIN\#1128 SIN\#1127 SIN\#1126 SIN\#1125 SIN\#1124 SIN\#1123 SIN\#1122 SIN\#1121

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41427 41426 41425 41424 41423 41422 41421 41420

SIN\#1136 SIN\#1135 SIN\#1134 SIN\#1133 SIN\#1132 SIN\#1131 SIN\#1130 SIN\#1129

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.6 Device 6

41437 41436 41435 41434 41433 41432 41431 41430 SIN\#1144 SIN\#1143 SIN\#1142 SIN\#1141 SIN\#1140 SIN\#1139 SIN\#1138 SIN\#1137

ANTI-STICK REQUEST

4-18 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME

MEASURE

WORK END ANSWER

WORK START ANSWER

41447 41446 41445 41444 41443 41442 41441 41440

SIN\#1152 SIN\#1151 SIN\#1150 SIN\#1149 SIN\#1148 SIN\#1147 SIN\#1146 SIN\#1145

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41457 41456 41455 41454 41453 41452 41451 41450 SIN\#1160 SIN\#1159 SIN\#1158 SIN\#1157 SIN\#1156 SIN\#1155 SIN\#1154 SIN\#1153

WELDING POWER ERROR OCCURRED

START LIFT

41467 41466 41465 41464 41463 41462 41461 41460

SIN\#1168 SIN\#1167 SIN\#1166 SIN\#1165 SIN\#1164 SIN\#1163 SIN\#1162 SIN\#1161

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41477 41476 41475 41474 41473 41472 41471 41470

SIN\#1176 SIN\#1175 SIN\#1174 SIN\#1173 SIN\#1172 SIN\#1171 SIN\#1170 SIN\#1169

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41487 41486 41485 41484 41483 41482 41481 41480

SIN\#1184 SIN\#1183 SIN\#1182 SIN\#1181 SIN\#1180 SIN\#1179 SIN\#1178 SIN\#1177

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.7 Device 7

41497 41496 41495 41494 41493 41492 41491 41490 SIN\#1192 SIN\#1191 SIN\#1190 SIN\#1189 SIN\#1188 SIN\#1187 SIN\#1186 SIN\#1185

ANTI-STICK REQUEST

4-19 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME

MEASURE

WORK END ANSWER

WORK START ANSWER

41507 41506 41505 41504 41503 41502 41501 41500

SIN\#1200 SIN\#1199 SIN\#1198 SIN\#1197 SIN\#1196 SIN\#1195 SIN\#1194 SIN\#1193

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41517 41516 41515 41514 41513 41512 41511 41510 SIN\#1208 SIN\#1207 SIN\#1206 SIN\#1205 SIN\#1204 SIN\#1203 SIN\#1202 SIN\#1201

WELDING POWER ERROR OCCURRED

START LIFT

41527 41526 41525 41524 41523 41522 41521 41520

SIN\#1216 SIN\#1215 SIN\#1214 SIN\#1213 SIN\#1212 SIN\#1211 SIN\#1210 SIN\#1209

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41537 41536 41535 41534 41533 41532 41531 41530

SIN\#1224 SIN\#1223 SIN\#1222 SIN\#1221 SIN\#1220 SIN\#1219 SIN\#1218 SIN\#1217

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41547 41546 41545 41544 41543 41542 41541 41540

SIN\#1232 SIN\#1231 SIN\#1230 SIN\#1229 SIN\#1228 SIN\#1227 SIN\#1226 SIN\#1225

4 Specific I/O Signals 4.2 Specific Input Signals for Arc Welding

4.2.8 Device 8

41557 41556 41555 41554 41553 41552 41551 41550 SIN\#1240 SIN\#1239 SIN\#1238 SIN\#1237 SIN\#1236 SIN\#1235 SIN\#1234 SIN\#1233

ANTI-STICK REQUEST

4-20 RETRY RET REQUEST

RETRY REQUEST

NOZZLE CLEANED TIP CHANGED TIME

MEASURE

WORK END ANSWER

WORK START ANSWER

41567 41566 41565 41564 41563 41562 41561 41560

SIN\#1248 SIN\#1247 SIN\#1246 SIN\#1245 SIN\#1244 SIN\#1243 SIN\#1242 SIN\#1241

CLEAR ANTI- STICCK NO

CLEAR RESTART NO

CLEAR RETRY NO

RESTART RESET

RESTART/ WIRE

RESTART/ GAS

RESTART/ ARC

41577 41576 41575 41574 41573 41572 41571 41570 SIN\#1256 SIN\#1255 SIN\#1254 SIN\#1253 SIN\#1252 SIN\#1251 SIN\#1250 SIN\#1249

WELDING POWER ERROR OCCURRED

START LIFT

41587 41586 41585 41584 41583 41582 41581 41580

SIN\#1264 SIN\#1263 SIN\#1262 SIN\#1261 SIN\#1260 SIN\#1259 SIN\#1258 SIN\#1257

"VALID WITH ADMINISTRAT OR MODE ONLY" MSG OUTPUT

"ARC OCCURS WITH TEST RUN" MSG OUTPUT

OPERATION PROHIBITED

PROHIBIT SENSING

41597 41596 41595 41594 41593 41592 41591 41590

SIN\#1272 SIN\#1271 SIN\#1270 SIN\#1269 SIN\#1268 SIN\#1267 SIN\#1266 SIN\#1265

ARC MONITOR LOGGING EXECUTION SIGNAL

ARC MONITOR EFFECTIVE VALUE CALCULATION

ARC MONITOR MEASURMENT START

41607 41606 41605 41604 41603 41602 41601 41600

SIN\#1280 SIN\#1279 SIN\#1278 SIN\#1277 SIN\#1276 SIN\#1275 SIN\#1274 SIN\#1273

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3 Specific Input Signals for Handling

4.3.1 Device 1

41137 41136 41135 41134 41133 41132 41131 41130 SIN\#904 SIN\#903 SIN\#902 SIN\#901 SIN\#900 SIN\#899 SIN\#897 SIN\#897

TIME MEASURE

4-21

WORK END ANSWER

WORK START ANSWER

41147 41146 41145 41144 41143 41142 41141 41140

SIN\#912 SIN\#911 SIN\#910 SIN\#909 SIN\#908 SIN\#907 SIN\#906 SIN\#905

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41157 41156 41155 41154 41153 41152 41151 41150 SIN\#920 SIN\#919 SIN\#918 SIN\#917 SIN\#916 SIN\#915 SIN\#914 SIN\#913

41167 41166 41165 41164 41163 41162 41161 41160

SIN\#928 SIN\#927 SIN\#926 SIN\#925 SIN\#924 SIN\#923 SIN\#922 SIN\#921

41177 41176 41175 41174 41173 41172 41171 41170

SIN\#936 SIN\#935 SIN\#934 SIN\#933 SIN\#932 SIN\#931 SIN\#930 SIN\#929

41187 41186 41185 41184 41183 41182 41181 41180 SIN\#944 SIN\#943 SIN\#942 SIN\#941 SIN\#940 SIN\#939 SIN\#938 SIN\#937

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.2 Device 2

41197 41196 41195 41194 41193 41192 41191 41190 SIN\#952 SIN\#951 SIN\#950 SIN\#949 SIN\#948 SIN\#947 SIN\#946 SIN\#945

TIME MEASURE

4-22

WORK END ANSWER

WORK START ANSWER

41207 41206 41205 41204 41203 41202 41201 41200

SIN\#960 SIN\#959 SIN\#958 SIN\#957 SIN\#956 SIN\#955 SIN\#954 SIN\#953

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41217 41216 41215 41214 41213 41212 41211 41210 SIN\#968 SIN\#967 SIN\#966 SIN\#965 SIN\#964 SIN\#963 SIN\#962 SIN\#961

41227 41226 41225 41224 41223 41222 41221 41220

SIN\#976 SIN\#975 SIN\#974 SIN\#973 SIN\#972 SIN\#971 SIN\#970 SIN\#969

41237 41236 41235 41234 41233 41232 41231 41230

SIN\#984 SIN\#983 SIN\#982 SIN\#981 SIN\#980 SIN\#979 SIN\#978 SIN\#977

41247 41246 41245 41244 41243 41242 41241 41240 SIN\#992 SIN\#991 SIN\#990 SIN\#989 SIN\#988 SIN\#987 SIN\#986 SIN\#985

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.3 Device 3

41257 41256 41255 41254 41253 41252 41251 41250 SIN\#1000 SIN\#999 SIN\#998 SIN\#997 SIN\#996 SIN\#995 SIN\#994 SIN\#993

TIME MEASURE

4-23

WORK END ANSWER

WORK START ANSWER

41267 41266 41265 41264 41263 41262 41261 41260

SIN\#1008 SIN\#1007 SIN\#1006 SIN\#1005 SIN\#1004 SIN\#1003 SIN\#1002 SIN\#1001

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41277 41276 41275 41274 41273 41272 41271 41270 SIN\#1016 SIN\#1015 SIN\#1014 SIN\#1013 SIN\#1012 SIN\#1011 SIN\#1010 SIN\#1009

41287 41286 41285 41284 41283 41282 41281 41280

SIN\#1024 SIN\#1023 SIN\#1022 SIN\#1021 SIN\#1020 SIN\#1019 SIN\#1018 SIN\#1017

41297 41296 41295 41294 41293 41292 41291 41290

SIN\#1032 SIN\#1031 SIN\#1030 SIN\#1029 SIN\#1028 SIN\#1027 SIN\#1026 SIN\#1025

41307 41306 41305 41304 41303 41302 41301 41300 SIN\#1040 SIN\#1039 SIN\#1038 SIN\#1037 SIN\#1036 SIN\#1035 SIN\#1034 SIN\#1033

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.4 Device 4

41317 41316 41315 41314 41313 41312 41311 41310 SIN\#1048 SIN\#1047 SIN\#1046 SIN\#1045 SIN\#1044 SIN\#1043 SIN\#1042 SIN\#1041

TIME MEASURE

4-24

WORK END ANSWER

WORK START ANSWER

41327 41326 41325 41324 41323 41322 41321 41320

SIN\#1056 SIN\#1055 SIN\#1054 SIN\#1053 SIN\#1052 SIN\#1051 SIN\#1050 SIN\#1049

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41337 41336 41335 41334 41333 41332 41331 41330 SIN\#1064 SIN\#1063 SIN\#1062 SIN\#1061 SIN\#1060 SIN\#1059 SIN\#1058 SIN\#1057

41347 41346 41345 41344 41343 41342 41341 41340

SIN\#1072 SIN\#1071 SIN\#1070 SIN\#1069 SIN\#1068 SIN\#1067 SIN\#1066 SIN\#1065

41357 41356 41355 41354 41353 41352 41351 41350

SIN\#1080 SIN\#1079 SIN\#1078 SIN\#1077 SIN\#1076 SIN\#1075 SIN\#1074 SIN\#1073

41367 41366 41365 41364 41363 41362 41361 41360 SIN\#1088 SIN\#1087 SIN\#1086 SIN\#1085 SIN\#1084 SIN\#1083 SIN\#1082 SIN\#1081

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.5 Device 5

41377 41376 41375 41374 41373 41372 41371 41370 SIN\#1096 SIN\#1095 SIN\#1094 SIN\#1093 SIN\#1092 SIN\#1091 SIN\#1090 SIN\#1089

TIME MEASURE

4-25

WORK END ANSWER

WORK START ANSWER

41387 41386 41385 41384 41383 41382 41381 41380

SIN\#1104 SIN\#1103 SIN\#1102 SIN\#1101 SIN\#1100 SIN\#1099 SIN\#1098 SIN\#1097

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41397 41396 41395 41394 41393 41392 41391 41390 SIN\#1112 SIN\#1111 SIN\#1110 SIN\#1109 SIN\#1108 SIN\#1107 SIN\#1106 SIN\#1105

41407 41406 41405 41404 41403 41402 41401 41400

SIN\#1120 SIN\#1119 SIN\#1118 SIN\#1117 SIN\#1116 SIN\#1115 SIN\#1114 SIN\#1113

41417 41416 41415 41414 41413 41412 41411 41410

SIN\#1128 SIN\#1127 SIN\#1126 SIN\#1125 SIN\#1124 SIN\#1123 SIN\#1122 SIN\#1121

41427 41426 41425 41424 41423 41422 41421 41420 SIN\#1136 SIN\#1135 SIN\#1134 SIN\#1133 SIN\#1132 SIN\#1131 SIN\#1130 SIN\#1129

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.6 Device 6

41437 41436 41435 41434 41433 41432 41431 41430 SIN\#1144 SIN\#1143 SIN\#1142 SIN\#1141 SIN\#1140 SIN\#1139 SIN\#1138 SIN\#1137

TIME MEASURE

4-26

WORK END ANSWER

WORK START ANSWER

41447 41446 41445 41444 41443 41442 41441 41440

SIN\#1152 SIN\#1151 SIN\#1150 SIN\#1149 SIN\#1148 SIN\#1147 SIN\#1146 SIN\#1145

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41457 41456 41455 41454 41453 41452 41451 41450 SIN\#1160 SIN\#1159 SIN\#1158 SIN\#1157 SIN\#1156 SIN\#1155 SIN\#1154 SIN\#1153

41467 41466 41465 41464 41463 41462 41461 41460

SIN\#1168 SIN\#1167 SIN\#1166 SIN\#1165 SIN\#1164 SIN\#1163 SIN\#1162 SIN\#1161

41477 41476 41475 41474 41473 41472 41471 41470

SIN\#1176 SIN\#1175 SIN\#1174 SIN\#1173 SIN\#1172 SIN\#1171 SIN\#1170 SIN\#1169

41487 41486 41485 41484 41483 41482 41481 41480 SIN\#1184 SIN\#1183 SIN\#1182 SIN\#1181 SIN\#1180 SIN\#1179 SIN\#1178 SIN\#1177

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.7 Device 7

41497 41496 41495 41494 41493 41492 41491 41490 SIN\#1192 SIN\#1191 SIN\#1190 SIN\#1189 SIN\#1188 SIN\#1187 SIN\#1186 SIN\#1185

TIME MEASURE

4-27

WORK END ANSWER

WORK START ANSWER

41507 41506 41505 41504 41503 41502 41501 41500

SIN\#1200 SIN\#1199 SIN\#1198 SIN\#1197 SIN\#1196 SIN\#1195 SIN\#1194 SIN\#1193

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41517 41516 41515 41514 41513 41512 41511 41510 SIN\#1208 SIN\#1207 SIN\#1206 SIN\#1205 SIN\#1204 SIN\#1203 SIN\#1202 SIN\#1201

41527 41526 41525 41524 41523 41522 41521 41520

SIN\#1216 SIN\#1215 SIN\#1214 SIN\#1213 SIN\#1212 SIN\#1211 SIN\#1210 SIN\#1209

41537 41536 41535 41534 41533 41532 41531 41530

SIN\#1224 SIN\#1223 SIN\#1222 SIN\#1221 SIN\#1220 SIN\#1219 SIN\#1218 SIN\#1217

41547 41546 41545 41544 41543 41542 41541 41540 SIN\#1232 SIN\#1231 SIN\#1230 SIN\#1229 SIN\#1228 SIN\#1227 SIN\#1226 SIN\#1225

4 Specific I/O Signals 4.3 Specific Input Signals for Handling

4.3.8 Device 8

41557 41556 41555 41554 41553 41552 41551 41550 SIN\#1240 SIN\#1239 SIN\#1238 SIN\#1237 SIN\#1236 SIN\#1235 SIN\#1234 SIN\#1233

TIME MEASURE

4-28

WORK END ANSWER

WORK START ANSWER

41567 41566 41565 41564 41563 41562 41561 41560

SIN\#1248 SIN\#1247 SIN\#1246 SIN\#1245 SIN\#1244 SIN\#1243 SIN\#1242 SIN\#1241

SENSOR INPUT 8

SENSOR INPUT 7

SENSOR INPUT 6

SENSOR INPUT 5

SENSOR INPUT 4

SENSOR INPUT 3

SENSOR INPUT 2

SENSOR INPUT 1

41577 41576 41575 41574 41573 41572 41571 41570 SIN\#1256 SIN\#1255 SIN\#1254 SIN\#1253 SIN\#1252 SIN\#1251 SIN\#1250 SIN\#1249

41587 41586 41585 41584 41583 41582 41581 41580

SIN\#1264 SIN\#1263 SIN\#1262 SIN\#1261 SIN\#1260 SIN\#1259 SIN\#1258 SIN\#1257

41597 41596 41595 41594 41593 41592 41591 41590

SIN\#1272 SIN\#1271 SIN\#1270 SIN\#1269 SIN\#1268 SIN\#1267 SIN\#1266 SIN\#1265

41607 41606 41605 41604 41603 41602 41601 41600 SIN\#1280 SIN\#1279 SIN\#1278 SIN\#1277 SIN\#1276 SIN\#1275 SIN\#1274 SIN\#1273

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4 Specific Input Signals for Spot Welding

4.4.1 Device 1

41137 41136 41135 41134 41133 41132 41131 41130 SIN\#904 SIN\#903 SIN\#902 SIN\#901 SIN\#900 SIN\#899 SIN\#897 SIN\#897

WELDING STOP WELDER 1

4-29 ELECTRODE EXCHG WELDER 1

TIME MEASURE

END WORK ANSWER

WORK START ANSWER

41147 41146 41145 41144 41143 41142 41141 41140 SIN\#912 SIN\#911 SIN\#910 SIN\#909 SIN\#908 SIN\#907 SIN\#906 SIN\#905

WELDING STOP WELDER 2

ELECTRODE EXCHG WELDER 2

41157 41156 41155 41154 41153 41152 41151 41150 SIN\#920 SIN\#919 SIN\#918 SIN\#917 SIN\#916 SIN\#915 SIN\#914 SIN\#913

WELDING STOP WELDER 3

ELECTRODE EXCHG WELDER 3

41167 41166 41165 41164 41163 41162 41161 41160 SIN\#928 SIN\#927 SIN\#926 SIN\#925 SIN\#924 SIN\#923 SIN\#922 SIN\#921

WELDING STOP WELDER 4

ELECTRODE EXCHG WELDER 4

41177 41176 41175 41174 41173 41172 41171 41170 SIN\#936 SIN\#935 SIN\#934 SIN\#933 SIN\#932 SIN\#931 SIN\#930 SIN\#929

WELDING STOP WELDER 5

ELECTRODE EXCHG WELDER 5

41187 41186 41185 41184 41183 41182 41181 41180 SIN\#944 SIN\#943 SIN\#942 SIN\#941 SIN\#940 SIN\#939 SIN\#938 SIN\#937

WELDING STOP WELDER 6

ELECTRODE EXCHG WELDER 6

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.2 Device 2

41197 41196 41195 41194 41193 41192 41191 41190 SIN\#952 SIN\#951 SIN\#950 SIN\#949 SIN\#948 SIN\#947 SIN\#946 SIN\#945

WELDING STOP WELDER 7

4-30 ELECTRODE EXCHG WELDER 7

41207 41206 41205 41204 41203 41202 41201 41200

SIN\#960 SIN\#959 SIN\#958 SIN\#957 SIN\#956 SIN\#955 SIN\#954 SIN\#953

WELDING STOP WELDER 8

ELECTRODE EXCHG WELDER 8

41217 41216 41215 41214 41213 41212 41211 41210 SIN\#968 SIN\#967 SIN\#966 SIN\#965 SIN\#964 SIN\#963 SIN\#962 SIN\#961

41227 41226 41225 41224 41223 41222 41221 41220

SIN\#976 SIN\#975 SIN\#974 SIN\#973 SIN\#972 SIN\#971 SIN\#970 SIN\#969

41237 41236 41235 41234 41233 41232 41231 41230

SIN\#984 SIN\#983 SIN\#982 SIN\#981 SIN\#980 SIN\#979 SIN\#978 SIN\#977

41247 41246 41245 41244 41243 41242 41241 41240 SIN\#992 SIN\#991 SIN\#990 SIN\#989 SIN\#988 SIN\#987 SIN\#986 SIN\#985

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.3 Device 3

41257 41256 41255 41254 41253 41252 41251 41250 SIN\#1000 SIN\#999 SIN\#998 SIN\#997 SIN\#996 SIN\#995 SIN\#994 SIN\#993

41267 41266 41265 41264 41263 41262 41261 41260

SIN\#1008 SIN\#1007 SIN\#1006 SIN\#1005 SIN\#1004 SIN\#1003 SIN\#1002 SIN\#1001

41277 41276 41275 41274 41273 41272 41271 41270

SIN\#1016 SIN\#1015 SIN\#1014 SIN\#1013 SIN\#1012 SIN\#1011 SIN\#1010 SIN\#1009

41287 41286 41285 41284 41283 41282 41281 41280 SIN\#1024 SIN\#1023 SIN\#1022 SIN\#1021 SIN\#1020 SIN\#1019 SIN\#1018 SIN\#1017

41297 41296 41295 41294 41293 41292 41291 41290

SIN\#1032 SIN\#1031 SIN\#1030 SIN\#1029 SIN\#1028 SIN\#1027 SIN\#1026 SIN\#1025

41307 41306 41305 41304 41303 41302 41301 41300 SIN\#1040 SIN\#1039 SIN\#1038 SIN\#1037 SIN\#1036 SIN\#1035 SIN\#1034 SIN\#1033

4-31

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.4 Device 4

41317 41316 41315 41314 41313 41312 41311 41310 SIN\#1048 SIN\#1047 SIN\#1046 SIN\#1045 SIN\#1044 SIN\#1043 SIN\#1042 SIN\#1041

41327 41326 41325 41324 41323 41322 41321 41320

SIN\#1056 SIN\#1055 SIN\#1054 SIN\#1053 SIN\#1052 SIN\#1051 SIN\#1050 SIN\#1049

41337 41336 41335 41334 41333 41332 41331 41330

SIN\#1064 SIN\#1063 SIN\#1062 SIN\#1061 SIN\#1060 SIN\#1059 SIN\#1058 SIN\#1057

41347 41346 41345 41344 41343 41342 41341 41340 SIN\#1072 SIN\#1071 SIN\#1070 SIN\#1069 SIN\#1068 SIN\#1067 SIN\#1066 SIN\#1065

41357 41356 41355 41354 41353 41352 41351 41350

SIN\#1080 SIN\#1079 SIN\#1078 SIN\#1077 SIN\#1076 SIN\#1075 SIN\#1074 SIN\#1073

41367 41366 41365 41364 41363 41362 41361 41360 SIN\#1088 SIN\#1087 SIN\#1086 SIN\#1085 SIN\#1084 SIN\#1083 SIN\#1082 SIN\#1081

4-32

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.5 Device 5

41377 41376 41375 41374 41373 41372 41371 41370 SIN\#1096 SIN\#1095 SIN\#1094 SIN\#1093 SIN\#1092 SIN\#1091 SIN\#1090 SIN\#1089

41387 41386 41385 41384 41383 41382 41381 41380

SIN\#1104 SIN\#1103 SIN\#1102 SIN\#1101 SIN\#1100 SIN\#1099 SIN\#1098 SIN\#1097

41397 41396 41395 41394 41393 41392 41391 41390

SIN\#1112 SIN\#1111 SIN\#1110 SIN\#1109 SIN\#1108 SIN\#1107 SIN\#1106 SIN\#1105

41407 41406 41405 41404 41403 41402 41401 41400 SIN\#1120 SIN\#1119 SIN\#1118 SIN\#1117 SIN\#1116 SIN\#1115 SIN\#1114 SIN\#1113

41417 41416 41415 41414 41413 41412 41411 41410

SIN\#1128 SIN\#1127 SIN\#1126 SIN\#1125 SIN\#1124 SIN\#1123 SIN\#1122 SIN\#1121

41427 41426 41425 41424 41423 41422 41421 41420 SIN\#1136 SIN\#1135 SIN\#1134 SIN\#1133 SIN\#1132 SIN\#1131 SIN\#1130 SIN\#1129

4-33

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.6 Device 6

41437 41436 41435 41434 41433 41432 41431 41430 SIN\#1144 SIN\#1143 SIN\#1142 SIN\#1141 SIN\#1140 SIN\#1139 SIN\#1138 SIN\#1137

41447 41446 41445 41444 41443 41442 41441 41440

SIN\#1152 SIN\#1151 SIN\#1150 SIN\#1149 SIN\#1148 SIN\#1147 SIN\#1146 SIN\#1145

41457 41456 41455 41454 41453 41452 41451 41450

SIN\#1160 SIN\#1159 SIN\#1158 SIN\#1157 SIN\#1156 SIN\#1155 SIN\#1154 SIN\#1153

41467 41466 41465 41464 41463 41462 41461 41460 SIN\#1168 SIN\#1167 SIN\#1166 SIN\#1165 SIN\#1164 SIN\#1163 SIN\#1162 SIN\#1161

41477 41476 41475 41474 41473 41472 41471 41470

SIN\#1176 SIN\#1175 SIN\#1174 SIN\#1173 SIN\#1172 SIN\#1171 SIN\#1170 SIN\#1169

41487 41486 41485 41484 41483 41482 41481 41480 SIN\#1184 SIN\#1183 SIN\#1182 SIN\#1181 SIN\#1180 SIN\#1179 SIN\#1178 SIN\#1177

4-34

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.7 Device 7

41497 41496 41495 41494 41493 41492 41491 41490 SIN\#1192 SIN\#1191 SIN\#1190 SIN\#1189 SIN\#1188 SIN\#1187 SIN\#1186 SIN\#1185

41507 41506 41505 41504 41503 41502 41501 41500

SIN\#1200 SIN\#1199 SIN\#1198 SIN\#1197 SIN\#1196 SIN\#1195 SIN\#1194 SIN\#1193

41517 41516 41515 41514 41513 41512 41511 41510

SIN\#1208 SIN\#1207 SIN\#1206 SIN\#1205 SIN\#1204 SIN\#1203 SIN\#1202 SIN\#1201

41527 41526 41525 41524 41523 41522 41521 41520 SIN\#1216 SIN\#1215 SIN\#1214 SIN\#1213 SIN\#1212 SIN\#1211 SIN\#1210 SIN\#1209

41537 41536 41535 41534 41533 41532 41531 41530

SIN\#1224 SIN\#1223 SIN\#1222 SIN\#1221 SIN\#1220 SIN\#1219 SIN\#1218 SIN\#1217

41547 41546 41545 41544 41543 41542 41541 41540 SIN\#1232 SIN\#1231 SIN\#1230 SIN\#1229 SIN\#1228 SIN\#1227 SIN\#1226 SIN\#1225

4-35

4 Specific I/O Signals 4.4 Specific Input Signals for Spot Welding

4.4.8 Device 8

41557 41556 41555 41554 41553 41552 41551 41550 SIN\#1240 SIN\#1239 SIN\#1238 SIN\#1237 SIN\#1236 SIN\#1235 SIN\#1234 SIN\#1233

41567 41566 41565 41564 41563 41562 41561 41560

SIN\#1248 SIN\#1247 SIN\#1246 SIN\#1245 SIN\#1244 SIN\#1243 SIN\#1242 SIN\#1241

41577 41576 41575 41574 41573 41572 41571 41570

SIN\#1256 SIN\#1255 SIN\#1254 SIN\#1253 SIN\#1252 SIN\#1251 SIN\#1250 SIN\#1249

41587 41586 41585 41584 41583 41582 41581 41580 SIN\#1264 SIN\#1263 SIN\#1262 SIN\#1261 SIN\#1260 SIN\#1259 SIN\#1258 SIN\#1257

41597 41596 41595 41594 41593 41592 41591 41590

SIN\#1272 SIN\#1271 SIN\#1270 SIN\#1269 SIN\#1268 SIN\#1267 SIN\#1266 SIN\#1265

41607 41606 41605 41604 41603 41602 41601 41600 SIN\#1280 SIN\#1279 SIN\#1278 SIN\#1277 SIN\#1276 SIN\#1275 SIN\#1274 SIN\#1273

4-36

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5 Specific Input Signals for General-Purpose Applications

4.5.1 Device 1

41137 41136 41135 41134 41133 41132 41131 41130 SIN\#904 SIN\#903 SIN\#902 SIN\#901 SIN\#900 SIN\#899 SIN\#897 SIN\#897

TIME MEASURE

4-37

WORK END ANSWER

WORK START ANSWER

41147 41146 41145 41144 41143 41142 41141 41140

SIN\#912 SIN\#911 SIN\#910 SIN\#909 SIN\#908 SIN\#907 SIN\#906 SIN\#905

41157 41156 41155 41154 41153 41152 41151 41150

SIN\#920 SIN\#919 SIN\#918 SIN\#917 SIN\#916 SIN\#915 SIN\#914 SIN\#913

41167 41166 41165 41164 41163 41162 41161 41160 SIN\#928 SIN\#927 SIN\#926 SIN\#925 SIN\#924 SIN\#923 SIN\#922 SIN\#921

41177 41176 41175 41174 41173 41172 41171 41170

SIN\#936 SIN\#935 SIN\#934 SIN\#933 SIN\#932 SIN\#931 SIN\#930 SIN\#929

41187 41186 41185 41184 41183 41182 41181 41180 SIN\#944 SIN\#943 SIN\#942 SIN\#941 SIN\#940 SIN\#939 SIN\#938 SIN\#937

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.2 Device 2

41197 41196 41195 41194 41193 41192 41191 41190 SIN\#952 SIN\#951 SIN\#950 SIN\#949 SIN\#948 SIN\#947 SIN\#946 SIN\#945

TIME MEASURE

4-38

WORK END ANSWER

WORK START ANSWER

41207 41206 41205 41204 41203 41202 41201 41200

SIN\#960 SIN\#959 SIN\#958 SIN\#957 SIN\#956 SIN\#955 SIN\#954 SIN\#953

41217 41216 41215 41214 41213 41212 41211 41210

SIN\#968 SIN\#967 SIN\#966 SIN\#965 SIN\#964 SIN\#963 SIN\#962 SIN\#961

41227 41226 41225 41224 41223 41222 41221 41220 SIN\#976 SIN\#975 SIN\#974 SIN\#973 SIN\#972 SIN\#971 SIN\#970 SIN\#969

41237 41236 41235 41234 41233 41232 41231 41230

SIN\#984 SIN\#983 SIN\#982 SIN\#981 SIN\#980 SIN\#979 SIN\#978 SIN\#977

41247 41246 41245 41244 41243 41242 41241 41240 SIN\#992 SIN\#991 SIN\#990 SIN\#989 SIN\#988 SIN\#987 SIN\#986 SIN\#985

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.3 Device 3

41257 41256 41255 41254 41253 41252 41251 41250 SIN\#1000 SIN\#999 SIN\#998 SIN\#997 SIN\#996 SIN\#995 SIN\#994 SIN\#993

TIME MEASURE

4-39

WORK END ANSWER

WORK START ANSWER

41267 41266 41265 41264 41263 41262 41261 41260

SIN\#1008 SIN\#1007 SIN\#1006 SIN\#1005 SIN\#1004 SIN\#1003 SIN\#1002 SIN\#1001

41277 41276 41275 41274 41273 41272 41271 41270

SIN\#1016 SIN\#1015 SIN\#1014 SIN\#1013 SIN\#1012 SIN\#1011 SIN\#1010 SIN\#1009

41287 41286 41285 41284 41283 41282 41281 41280 SIN\#1024 SIN\#1023 SIN\#1022 SIN\#1021 SIN\#1020 SIN\#1019 SIN\#1018 SIN\#1017

41297 41296 41295 41294 41293 41292 41291 41290

SIN\#1032 SIN\#1031 SIN\#1030 SIN\#1029 SIN\#1028 SIN\#1027 SIN\#1026 SIN\#1025

41307 41306 41305 41304 41303 41302 41301 41300 SIN\#1040 SIN\#1039 SIN\#1038 SIN\#1037 SIN\#1036 SIN\#1035 SIN\#1034 SIN\#1033

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.4 Device 4

41317 41316 41315 41314 41313 41312 41311 41310 SIN\#1048 SIN\#1047 SIN\#1046 SIN\#1045 SIN\#1044 SIN\#1043 SIN\#1042 SIN\#1041

TIME MEASURE

4-40

WORK END ANSWER

WORK START ANSWER

41327 41326 41325 41324 41323 41322 41321 41320

SIN\#1056 SIN\#1055 SIN\#1054 SIN\#1053 SIN\#1052 SIN\#1051 SIN\#1050 SIN\#1049

41337 41336 41335 41334 41333 41332 41331 41330

SIN\#1064 SIN\#1063 SIN\#1062 SIN\#1061 SIN\#1060 SIN\#1059 SIN\#1058 SIN\#1057

41347 41346 41345 41344 41343 41342 41341 41340 SIN\#1072 SIN\#1071 SIN\#1070 SIN\#1069 SIN\#1068 SIN\#1067 SIN\#1066 SIN\#1065

41357 41356 41355 41354 41353 41352 41351 41350

SIN\#1080 SIN\#1079 SIN\#1078 SIN\#1077 SIN\#1076 SIN\#1075 SIN\#1074 SIN\#1073

41367 41366 41365 41364 41363 41362 41361 41360 SIN\#1088 SIN\#1087 SIN\#1086 SIN\#1085 SIN\#1084 SIN\#1083 SIN\#1082 SIN\#1081

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.5 Device 5

41377 41376 41375 41374 41373 41372 41371 41370 SIN\#1096 SIN\#1095 SIN\#1094 SIN\#1093 SIN\#1092 SIN\#1091 SIN\#1090 SIN\#1089

TIME MEASURE

4-41

WORK END ANSWER

WORK START ANSWER

41387 41386 41385 41384 41383 41382 41381 41380

SIN\#1104 SIN\#1103 SIN\#1102 SIN\#1101 SIN\#1100 SIN\#1099 SIN\#1098 SIN\#1097

41397 41396 41395 41394 41393 41392 41391 41390

SIN\#1112 SIN\#1111 SIN\#1110 SIN\#1109 SIN\#1108 SIN\#1107 SIN\#1106 SIN\#1105

41407 41406 41405 41404 41403 41402 41401 41400 SIN\#1120 SIN\#1119 SIN\#1118 SIN\#1117 SIN\#1116 SIN\#1115 SIN\#1114 SIN\#1113

41417 41416 41415 41414 41413 41412 41411 41410

SIN\#1128 SIN\#1127 SIN\#1126 SIN\#1125 SIN\#1124 SIN\#1123 SIN\#1122 SIN\#1121

41427 41426 41425 41424 41423 41422 41421 41420 SIN\#1136 SIN\#1135 SIN\#1134 SIN\#1133 SIN\#1132 SIN\#1131 SIN\#1130 SIN\#1129

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.6 Device 6

41437 41436 41435 41434 41433 41432 41431 41430 SIN\#1144 SIN\#1143 SIN\#1142 SIN\#1141 SIN\#1140 SIN\#1139 SIN\#1138 SIN\#1137

TIME MEASURE

4-42

WORK END ANSWER

WORK START ANSWER

41447 41446 41445 41444 41443 41442 41441 41440

SIN\#1152 SIN\#1151 SIN\#1150 SIN\#1149 SIN\#1148 SIN\#1147 SIN\#1146 SIN\#1145

41457 41456 41455 41454 41453 41452 41451 41450

SIN\#1160 SIN\#1159 SIN\#1158 SIN\#1157 SIN\#1156 SIN\#1155 SIN\#1154 SIN\#1153

41467 41466 41465 41464 41463 41462 41461 41460 SIN\#1168 SIN\#1167 SIN\#1166 SIN\#1165 SIN\#1164 SIN\#1163 SIN\#1162 SIN\#1161

41477 41476 41475 41474 41473 41472 41471 41470

SIN\#1176 SIN\#1175 SIN\#1174 SIN\#1173 SIN\#1172 SIN\#1171 SIN\#1170 SIN\#1169

41487 41486 41485 41484 41483 41482 41481 41480 SIN\#1184 SIN\#1183 SIN\#1182 SIN\#1181 SIN\#1180 SIN\#1179 SIN\#1178 SIN\#1177

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.7 Device 7

41497 41496 41495 41494 41493 41492 41491 41490 SIN\#1192 SIN\#1191 SIN\#1190 SIN\#1189 SIN\#1188 SIN\#1187 SIN\#1186 SIN\#1185

TIME MEASURE

4-43

WORK END ANSWER

WORK START ANSWER

41507 41506 41505 41504 41503 41502 41501 41500

SIN\#1200 SIN\#1199 SIN\#1198 SIN\#1197 SIN\#1196 SIN\#1195 SIN\#1194 SIN\#1193

41517 41516 41515 41514 41513 41512 41511 41510

SIN\#1208 SIN\#1207 SIN\#1206 SIN\#1205 SIN\#1204 SIN\#1203 SIN\#1202 SIN\#1201

41527 41526 41525 41524 41523 41522 41521 41520 SIN\#1216 SIN\#1215 SIN\#1214 SIN\#1213 SIN\#1212 SIN\#1211 SIN\#1210 SIN\#1209

41537 41536 41535 41534 41533 41532 41531 41530

SIN\#1224 SIN\#1223 SIN\#1222 SIN\#1221 SIN\#1220 SIN\#1219 SIN\#1218 SIN\#1217

41547 41546 41545 41544 41543 41542 41541 41540 SIN\#1232 SIN\#1231 SIN\#1230 SIN\#1229 SIN\#1228 SIN\#1227 SIN\#1226 SIN\#1225

4 Specific I/O Signals 4.5 Specific Input Signals for General-Purpose Applications

4.5.8 Device 8

41557 41556 41555 41554 41553 41552 41551 41550 SIN\#1240 SIN\#1239 SIN\#1238 SIN\#1237 SIN\#1236 SIN\#1235 SIN\#1234 SIN\#1233

TIME MEASURE

4-44

WORK END ANSWER

WORK START ANSWER

41567 41566 41565 41564 41563 41562 41561 41560

SIN\#1248 SIN\#1247 SIN\#1246 SIN\#1245 SIN\#1244 SIN\#1243 SIN\#1242 SIN\#1241

41577 41576 41575 41574 41573 41572 41571 41570

SIN\#1256 SIN\#1255 SIN\#1254 SIN\#1253 SIN\#1252 SIN\#1251 SIN\#1250 SIN\#1249

41587 41586 41585 41584 41583 41582 41581 41580 SIN\#1264 SIN\#1263 SIN\#1262 SIN\#1261 SIN\#1260 SIN\#1259 SIN\#1258 SIN\#1257

41597 41596 41595 41594 41593 41592 41591 41590

SIN\#1272 SIN\#1271 SIN\#1270 SIN\#1269 SIN\#1268 SIN\#1267 SIN\#1266 SIN\#1265

41607 41606 41605 41604 41603 41602 41601 41600 SIN\#1280 SIN\#1279 SIN\#1278 SIN\#1277 SIN\#1276 SIN\#1275 SIN\#1274 SIN\#1273

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

4.6 Specific Input Signals: Explanation

The following symbols are used in the explanation to represent the signal condition.

State The signal takes effect

while it is in ON state.

RisingThe rising edge is detected as the signal. 4.6.1 Alarm and Message Display

Various information items about the application can be displayed as messages on the programming pendant screen of the DX200. This section explains how to select already created messages. For registration, refer to “Registration of I/O Alarms and Messages”.

Fig. 4-1: Signal Timing

– Display request signal is a state signal, which continues to update

the display while the signal is ON.

50msec or longer

Display Request

50msec or longer

Message No.

∎ 40010: SYSTEM ALARM REQUEST

State

When this signal is ON, a system alarm occurs and the manipulator stops. At the same time, an alarm message corresponding to the alarm code of the specific inputs (40210 to 40215) appears on the programming pendant screen.

40210 to 40215: System alarm No. (binary)

Up to 64 system alarms can be specified. Assign messages by coding decimals from 0 to 63 into binaries.

No. Setting Value 0: OFF 1: ON

40215 40214 40213 40212 40211 40210

0 0 0 0 0 0 0 1 0 0 0 0 0 1

2 0 0 0 0 1 0 3 0 0 0 0 1 1

: : : : : : : 63 1 1 1 1 1 1

4-45

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

∎ 40011: SYSTEM MESSAGE REQUEST

StateWhen this signal is ON, the message of the corresponding

message code of specific inputs (40230 to 40235) appears on the programming pendant screen.

Manipulator operation will not be affected even if the message is displayed.

40230 to 40235: System alarm No. (binary)

Up to 64 system messages can be specified. Assign messages by coding decimals from 0 to 63 into binaries.

No. Setting Value 0: OFF 1: ON

40235 40234 40233 40232 40231 40230 0 0 0 0 0 0 0

1 0 0 0 0 0 1 2 0 0 0 0 1 0

3 0 0 0 0 1 1 : : : : : : :

63 1 1 1 1 1 1

∎ 40012: USER ALARM REQUEST

State

When this signal is ON, a user alarm occurs and the manipulator stops. At the same time, an alarm message corresponding to the alarm code of the specific input (40220 to 40225) appears on the programming pendant screen.

40220 to 40225: User Alarm No.

Up to 64 system alarms can be specified. Assign messages by coding decimals from 0 to 63 into binaries.

No. Setting Value 0: OFF 1: ON

40225 40224 40223 40222 40221 40220

0 0 0 0 0 0 0 1 0 0 0 0 0 1

2 0 0 0 0 1 0 3 0 0 0 0 1 1

: : : : : : : 63 1 1 1 1 1 1

4-46

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

∎ 40013: USER MESSAGE REQUEST

State

When this signal is ON, the message of the corresponding message code of specific inputs (40240 to 40245) appears on the programming pendant screen.

Manipulator operation will not be affected even if the message is displayed.

40240 to 40245: User Message No. (Binary)

Up to 64 user messages can be specified. Assign messages by coding decimals from 0 to 63 into binaries.

No. Setting Value 0: OFF 1: ON

40245 40244 40243 40242 40241 40240

0 0 0 0 0 0 0 1 0 0 0 0 0 1

2 0 0 0 0 1 0 3 0 0 0 0 1 1

: : : : : : : 63 1 1 1 1 1 1

∎ 40014: ALARM RESET

Rising

This signal clears alarms or errors when there is a minor failure, system alarm, user alarm, or user error. Use this signal when desiring to reset an alarm or error from the outside.

\<Example\>

Arc Instruction

Wire Shortage

Arc Instruction

Gas Shortage

(0) Setting (Always OFF)

(0) Setting (Always OFF)

(0) Setting (Always OFF)

(0) Setting (Always OFF)

\#40230

\#40231

\#40230

\#40231

4-47

\#40230

\#40231

\#40232

\#40233

Message Code

\#40234

\#40235

\#40011 (System Message Request)

Count Up

\#40010 (System Alarm Request)Counter

Count Up

COUNT

If wire shortage or gas shortage occurs, the message is displayed Alarm Reset

every time at arc on. When the RESET

message display exceeds the allowable frequency, it becomes an alarm.

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

4.6.2 Selecting Mode/Cycle and Calling Master Job

∎ 40070: MASTER JOB CALLING

Rising

This signal resets the operating sequence. When the signal is ON, the heading of the master job (Line: 0) will be called up as an execution job. This can be used for executing system initialization automatically when the power is turned ON.

However, it is invalid in the following cases:

• While the manipulator is operating (job is executing)

• While the servo power is ON in the teach mode.

• “MASTER CALLING UP PROHIBIT” is shown on the operating condition window.

∎ 40040, 40041: Selection of Modes

Rising

These signals have the same function as the mode key on the programming pendant. Use these signals when desiring to change mode specifications from the outside.

If two or more modes are specified at the same time, TEACH MODE has a priority over another. They are invalid when "EXT. MODE SWITCH PROHIBIT" is shown on the operating condition window, and when the mode key on the programming pendant is set to "TEACH" or "PLAY". (The mode specified with the mode key prevails.)

∎ 40042, 40056, 40057: Selection of Operating Modes

State

40042 CMD REMOTE SELECT

This signal selects a command remote function such as transmission. When the system transmission function (optional) is valid, “CMD REMOTE SETTING” (50056) signal goes ON and the DX200 gets ready for transmission with the master computer.

40056 PROHIBIT PP OPERATION

When this signal is ON, cycle, start and servo ON master job call from the programming pendant are prohibited. However, this prohibition is released by setting the PP Operation at Remote Mode parameter (S2C230).

4-48

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

40057 PROHIBIT IO

When this signal is ON, the following operation from external input is prohibited.

Selection of Cycle (40050 to 40052)

Calling Up Master Job (40070)

External Servo On (40045)

External Start (40044)

Fig. 4-2: Operation Mode Processing Standard Ladders

Select "REMOTE" with the mode selection switch of the programing pendant.

Remote Mode Selected

40042 40056 40057

0 0

1

Not Selected

010

Selected (IO) 0 : OFF 1

1/0 1/0Slected (Command)

1 : ON

• For remote function selection, refer to the “chapter 7.1 “Pseudo Input Signals” ”.

• Transmission function is an optional function.

∎ 40050 to 40052: Selection of Cycles

Rising

Use the signals when desiring to change cycle specifications from the outside. These can also be used when desiring to fix a specified cycle.

If two or more cycles are specified at the same time, or it is operated with the programming pendant at the same time, the cycle will not change.

These are invalid when “EXT. MODE SWITCH PROHIBIT” is shown on the operating condition window.

4-49

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

4.6.3 Start and Stop Signals

∎ 40044: EXTERNAL START

Rising

This signal has the same function as the “START” button on the programming pendant. Automatic operation starts in accordance with cycle specifications. When this signal is accepted, “OPERATING” (50070) and “PERMISSIBLE WORK OPERATING” (50490) signals will be turned ON. The signal can be used when starting from a panel other than the DX200 programming pendant such as an external operator’s panel. Since only one place on the programming pendant or external input can be specified as the “STARTING” base from the stand point of safety, specify “EXTERNAL START PROHIBIT” on the operating condition window.

This signal is invalid under the following conditions:

• Servo power supply is turned OFF.

• Remote mode is not selected.

• “EXTERNAL START PROHIBIT” is on the operating condition window.

• Manipulator is still operating. \[When “OPERATING” (50070) sig- nal is ON\].

• When “HOLDING” (50071) signal is ON.

• “EXTERNAL HOLD” (40067) signal is ON.

∎ 40045: EXTERNAL SERVO ON

Rising This turning signal ON 4-50

turns ON the servo power. Use the signal when the servo power from the outside.

To use this signal, connect the external servo ON signal (EXSVON) on the machine safety terminal block circuit board (JANCD-YFC22-E) to +24V (21 - 22). For details, see chapter 10 “I/O Except Concurrent I/O” . For safe use of the robot, it is recommended to use the above external servo ON input ON the I/ O power ON unit without intervention of the ladder.

This signal is invalid when “EXT. MODE SWITCH PROHIBIT” is shown on the operating condition window.

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

∎ 40054, 40065, 40066: EXTERNAL SERVO OFF

State

When these signals are ON in a state of servo ON (the specific output signal \#50073 is on), the servo power supply is cut OFF and the manipulator stops. Use the signals when desiring to cut OFF the servo power supply from the outside or by ladder conditions for reasons other than the emergency stop. While these signals are ON, the servo power remains OFF even if the servo ON reference (from programming pendant, or outside) is turned ON.

40065: EXTERNAL SERVO OFF 1 (Deceleration stop)

40066: EXTERNAL SERVO OFF 2 (Emergency stop category 0)

40054: EXTERNAL SERVO OFF 3 (Emergency stop category 1)

∎ 40067: EXTERNAL HOLD

State

This signal has the same function as the “HOLD” button on the programming pendant. Use the signal when instructing “HOLD” from a location other than the programming pendant. While the signal is ON, the “HOLD” lamp on the programming pendant is blinking and the “HOLDING” (50071) signal goes ON.

4-51

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

4.6.4 Operating Instructions

∎ 40016: In-Guard Safe Operating Instruction

State

When this signal is ON, the playback operating speed is limited by in-guard safe operation speed. If approaching the manipulator during operation for unavoidable reasons, the operating speed can be limited by turning the signal ON. It will therefore be convenient to interlink the signal with the safety guardrail or safety mat.

This signal is only to limit speed. Since the manipulator NOTE

operates as taught, prepare the “EMERGENCY STOP” but- ton so that it can be pressed at any time in the event of an emergency when one approaches the robot.

∎ 40046: Check Operation

State

This signal is not a start instruction. When the signal is ON, the work instruction in the job is not executed. Use the signal to check the taught steps and motions. This signal is invalid when “CHECK/ MACHINE LOCK PROHIBIT” on the operating condition window is ON.

∎ 40047: PROHIBIT WEAVING

State

When this signal is ON, weaving in the job are not executed. Use the signal to check the taught steps and motions with weaving OFF.

∎ 40060: MACHINE LOCK

State

When this signal is ON, the machine lock mode is selected.

∎ 40061: INVALID SHOCK DETECTION

State

When this signal is ON, the shock detection function is invalid.

4-52

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

∎ 40063: OVERRUN RELEASE REQUEST

State

When this signal is ON, the overrun status is released.

This signal has the same function as the overrun release operation in the overrun and shock sensor release window; however, setting the value for S2C575 allows whether to enable the function depending on the window displayed on the programming pendant screen.

0: Standard (The function is enabled when any window is

displayed)

1: Enabled with interface panel (The function is enabled only

when interface panel is displayed)

∎ 40090 to 40097: 1-Step Back Operating Instruction

State

When these signals are ON at start up, the manipulator moves to one step before the displayed step at low speed and stops there disregarding the cycle. These can be used for performing the operation one step before since some operations are difficult to be executed.

For a system with one manipulator, use signal No. 40090.

∎ 40130 to 40167: SEQUENCE WAIT

State

The manipulator pauses while this signal is ON. Although it is functionally the same as “HOLD”, it differs in the following ways:

When these signals are turned ON while the manipulator is operating, the manipulator pauses temporarily, but it is still in an operating state. If these signals are turned ON during an instruction other than a moving instruction (MOV), the instruction is continued. The “START” lamp remains lit and the “OPERATING” signal remains ON. If these signals are turned ON while the manipulator is operating at high speed, the manipulator reduces its speed and stops.

The status of these signals are controlled. Motion of the manipulator is automatically resumed when changing from ON to OFF.

For a system with one manipulator, use signal No. 40130.

4-53

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

\<Example 1\>

The following is an example of using the signal to check S-Axis/ Cube Interference.

IN-A Operating in A-area A-area Releasing Limit Operating Sequence Wait

IN-B Operating in B-area B-area

IN-C Operating in C-area C-area

A-area

Sequence Wait

Operating in A-area

B-area

Sequence Wait

Operating in B-area

C-area

Sequence Wait

Operating in C-area

Explanation of ladder

Meaning of above terms

A, B, C: Area Name

e.g. S-Axis (right), Cube 1, etc IN-A, IN-B, IN-C: Status of the combined equipment input

externally

Area A, Area B, Area C: Individual status signals

The signals indicate whether the manipulator is in the area.

Operating in A-area, Operating in B-area, Operating in C-area:

If the signal "Area A", "Area B", or "Area C" is turned ON while the combined equipment is outside the area, the signal "Operating in A-area", "Operating in B-area", or "Operating in C-area" is turned ON and the operation continues.

If the combined equipment is in the area first, the SEQUENCE WAIT signal goes ON and robot operation is stopped until the combined equipment leaves the area. When the combined equipment leaves the area, the SEQUENCE WAIT signal goes OFF and manipulator operation resumes.

4-54

ON when operating in the area The signals are assigned to the combined equipment.

4 Specific I/O Signals 4.6 Specific Input Signals: Explanation

\<Example 2\>

The following is an example of using the signal to detect wire sticking in arc welding.

Arc Interrupted

Detection OK

Wire Sticking

Detect Instruction

Wire Sticking

Detect Instruction

Sequence Wait

Explanation of ladder

Monitor the state of welding when an ARC OFF instruction is issued, or if the arc is interrupted while the instruction is being issued. When detecting wire sticking, the SEQUENCE WAIT REQUEST goes ON and the manipulator pauses.

Normal

Detection OK will be determined when the OFF state of the wire sticking detection signal continues for the prescribed time. SEQUENCE WAIT will then be released and the manipulator will resume operation.

Abnormal

Welding is determined abnormal if the ON state of the wire sticking detecting signal continues longer than the prescribed time.

I/O alarm will occur if welding is abnormal, and SEQUENCE WAIT will then be cleared.

4-55

Detect Instruction

Arc OFF

Wire Detecting Sticking Signal

Timer

Wire Sticking T1

Wire Detecting Sticking Signal

Timer

Detection OK T2

Detect Instruction

User Occurring Alarm Sequence Wait

User Request Alarm Wire Sticking

User Occurring Alarm User Request

Alarm

[\#15](#15)   
[\#15](#15)   
[\#16](#16)   
[\#18](#18)   
[\#19](#19)   
[\#19](#19)   
[\#21](#21)   
[\#24](#24)   
[\#24](#24)   
[\#25](#25)   
[\#26](#26)   
[\#26](#26)   
[\#38](#38)   
[\#38](#38)   
[\#39](#39)   
[\#40](#40)   
[\#41](#41)   
[\#42](#42)   
[\#43](#43)   
[\#44](#44)   
[\#45](#45)   
[\#46](#46)   
[\#46](#46)   
[\#47](#47)   
[\#48](#48)   
[\#49](#49)   
[\#50](#50)   
[\#51](#51)   
[\#52](#52)   
[\#53](#53)   
[\#54](#54)   
[\#54](#54)   
[\#55](#55)   
[\#56](#56)   
[\#57](#57)   
[\#58](#58)   
[\#59](#59)   
[\#60](#60)   
[\#61](#61)   
[\#62](#62)   
[\#62](#62)   
[\#63](#63)   
[\#64](#64)   
[\#65](#65)   
[\#66](#66)   
[\#67](#67)   
[\#68](#68)   
[\#69](#69)   
[\#70](#70)   
[\#70](#70)   
[\#73](#73)   
[\#75](#75)   
[\#77](#77)   
[\#82](#82)   
[\#83](#83)   
[\#84](#84)   
[\#88](#88)   
[\#89](#89)   
[\#90](#90)   
[\#91](#91)   
[\#107](#107)   
[\#107](#107)   
[\#108](#108)   
[\#109](#109)   
[\#110](#110)   
[\#111](#111)   
[\#112](#112)   
[\#113](#113)   
[\#114](#114)   
[\#115](#115)   
[\#115](#115)   
[\#116](#116)   
[\#117](#117)   
[\#118](#118)   
[\#119](#119)   
[\#120](#120)   
[\#121](#121)   
[\#122](#122)   
[\#123](#123)   
[\#123](#123)   
[\#124](#124)   
[\#125](#125)   
[\#126](#126)   
[\#127](#127)   
[\#128](#128)   
[\#129](#129)   
[\#130](#130)   
[\#131](#131)   
[\#131](#131)   
[\#132](#132)   
[\#133](#133)   
[\#134](#134)   
[\#135](#135)   
[\#136](#136)   
[\#137](#137)   
[\#138](#138)   
[\#139](#139)   
[\#139](#139)   
[\#141](#141)   
[\#142](#142)   
[\#146](#146)   
[\#147](#147)   
[\#147](#147)   
[\#149](#149)   
[\#151](#151)   
[\#152](#152)   
[\#156](#156)   
[\#157](#157)   
[\#158](#158)   
[\#159](#159)   
[\#159](#159)   
[\#161](#161)   
[\#162](#162)   
[\#163](#163)   
[\#164](#164)   
[\#164](#164)   
[\#178](#178)   
[\#184](#184)   
[\#184](#184)   
[\#185](#185)   
[\#186](#186)   
[\#187](#187)   
[\#187](#187)   
[\#188](#188)   
[\#189](#189)   
[\#189](#189)   
[\#189](#189)   
[\#191](#191)   
[\#193](#193)   
[\#195](#195)   
[\#197](#197)   
[\#199](#199)   
[\#201](#201)   
[\#201](#201)   
[\#207](#207)   
[\#207](#207)   
[\#207](#207)   
[\#208](#208)   
[\#208](#208)   
[\#208](#208)   
[\#209](#209)   
[\#209](#209)   
[\#210](#210)   
[\#210](#210)   
[\#211](#211)   
[\#211](#211)   
[\#212](#212)   
[\#213](#213)   
[\#214](#214)   
[\#215](#215)   
[\#216](#216)   
[\#217](#217)   
[\#218](#218)   
[\#219](#219)   
[\#220](#220)   
[\#221](#221)   
[\#222](#222)   
[\#223](#223)   
[\#224](#224)   
[\#225](#225)   
[\#226](#226)   
[\#227](#227)   
[\#228](#228)   
[\#229](#229)   
[\#230](#230)   
[\#231](#231)   
[\#232](#232)   
[\#233](#233)   
[\#234](#234)   
[\#235](#235)   
[\#235](#235)   
[\#235](#235)   
[\#236](#236)   
[\#236](#236)   
[\#249](#249)   
[\#250](#250)   
[\#251](#251)   
[\#254](#254)   
[\#254](#254)   
[\#259](#259)   
[\#260](#260)   
[\#261](#261)   
[\#261](#261)   
[\#266](#266)   
[\#267](#267)   
[\#268](#268)   
[\#268](#268)   
[\#272](#272)   
[\#273](#273)   
[\#274](#274)   
[\#274](#274)   
[\#274](#274)   
[\#276](#276)   
[\#277](#277)   
[\#279](#279)   
[\#280](#280)   
[\#283](#283)   
[\#284](#284)   
[\#285](#285)   
[\#288](#288)   
[\#291](#291)   
[\#292](#292)   
[\#293](#293)   
[\#296](#296)   
[\#299](#299)   
[\#300](#300)   
[\#301](#301)   
[\#304](#304)   
[\#304](#304)   
[\#305](#305)   
[\#306](#306)   
[\#308](#308)   
[\#308](#308)   
[\#309](#309)   
[\#311](#311)   
[\#313](#313)   
[\#314](#314)   
[\#315](#315)   
[\#316](#316)   
[\#316](#316)   
[\#317](#317)   
[\#318](#318)   
[\#321](#321)   
[\#323](#323)   
[\#323](#323)   
[\#325](#325)   
[\#326](#326)   
[\#326](#326)   
[\#328](#328)   
[\#328](#328)   
[\#330](#330)   
[\#332](#332)   
[\#333](#333)   
[\#335](#335)   
[\#336](#336)   
[\#337](#337)   
[\#338](#338)   
[\#338](#338)   
[\#339](#339)   
[\#340](#340)   
[\#342](#342)   
[\#342](#342)   
[\#342](#342)   
[\#343](#343)   
[\#350](#350)   
[\#350](#350)   
[\#351](#351)   
[\#351](#351)   
[\#355](#355)   
[\#355](#355)   
[\#201](#201)   
[\#274](#274)   
[\#274](#274)   
[\#184](#184)   
[\#184](#184)   
[\#187](#187)   
[\#187](#187)   
