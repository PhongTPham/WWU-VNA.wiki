
## Abstract

Vector Network Analyzers are used to test component specifications and verify design simulations to make sure systems and their components work properly together. These devices are very useful during while designing circuits that have various components that must interact with each other. However, vector network analyzers are very expensive; in the thousands of dollars range. Dr. Frohne wanted to design and build a vector network analyzer that would provide accurate results while being affordable. For the past few years, he has been trying to improve his VNA design by assigning the VNA as a class project.

### Project Definition

This project has been in development for a few years now; being worked on by Dr. Frohne's "ENGR 357" classes each spring quarter. The project goal was to design, improve, and calibrate a "Vector Network Analyzer", VNA, device. The previous classes from years before had come far with their designs with each year improving the previous. Now, picking up where the previous year left off, testing needs to be done to determine how the VNA can be improved to be an accurate and reliable device as its purpose is a precision measurement tool.

### Design

My design was built off of the previous years v0.5 design with the idea changes to use an additional out-port of the oscillator via jumper so that there are dedicated outputs for the DUT and reference signal so that you're measuring Vs and not Vi, adding op-amp buffers to reduce the noise between the low pass filter and the ADC, and using MSP432s own differential mode to solve the balun problem that caused an issue extending to low frequencies. 

The hardware changes included the previously mentioned op-amp buffers to be placed right before the connection to the MSP432 and after the LPFs. To implement a change for differential mode that meant converting the singled ended LPFs of v0.5 to differential LPFs while also adding a transformer as a converter in between the NL7WB66 switches and LPFs to convert from single ended to differential. A jumper was added to connect CLK1 and the ref_in wiring for the dedicated outputs. Voltage dividers were added to the transformers as well. 

Software changes were mostly just editing the Energia code from v0.5. Researching the differential mode for the MSP432 I found example code, adc14_single_differential_2s_compliment,  that uses the ADC14 module mode in differential mode that I used as reference to edit my ADC14vna file. This included adding a function that converts the ADC result (14-bit) to a float with respect to a 3.3v reference, some code to switch the  data mode to 2's Complement mode, and some edits to modify the GPIO and ADC configurations for pins P5.0, P5.1, P5.4 and P5.5 so that differential port pairs of A0 and A1, and A4 and A5 were ready for use. 

### Initial Hardware Troubleshooting

When we first got the parts shipped in we were actually lacking parts. We only had three transformers when Tanek and I both needed 2 each. This meant we only actually had enough to build one design. We ended up choosing my design and built it. My PCB design had a problem where I had forgotten to check all of our available inductors and found out we did not have 50mH inductors for my design. I ran a test on LTSpice with 100mH inductors and the outputs did not look substantially changed so I went ahead and used the 100mH inductors. 

I also ran into an issue I made where I accidentally bridged the pins on my oscillator and when trying to fix the bridging I burned a hole into my PCB and warped the tracing. This meant I had to restart my entire PCB because it made all the traces unusable. This set me back because of the time taken for both PCBs. 

### Initial Software Configuration

The most difficult part about this design was looking back on all the code used for the v0.5 board. The actual changes weren't too difficult but because I didn't build this code myself I didn't know what ADC memory was configured and what every function was actually used. This meant looking back often to see what was already established and what I could change while following the precedent. 

I also had to make a small edit to wwu_vna.ino to account for the CLK1 output. 

### Conclusion

## KIDCAD 

### 2018 VNA Schematic

![sch2018](2018_VNA_SCH.png)

### 2018 VNA PCB

![PCB2018](pcb2018.png)

### 2019 VNA Schematic

![schVNA](SchematicVNA.png)

### 2019 VNA PCB

![pcbVNA](pcbVNA.png)

## Results

### Frequency Sweep

### V0.5 Frequency w/ Load Z0

![v0.5FreqL](v0.5Freq.png)



## V0.6 Freq Sweeps with min frequency 25k, max frequency 60k, amount 100 parameters

### Load Open

![](Freq of Load Open (Good).png)

### Load Closed

![](Freq of Load Closed (Good).png)

### Load Z0

![](Freq of Load Z0 (Good).png)


## Voltage Measurements 
### At 25000 Hz

### Load Open

![](Open V 25000.png)

### Load Closed

![](Closed V 25000.png)

### Load Z0

![](Z0 V 25000.png)

## At 60000 Hz

### Load Open

![](Open V 60000.png)

#### Load Closed

![](Closed V 60000.png)

### Load Z0

![](Z0 V 60000.png)


## Smith Chart Results for Loads Closed, Open, and Z0

## Load Closed

![Smith LC]('Smith Chart Open'.png)

## Load Open

![Smith LO]("Smith Chart Open".png)

## Load Z0

![Smith LZ]("Smith Chart Load Z0.png")