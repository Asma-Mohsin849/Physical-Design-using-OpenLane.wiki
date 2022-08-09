# Intro of RTL to GDS-II conversion
RTL is the Verilog file that encompasses the functionality of any design at register level. For manufacturing purposes, it needs to convert it in GDS-II file i.e. the file that encompasses all the details like timings constraints, floor, power planning etc. necessary for manufacturing. The RTL to GSDII flow consists of the steps listed below:

* Synthesis
* Static Timing Analysis(STA)
* Floorplanning
* Placement
* Clock Tree Synthesis(CTS)
* Power Distribution Network (PDN)
* Routing
* GDSII conversion

# Openlane 
OpenLane flow consists of several stages. By default all flow steps are run in sequence. Each of these steps require a lot of tools in order to be compiled correctly. Let us have a look at these steps and the tools used in each step

**Synthesis**
1. yosys - Performs RTL synthesis
2. abc - Performs technology mapping
3. OpenSTA - Performs static timing analysis on the resulting netlist to generate timing reports

**Floorplan and PDN**
1. init_fp - Defines the core area for the macro as well as the rows (used for placement) and the tracks (used for routing)
2. ioplacer - Places the macro input and output ports
3. pdn - Generates the power distribution network
4. tapcell - Inserts welltap and decap cells in the floorplan

**Placement**
1. RePLace - Performs global placement
2. Resizer - Performs optional optimizations on the design
3. OpenDP - Perfroms detailed placement to legalize the globally placed components

**CTS**
1. TritonCTS - Synthesizes the clock distribution network (the clock tree)

**Routing**
1. FastRoute - Performs global routing to generate a guide file for the detailed router
2. CU-GR - Another option for performing global routing.
3. TritonRoute - Performs detailed routing
4. SPEF-Extractor - Performs SPEF extraction

**GDSII Generation**
1. Magic - Streams out the final GDSII layout file from the routed def
2. Klayout - Streams out the final GDSII layout file from the routed def as a back-up

**Checks**
1. Magic - Performs DRC Checks & Antenna Checks
2. Klayout - Performs DRC Checks
3. Netgen - Performs LVS Checks
4. CVC - Performs Circuit Validity Check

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



## Flop Ratio
* After creating a folder to save conversion data, write the command **run_synthesis** in the 1st terminal.
* This will run the synthesis successfully and will also generate a report.
* Scroll a little above and you will see the stat report.
* From here we can calculate our Flop ratio which is simply d flip flops/total cells.
* This ratio here is 1613/14876 = 0.109 = 10.9%
* This specifies how much do we have the flip flop area out of the total design area. 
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
In this section we will be extracting the spice model of an already built inverter and will perform simulations to see its behavior.

## Sizing effect of CMOS on rise and fall time
Normally PMOS is kept twice the size of NMOS due to the fact that the mobility of holes is half as compared to that of electrons. So in order to have same resistances for both the devices, we need to keep the width of PMOS twice that of NMOS. This however also affects the rise and fall time of PMOS. The rise time increases with the increase in width while the fall time decreases. 

## vstdcelldesign in magic
Now in order to start the experiment first we need to clone the files from this link:  https://github.com/nickson-jose/vsdstdcelldesign

<img src="https://user-images.githubusercontent.com/110484578/183012660-43287000-c67c-4f19-84b5-600ee5c565d4.png" width="800" height="200">

After successfully cloning it, change the directory to vstdcelldesign as shown below.

<img src="https://user-images.githubusercontent.com/110484578/183014227-754d224b-73cb-4d6c-8f14-ca2c41d0f742.png" width="800" height="80">

Now we want to see this cell design using magic. For this both the tech and the mag files are required. Having both those files write the command shown below in the terminal.

<img src="https://user-images.githubusercontent.com/110484578/183015209-995d09e8-0317-4332-a4e3-47b33a84da86.png" width="800" height="70">


This is the layout of our design that shows the power and ground rails, the CMOS devices, the metal layer connections, in short everything used in our design. You can explore it further by selecting each element and writing **what** in the command window associated with magic.


<img src="https://user-images.githubusercontent.com/110484578/183015293-4c4ba9d0-4857-4c5e-bf9d-5441846d1726.png" width="500" height="500">


## 16 Mask CMOS process
In order to manufacture a CMOS device we need the 16 Mask process. As the name shows it uses 16 masks during the whole process. Lets have a brief look at each of these steps.

