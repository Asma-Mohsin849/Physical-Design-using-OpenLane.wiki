# Intro of RTL to GDS-II conversion
RTL is the Verilog file that encompasses the functionality of any design at register level. For manufacturing purposes, it needs to convert it in GDS-II file i.e. the file that encompasses all the details like timings constraints, floor, power planning etc. necessary for manufacturing.
# Openlane 
# Day 1 -Inception of open-source EDA, OpenLANE and Sky130 PDK
## Invoking Openlane and use of interactive mode
* Go to openlane directory and open terminal. 
* Here we need to create a shell of openlane in which we can perform the conversion. 
* In order to invoke it, we need to write the command of **docker** or **make mount** in the opened terminal. 
* Next **./flow.tcl -interactive** command is used to run our system in interactive mode. There are basically 2 modes of conversion i.e. interactive and non-intractive. In the non-interactive mode you cannot observe intermediate steps.
* If you want to use non interactive mode use command **./flow.tcl design(name of ur design)**. 
* Next type the command **package require openlane 0.9**. This will install all the dependencies related to this particular version.
* For this repository, we will be using RISC V architecture as an example. This is a design already present in the designs directory.
* You can check this by typing **cd designs/picorv32a/** in another terminal in openlane.
* Now for our synthesis, floorplanning and other files to store their data we need to create a folder in this pircorv32a directory.
* For this type **prep -design picorv32a** in the 1st terminal. This will create a folder for storing the data of the conversion.

<img src="https://user-images.githubusercontent.com/110484578/182667001-9ea62f03-ad31-463f-99fc-739c520ccc22.png" width="600" height="500">



## Merging skywater130 and openlane pdks
In the pdks folder you have there will be 3 type of pdks.
1. skywater-pdk
2. open_pdks
3. sky130A

skywater-pdk contains all the industry standard designs used normally by cadence. open_pdks contain all the designs used by openlane and sky130A is the combination of the above two. It basically converts industry standard designs to open source designs so they can be used by openlane.
Here we can see openlane is merging the .LEF files of both the designs to create industry standard openlane pdks.


<img src="https://user-images.githubusercontent.com/110484578/182667309-6d2c44b6-05ae-4578-a3db-50f3a58d8321.png" width="600" height="300">



## Example of Risc V architecture
* picorv32a is used as an example in this respository. Here **runs** is the folder that is created by writing **prep -design picorv32a** in the terminal.
* Inside the runs folder there is a specific folder created by todays date where all conversion data will be stored.
This can be observed in the picture given below.
<img src="https://user-images.githubusercontent.com/110484578/182667928-befb3957-cb82-4ed8-a122-e93c1b456c8c.png" width="600" height="200">



## Clock Ratio
* After creating a folder to save conversion data, write the command **run_synthesis** in the 1st terminal.
* This will run the synthesis successfully and will also generate a report.
* Scroll a little above and you will see the stat report.
* From here we can calculate our clock ratio which is simply d flip flops/total cells.
* This ratio here is 1613/14876 = 0.109 = 10.9%
* This specifies how much do we have the clock area out of the total design area. 
<img src="https://user-images.githubusercontent.com/110484578/182668324-36f6e9a8-d925-44cb-b1b4-535c7dc4e393.png" width="600" height="500">

***

# Day 2 - Good floorplan vs bad floorplan and introduction to library cells
Before digging in there are some important concepts you should know about. Let us have a look at them.
## Utilization factor and Aspect ratio
Utilization factor tells us how much of the total core area have our design used. In ideal case it is 1 which will only happen if we have fully utilized our core. However in practical designs that is not the case. It is about 0.25 in practical circuits. 
Aspect ratio is height/width of the core. It tells us about the shape of the core. If this ratio is 1 it means we have a perfect square. 

## Pre-placed cell
Pre-placed cells are those that are included in the design during the floorplanning process. Their position is fixed once set so it should be well defined. These cells are basically implemented only once and are reused. Examples of some of the pre-placed cells are Memory, comparator, mux etc.

## Noise Margin
Long wires have resistance and capacitance that causes voltage drop across them. Therefore at the point where we are supposed to get a voltage of 1V we might get 0.7V. So how does the cell getting this signal identify it? Here the concept of noise margin comes into play. Noise margins basically defines ranges of inputs which it will consider low and high. Now as long as our signal remains either between Vol-Vil or Vih-Voh it will be recognized correctly. 

## Decoupling capacitor
Suppose we have our voltage source far away from the circuit and we need long wires to make connections. In this case resistance and capacitance of the wire will cause voltage drop across it. In this case we can use decoupling capacitor that is placed in parallel and near to the circuitry. It will get charges to source voltage and will supply the circuit this voltage when needed. And when the circuit is not charging it will charge through the source.
Now suppose we have a circuit with 4 different blocks with each one having their own decoupling capacitor. Now if all of them discharges at the same time the ground voltage will go a little above 0 called **Ground Bounce**. Similarly if they all try to get charged at the same time they will cause source voltage to drop below its level temporarily called **Voltage Droop**. So in order to solve this problem we need multiple voltage supplies. Therefore we add voltage and ground lines in floor planning called **mesh**.

## FLOOR PLANNING
After we have synthesized our code successfully, the size of the core is calculated according to the size of all the cells in the circuit. Next we place power and ground grids all over it and put the pre-placed cells on our floor. After this comes the process of pin placement. Pins are placed on the surroundings of our core. General practice is that input pins are placed on left and output pins are placed on right. However this configuration is not fixed. After we have done all this, logical cell blockage is done so our standard cells cannot be placed on the pins area. 
Also note that clock pins are kept large so that they offer least resistance.

Now after we have run our design till synthesis successfully, now we will move to floorplanning. Type the command **run_floorplan** in the terminal. If you do not get any errors at the end, this means our floor planning has been done successfully. 

If we make any changes in the sky130A_sky130_fd_sc_hd_config.tcl design file, it will have higher priority over the config.tcl and floorplan.tcl file. This **run_floorpan** will create a .def file in openlane/designs/picorv32a/runs/today's date folder/results/floorplan/.

### Magic view
Next we want to see our file in magic. For this write the following command in another terminal at the directory of openlane/designs/picorv32a/runs/today's date folder/results/floorplan/.

<img src="https://user-images.githubusercontent.com/110484578/182929343-fdcfc957-9332-46c4-8b4b-2657c9e0b481.png" width="1000" height="30">

 This will open the following window which shows the floorplan of our design.


<img src="https://user-images.githubusercontent.com/110484578/182929802-966ec741-48d4-4a92-9b8a-e7420167aae0.png" width="400" height="300">

## PLACEMENT 
After floor planning, the next step we have is placement. In this step we place standard cells at such positions that signal is not lost and wire length is to be kept minimum. In some cases, however it is not possible to avoid long wires, so what we do is that we add repeaters or buffers that replicate our signals after small distances. Hence signal integrity is not compromised. 

Now in order to perform placement write the command of **run_placement** in the 1st terminal. Openlane will automatically place all the cells at the best available spots.

### Magic view
Now in order to view this in magic we write the following command in another terminal.

<img src="https://user-images.githubusercontent.com/110484578/182931612-286122ad-e79e-4ca3-a3c5-3c06d3fd1345.png" width="1000" height="30">


It will automatically place all the cells as shown below

<img src="https://user-images.githubusercontent.com/110484578/182931775-423809d9-3fc4-4b6f-a59f-402eb8c5c45d.png" width="400" height="300">


## Cell Design Flow
In order to design cells in a library, we have to follow 3 steps.

### 1. Inputs
First gather all the inputs such as PDKs, DRC and LVS rules, spice models and user- defined specifications. User -defined specifications include cell height, supply voltage, pin locations etc. We have to gather all the foundry and user specifications before getting into the actual design step.
### 2.  Design Steps
This step includes circuit design, layout design( using Euler's path and stick diagram) and characterization(in terms of time).
### 3. Outputs
Outputs contain files of CDL(Circuit Description Language), GDS-II, LF and extracted spice netlist(.cir). These files we get till the layout stage and after characterization we also get timing, noise and power files as output.

## Characterization Steps of a cell
1. Read the model files.
2. Read the extracted spice netlist.
3. Recognize behavior of the circuit.
4. Read the sub circuit of inverter.
5. Connect power supply.
6. Apply stimulus/inputs.
7. Provide necessary output capacitance(should be variable).
8. Provide necessary stimulation command.
9. Feed all inputs from 1-8 in the form of configuration file to characterization software called **GUNA** which will in return give us timing, noise and power files.

***
# Day 3 - Design library cell using Magic Layout and ngspice characterization
https://github.com/nickson-jose/vsdstdcelldesign

## Sizing effect of CMOS on rise and fall time
## vstdcelldesign in magic
<img src="https://user-images.githubusercontent.com/110484578/183012660-43287000-c67c-4f19-84b5-600ee5c565d4.png" width="900" height="200">


<img src="https://user-images.githubusercontent.com/110484578/183014227-754d224b-73cb-4d6c-8f14-ca2c41d0f742.png" width="900" height="80">

<img src="https://user-images.githubusercontent.com/110484578/183015209-995d09e8-0317-4332-a4e3-47b33a84da86.png" width="900" height="70">


<img src="https://user-images.githubusercontent.com/110484578/183015293-4c4ba9d0-4857-4c5e-bf9d-5441846d1726.png" width="500" height="500">


## 16 Mask CMOS process
### 1. Selecting a substrate
### 2. Creating active region for transistors
### 3. n well and p well formation
### 4. Formation of gate
### 5. Lightly Doped Drain (LDD) formation
### 6. Source and Drain formation
### 7. Steps to form contacts and interconnects
### 8. Higher level metal formation

## Extracting and updating spice model

<img src="https://user-images.githubusercontent.com/110484578/183044049-38a38a2f-c315-47d8-ab27-b5d31fda8053.png" width="500" height="100">

<img src="https://user-images.githubusercontent.com/110484578/183044124-828f74af-ae26-4f75-bb57-2a57daab42b2.png" width="600" height="200">

gedit sky130_inv.spice

<img src="https://user-images.githubusercontent.com/110484578/183047494-62ef4826-1fa5-4829-be16-046942d1a46b.png" width="400" height="250">


<img src="https://user-images.githubusercontent.com/110484578/183054495-95a446cc-294f-4543-aed3-0043beec084b.png" width="500" height="350">


<img src="https://user-images.githubusercontent.com/110484578/183054626-dc5530ce-fd6d-4317-874c-3b6109d4d4bd.png" width="850" height="350">


## Plot view in Ngspice


<img src="https://user-images.githubusercontent.com/110484578/183071534-e8c8d48c-af16-4df1-9e4a-c8009a595edd.png" width="250" height="50">

<img src="https://user-images.githubusercontent.com/110484578/183071581-6206785a-814e-4d4f-9925-5c1e71a5f27e.png" width="850" height="300">



