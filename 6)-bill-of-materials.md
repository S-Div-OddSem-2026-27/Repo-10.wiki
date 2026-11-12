<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Lenovo/AppData/Local/Packages/oice_16_974fa576_32c1d314_305d/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Lenovo/AppData/Local/Packages/oice_16_974fa576_32c1d314_305d/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:white;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	background:#17365D;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{vertical-align:top;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid #D9E2F3;
	border-left:none;
	white-space:normal;}
.xl67
	{mso-number-format:"\\₹\#\,\#\#0\.00";
	vertical-align:top;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid #D9E2F3;
	border-left:none;
	white-space:normal;}
.xl68
	{color:windowtext;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	vertical-align:top;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid #D9E2F3;
	border-left:none;
	white-space:normal;}
.xl69
	{color:windowtext;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:"\\₹\#\,\#\#0\.00";
	vertical-align:top;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid #D9E2F3;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>


Item | Category | Component | Selected model / specification | Qty | Unit | Purpose | Supply / interface | Unit price (INR) | Line total (INR) | Notes
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | Controller | Main controller | ESP32-S3 DevKitC-1 N8R8 | 1 | pc | Main robot controller | 3.3 V GPIO; USB programming |   |   | Confirm exact board revision and   accessible pins.
2 | Actuator | Leg smart servo | Waveshare ST3215, 6–12.6 V   version | 12 | pc | 3 joints × 4 legs | Half-duplex TTL serial bus |   |   | Not ordinary PWM. Use compatible   bus adapter.
3 | Actuator | Neck/tail servo | SG90 micro servo | 2 | pc | Neck and tail | PWM; regulated 5 V |   |   | Only if head/tail are very   light; validate torque.
4 | Servo interface | Smart servo adapter | Waveshare Bus Servo Adapter A | 1 | pc | ESP32 to ST3215 bus | UART / half-duplex TTL |   |   | Verify exact board revision,   connector labels and voltage rating.
5 | Display | OLED | Waveshare 2.42-inch SSD1309 | 1 | pc | Robot face | SPI; VCC, GND, DIN, CLK, CS, DC,   RES |   |   | Wokwi substitute: SSD1306 I2C   display.
6 | Camera | Camera module | ArduCAM Mini 2MP Plus OV2640 | 1 | pc | Head camera | SPI + I2C configuration |   |   | Confirm exact module revision   and supply requirements.
7 | Audio input | Microphone breakout | INMP441 I2S | 1 | pc | Voice input | I2S; 3.3 V only |   |   | Never apply 5 V to INMP441 VDD.
8 | Audio output | Amplifier breakout | Adafruit MAX98357A | 1 | pc | Speaker driver | I2S; VIN 2.5–5.5 V |   |   | Speaker connects across SPK+ and   SPK−, not to GND.
9 | Audio output | Speaker | 4 ohm, 3 W miniature speaker | 1 | pc | Chest speaker | MAX98357A differential output |   |   | Check physical size and   enclosure.
10 | Motion sensor | IMU breakout | Adafruit BNO085 | 1 | pc | Motion/orientation sensing | I2C |   |   | Wokwi substitute: MPU6050.
11 | Indicators | Red LED | 5 mm or selected panel-mount   type | 1 | pc | Status indicator | GPIO through resistor |   |   | One current-limiting resistor   per LED.
12 | Indicators | Green LED | 5 mm or selected panel-mount   type | 1 | pc | Status indicator | GPIO through resistor |   |   | One current-limiting resistor   per LED.
13 | Indicators | Blue LED | 5 mm or selected panel-mount   type | 1 | pc | Status indicator | GPIO through resistor |   |   | One current-limiting resistor   per LED.
14 | Indicators | LED resistors | 220–330 ohm | 3 | pc | LED current limiting | Series with LED |   |   | One resistor per LED.
15 | Power | Battery pack | 3S Li-ion, 11.1 V nominal / 12.6   V full | 1 | pack | Main power | 3S protected battery system |   |   | Capacity and discharge rating   must be calculated.
16 | Power | BMS | 3S BMS matched to cells and load | 1 | pc | Battery protection | 3S battery management |   |   | Do not guess current rating.
17 | Power | Main fuse + holder | DC-rated; rating to be   engineered | 1 | set | Battery protection | Near battery positive |   |   | Size after load and wire   calculations.
18 | Power | Servo power distribution | High-current distribution   block/PCB | 1 | pc | Distribute servo power | Separate servo power rail |   |   | Never route servo current   through ESP32 or breadboard.
19 | Power | Logic buck converter | Input compatible with 3S;   regulated 5 V | 1 | pc | Logic/peripherals | 5 V output |   |   | Choose current rating from   actual load.
20 | Power | SG90 buck converter | Input compatible with 3S;   regulated 5 V | 1 | pc | Neck/tail servos | 5 V output |   |   | Size for servo startup/stall   current.
21 | Power | Branch fuses | DC-rated, values to be   calculated | 1 | set | Branch protection | Battery/servo/logic branches |   |   | Determine from measured/expected   currents.
22 | Wiring | ST3215 bus cables/connectors | Compatible with servo and   adapter | 1 | set | Servo daisy chain | Bus + power |   |   | Follow exact manufacturer   pinout.
23 | Wiring | Power wire | Stranded copper; gauge TBD | 1 | set | Battery/servo power | High-current conductors |   |   | Gauge depends on current, length   and temperature.
24 | Wiring | Signal harness | Flexible stranded wire | 1 | set | Sensors, UART, I2C, LEDs | Low-current signals |   |   | Route away from high-current   wiring where practical.
25 | Mechanical | Aluminium stock | Plate/bar/tube; final sizes per   CAD | 1 | lot | Chassis and leg structure | Cut/drill to final drawings |   |   | Thickness and lengths depend on   validated CAD.
26 | Mechanical | 3D printed parts | Material selected for   load/temperature | 1 | lot | Covers and non-primary brackets | 3D printed |   |   | Avoid unvalidated printed   primary load paths.
27 | Mechanical | Fasteners and pivots | Screws, nuts, spacers, shafts,   bushings | 1 | lot | Mounting and joint pivots | Dimensions per drawings |   |   | Use actual servo mechanical   drawing; don't guess hole positions.
28 | Mechanical | Foot pads | Non-slip elastomer pads | 4 | pc | Robot feet | Mechanical attachment |   |   | No wheels; four feet.
  |   |   |   |   |   |   |   | Grand total (INR) |   |  



</body>

</html>
