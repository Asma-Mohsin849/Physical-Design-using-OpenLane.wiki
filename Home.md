# Intro of RTL to GDS-II conversion
RTL is the Verilog file that encompasses the functionality of any design at register level. For manufacturing purposes, it needs to convert it in GDS-II file i.e. the file that encompasses all the details like timings constraints, floor, power planning etc. necessary for manufacturing.
# Openlane 
# Day 1 -Inception of open-source EDA, OpenLANE and Sky130 PDK
## Invoking Openlane and use of interactive mode
* Go to openlane directory and open terminal. 
* Here we need to create a shell of openlane in which we can perform the conversion. 
* In order to invoke it, we need to write the command of **docker** or **make mount** in the opened terminal. 
* next **./flow.tcl -interactive** command is used to run our system in interactive mode. There are basically 2 modes of conversion i.e. interactive and non-intractive. In the non-interactive mode you cannot observe intermediate steps.
* If you want to use non interactive mode use command **./flow.tcl design(name of ur design)**. 
* Next type the command **package require openlane 0.9**. This will install all the dependencies related to this particular version.
![image](https://user-images.githubusercontent.com/110484578/182667001-9ea62f03-ad31-463f-99fc-739c520ccc22.png)


## Merging skywater130 and openlane pdks
![image](https://user-images.githubusercontent.com/110484578/182667309-6d2c44b6-05ae-4578-a3db-50f3a58d8321.png)


## Example of Risc V architecture
![image](https://user-images.githubusercontent.com/110484578/182667928-befb3957-cb82-4ed8-a122-e93c1b456c8c.png)


## Clock Ratio

![stat report](https://user-images.githubusercontent.com/110484578/182668324-36f6e9a8-d925-44cb-b1b4-535c7dc4e393.png)