### 1. Selecting a substrate 
As the first and the foremost important step we have to select the substrate for our device. In this stage we chose the doping level and the orientation of the substrate. However keep in mind that the substrate doping should be less than the well doping. 
### 2. Creating active region for transistors
We do not only have to create pockets but also need to provide isolation between them. For this purpose we follow the typical process. First we take a p type substrate. Grow Silicon dioxide layer on it. Next we deposit silicon nitrate and photoresist on it consecutively. After this **Mask 1** is used to cover all the area expect where we want to create these active regions. Next we expose them to UV radiations for having chemical reactions in the exposed regions after which we etch away the photoresist of the exposed area. Next step is to remove mask, photoresist and pass it through the process of **local oxidation** to harden the active regions. 
### 3. n well and p well formation
In this step we have to go through the same process just that to make p well we have to put **Mask 2** on n well too and vice versa. Also instead of using UV radiations we use Boron for p type and phosphorus for n type wells. This process of creating wells is called **Twin Tub process**. 
### 4. Formation of gate
This is the most crucial step in the formation of CMOS as there are many factors that need to be taken care of. For example in order to control the threshold voltage of the gate, we have to maintain the oxide capacitance and the doping concentration. In this step we follow the same process just that boron and phosphorus implantations are done with low energy. Also note that the oxide needs to be fixed as it has undergone so many chemical reactions till now. So we remove it and grow a new high quality one.
### 5. Lightly Doped Drain (LDD) formation
LDD needs to be created because of the following 2 effects
1. Hot Electron Effect
2. Short Channel Effect
As you know that electric field is inversely proportional to the doping levels so as electric field strength increases it can break Si-Si bonds . Also for short channels drain fields penetrates channel. So in order to avoid these, we create P- and N- drains in pmos and nmos.
### 6. Source and Drain formation
In this step, in order to form source and drain we follow the same process except the fact that the boron and arsenic are implanted with medium energies.
### 7. Steps to form contacts and interconnects
First we need to etch the thin screen oxide using HF acid. Then titanium is deposited on wafer surface using sputtering. After this it is heated in a furnace which results in low resistance titanium. Next polysilicon layer is deposited, then mask is used to cover grown silicon dioxide places after which it is exposed to UV lights. And at last all extra things are etched away.
### 8. Higher level metal formation
Deposit thick layer of silicon dioxide with boron. Next use CMP for planarizing the surface. After this same process is followed except that blanket tungsten is used for contact holes. In this way we create a lot of metal layers that will help us later in the routing step.


## Extracting and updating spice model

In order to extract the spice netlist from the magic layout write the command shown below in the command window of magic.

<img src="https://user-images.githubusercontent.com/110484578/183044049-38a38a2f-c315-47d8-ab27-b5d31fda8053.png" width="500" height="100">


After this we need to check if the spice file is extracted or not. For this purpose we listed all the documents in the vsdtcelldesign folder and can see that our file was extracted successfully.


<img src="https://user-images.githubusercontent.com/110484578/183044124-828f74af-ae26-4f75-bb57-2a57daab42b2.png" width="600" height="200">



Next open the spice file to view it. It will look something like this.


<img src="https://user-images.githubusercontent.com/110484578/183047494-62ef4826-1fa5-4829-be16-046942d1a46b.png" width="400" height="250">

Since we want to edit this file so type **gedit sky130_inv.spice** in the terminal. Next make all the changes such as done in the picture shown below. Here we have added our own pmos and nmos files and given the input of a pulse for simulation.

<img src="https://user-images.githubusercontent.com/110484578/183054495-95a446cc-294f-4543-aed3-0043beec084b.png" width="500" height="350">


After making all these changes, save the .spice file and go to the terminal. Now in order to view our file in ngspice write the command **ngspice sky130_inv.spice** in the opened terminal.

<img src="https://user-images.githubusercontent.com/110484578/183054626-dc5530ce-fd6d-4317-874c-3b6109d4d4bd.png" width="850" height="350">


## Plot view in Ngspice

As the last step we want to plot the graphs of input and output vs time in ngspice so for that we need to write the command **plot y vs time a** in the opened ngspice window. Here y is the output and a depicts the input to our circuit.

<img src="https://user-images.githubusercontent.com/110484578/183071534-e8c8d48c-af16-4df1-9e4a-c8009a595edd.png" width="250" height="50">

This is the plot that we get to see at the end. This clearly depicts the functionality of an inverter and from this graph we can find different timings like propagation delay, rise transition time, fall transition time etc.


<img src="https://user-images.githubusercontent.com/110484578/183071581-6206785a-814e-4d4f-9925-5c1e71a5f27e.png" width="850" height="300">



***


# Day 4 - Pre-layout timing analysis and importance of good clock tree
## Routing and Track info
 Tracks.info file is being used by tracks as the guiding rules for drawing the tracks. They tell the origin and spacing between two tracks in each direction and for each layer. For example in the figure shown below first line shows that for li1 layer it needs to have a offset of 0.23 and a pitch of 0.46 in horizontal direction. Similarly next row shows the specifications for Y axis. In this way it describes the track info for all layers.

<img src="https://user-images.githubusercontent.com/110484578/183245710-91d5eac2-3999-43bf-acbd-cab19d7a2485.png" width="350" height="350">

## LEF File of Standard Cell
In order to view our cell in magic first we set the grid according to the track info. For this open the .mag file and write the command given below in the window of magic

**grid 0.46um 0.34um 0.23um 0.17um**

