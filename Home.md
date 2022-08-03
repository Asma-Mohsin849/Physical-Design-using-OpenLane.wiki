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