We have some standard DRCs that must be followed. These are
1. Input and output port must lie on intersection of vertical and horizontal tracks.
2. Width of Standard Cell should be in odd multiple of horizontal track pitch.
3. Height should be in odd multiple of vertical track pitch. 

Given below figure shows that all of these DRCs are checked.

<img src="https://user-images.githubusercontent.com/110484578/183307507-3431f9b3-7dda-433b-89f2-e6b7d38dc5cc.png" width="350" height="450">


Next in order to save this .mag file and create lef file write the below commands in the console window of magic

**save sky130_vsdinv.mag**

**lef write**

## Adding Custom Made Cell to the Library
Now in order to add this cell to our library, we have to import the .lef file of our and other standard cells to the src folder in our design. This can also be seen in the images given below

![image](https://user-images.githubusercontent.com/110484578/183307901-70ba4422-c978-4636-afea-312ca392ad97.png)

![image](https://user-images.githubusercontent.com/110484578/183308225-1afd5926-8d18-47d8-a99d-45e68fd4bef9.png)

### Editing the config.tcl file
In order to add our custom made cell in the library made the changes shown below in the config.tcl file.

<img src="https://user-images.githubusercontent.com/110484578/183311206-404f7520-218c-43b1-b845-ca8536adfbb5.png" width="500" height="450">

After this prep the design and write the 2 commands shown below in the terminal. After this we run synthesis and see that there are 1554 instances of our cell in the design.

![image](https://user-images.githubusercontent.com/110484578/183309494-326def6e-d05e-49a6-ad35-ee79d8f5aa69.png)

## Reducing the Slack Time
Next problem we encounter is the slack time. Slack should always be positive or 0 in order for our design to function. However in our design it is negative so we have to change some design strategies to encounter it. Here are some common suggestions to reduce slack time
1. Set synth strategy to optimize delay.
2. Increase cell size.
3. Enable buffering.
4. Increase driving strength of input cell.

Here we changed our synth strategy and run synthesis after it.

![image](https://user-images.githubusercontent.com/110484578/183311622-9d1a7f78-e62e-4761-a864-ae96d1ec8fb7.png)

It can be seen that now our tns(Total Negative Slack) and wns(Worst Negative Slack) both are zero. Hence we have achieved our desired results

![image](https://user-images.githubusercontent.com/110484578/183339773-02d5b949-3d1b-4be7-9220-cb993e42a56b.png)

After this we need to excecute the following commands

**run_floorplan**

**run_placement**

### Magic view after placement
In order to view our design in magic write the command shown below in the terminal

![image](https://user-images.githubusercontent.com/110484578/183341495-530c7468-14c7-42c7-a526-eb82d6fef7a5.png)

<img src="https://user-images.githubusercontent.com/110484578/183341525-b647bff7-0d35-4ab5-8ae7-9d8cb74e6d28.png" width="400" height="400">



### Clock Tree Synthesis
CTS is a way to ensure that all cells that are bound to get the same clock have zero skew i.e. they should get the clock edges at the same time. Now there are many techniques for CTS but the one we will use is **H Tree**. In openlane TritonCTS tool is used to perform this synthesis. 

After placement we run the command given below for CTS

**run_cts**

<img src="https://user-images.githubusercontent.com/110484578/183352667-1a2789d2-372c-41e1-8b58-05f3474f0131.png" width="600" height="300">

Here we can see that now our slack time is positive as desired. 

***

# Day 5 - Final steps for RTL2GDS using tritonRoute and openSTA
## Power Distribution Network
Next we want to provide power to our whole chip. For this purpose we use PDN to
1. Generate power ring in the space between our core and die.
2. Place power rails on our chip.

For this purpose we write the following command in the terminal
**gen_pdn**

![image](https://user-images.githubusercontent.com/110484578/183376386-f380ff06-a37e-42bc-878b-ed0e7a6198ee.png)

## Routing
In routing we have 2 steps
**1. Global Routing**
 Global or fast routing provides routing guides for our interconnects. They give information about the layers and where the nets will be placed.
**2. Detailed Routing**
 Detailed routing lay metal traces to actually generate the routes. In addition to this, they also check for DRCs.

For routing write the following command in the terminal
**run_routing**

![image](https://user-images.githubusercontent.com/110484578/183380359-0dfe94c3-8c66-4c97-b750-4c0fa0e0f3c8.png)

After this if you see any violations of DRC you will have to correct them manually. SPEC file is also generated during the process. It represents the wires on the chip in ASCII format according to IEEE standards. 

<img src="https://user-images.githubusercontent.com/110484578/183410217-29952446-50e2-4f0f-8633-57930eb019ad.png" width="350" height="450">

***

# References
* OpenLANE: https://github.com/The-OpenROAD-Project/OpenLane
* VLSI System Design: https://www.vlsisystemdesign.com/

***

# Acknowledgement
* [Kunal Ghosh](https://github.com/kunalg123), Co-founder, VSD Corp. Pvt. Ltd.
* [Nickson Jose](https://github.com/nickson-jose)