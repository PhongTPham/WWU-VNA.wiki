
## Abstract

Vector network analyzers are used to test component specifications and verify design simulations to make sure systems and their components work properly together. These devices are very useful during while designing circuits that have various components that must interact with each other. However, vector network analyzers are very expensive; in the thousands of dollars range. Dr. Frohne wanted to design and build a vector network analyzer that would provide accurate results while being affordable. For the past few years, he has been trying to improve his VNA design by assigning the VNA as a class project.

### Project Definition

This project has been in development for a few years now; being worked on by Dr. Frohne's "ENGR 357" classes each spring quarter. The project goal was to design, improve, and calibrate a "Vector Network Analyzer", VNA, device. The previous classes from years before had come far with their designs with each year improving the previous. Now, picking up where the previous year left off, testing needs to be done to determine how the VNA can be improved to be an accurate and reliable device as its purpose is a precision measurement tool.

### Design

My design was built off of the previous years v0.5 design with the idea changes to use an additional out-port of the oscillator via jumper so that there are dedicated outputs for the DUT and reference signal so that you're measuring Vs and not Vi, adding op-amp buffers to reduce the noise between the low pass filter and the ADC, and using MSP432s own differential mode to solve the balun problem that caused an issue extending to low frequencies. The differential mode on the MSP432 should also give better results with an improvement of roughly 60db.

The hardware changes included the previously mentioned op-amp buffers to be placed right before the connection to the MSP432 and after the LPFs. To implement a change for differential mode that meant converting the singled ended LPFs of v0.5 to differential LPFs while also adding a transformer as a converter in between the NL7WB66 switches and LPFs to convert from single ended to differential. A jumper was added to connect CLK1 and the ref_in wiring for the dedicated outputs. Voltage dividers were added to the transformers as well. 

Software changes were mostly just editing the Energia code from v0.5. Researching the differential mode for the MSP432 I found example code, adc14_single_differential_2s_compliment,  that uses the ADC14 module mode in differential mode that I used as reference to edit my ADC14vna file. This included adding a function that converts the ADC result (14-bit) to a float with respect to a 3.3v reference, some code to switch the  data mode to 2's Complement mode, and some edits to modify the GPIO and ADC configurations for pins P5.0, P5.1, P5.4 and P5.5 so that differential port pairs of A0 and A1, and A4 and A5 were ready for use. 

## KIDCAD 

### 2018 VNA Schematic

![sch2018](2018_VNA_SCH.png)

### 2018 VNA PCB

![PCB2018](pcb2018.png)

### 2019 VNA Schematic

![schVNA](SchematicVNA.png)

### 2019 VNA PCB

![pcbVNA](pcbVNA.png)

## Physical VNA

![](VNA.png)

![](VNA2.png)


### Initial Hardware Troubleshooting

When we first got the parts shipped in we were actually lacking parts. We only had three transformers when Tanek and I both needed 2 each. This meant we only actually had enough to build one design. We ended up choosing my design and built it. My PCB design had a problem where I had forgotten to check all of our available inductors and found out we did not have 50mH inductors for my design. I ran a test on LTSpice with 100mH inductors and the outputs did not look substantially changed so I went ahead and used the 100mH inductors. 

I also ran into an issue I made where I accidentally bridged the pins on my oscillator and when trying to fix the bridging I burned a hole into my PCB and warped the tracing. This meant I had to restart my entire PCB because it made all the traces unusable. This set me back because of the time taken for both PCBs. 

### Initial Software Configuration

The most difficult part about this design was looking back on all the code used for the v0.5 board. The actual changes weren't too difficult but because I didn't build this code myself I didn't know what ADC memory was configured and what every function was actually used. This meant looking back often to see what was already established and what I could change while following the precedent. 

I also had to make a small edit to wwu_vna.ino to account for the CLK1 output so that Energia/Codecomposer would actually read the output.

### Testing

We tested the v0.5 board on Energia and Octave to find the frequency sweeps, voltage measurements and Smith Chart plots. We however did not archive all of the data and as a result not all of it is available on the wiki to compare. We tested our v0.6 board with an open, closed and Z0 load at 25000 and 60000 Hz with an amount of 100 frequencies. We sweeped with these settings and tested voltages at 25000 and 60000 to find values on Energia. We used Octave to plot our frequency and voltages. These plots aren't what we wanted as they have jumps in magnitude and we're not sure why. We then used the octave code supplied from Dr Frohnes wiki to plot our Smith chart. The Smith chart however looks very off from how it's supposed to look when we originally used Dr.Frohne's v0.5 board. We think it might be because we never adjusted the Smith chart code for our CLK1 extra output but we couldn't find where to edit for that.

## Results

### Frequency Sweep

Legend for Frequency Plot

Blue: measured real

Red: measured imaginary

Yellow: reference real

Purple: reference imaginary

### V0.5 Frequency w/ Load Z0

![v0.5FreqL](v0.5Freq.png)



## V0.6 Freq Sweeps with min frequency 25k, max frequency 60k, amount 100 parameters

### Load Open

![](Freq_of_Load_Open(Good).png)

### Load Closed

![](Freq_of_Load_Closed(Good).png)

### Load Z0

![](Freq_of_Load_Z0(Good).png)


## Voltage Measurements

Legend for Voltage Plots

Blue: Reference

Red: Measured
 
### At 25000 Hz

### Load Open

![](Open_V_25000.png)

### Load Closed

![](Closed_V_25000.png)

### Load Z0

![](Z0_V_25000.png)

## At 60000 Hz

### Load Open

![](Open_V_60000.png)

#### Load Closed

![](Closed_V_60000.png)

### Load Z0

![](Z0_V_60000.png)


## Smith Chart Results for Loads Closed, Open, and Z0

## Load Closed

![Smith LC](Smith_Chart_Short.png)

## Load Open

![Smith LO](Smith_Chart_Open.png)

## Load Z0

![Smith LZ](Smith_Chart_Load_Z0.png)

### Conclusion

Overall our design mostly works but it's not optimal and satisfactory to what we wanted it look like. The code for the VNA itself works fine and the VNA board doesn't have noticeable issues so it might just require some value tweaking for the PCB parts. However the Smith chart code for my design will need to require further inspection to find why out it's not producing results we were aiming for. Next years class might be able to iron out the details because it doesn't require any editing on the code for Energia; the only changes I see are the aforementioned Smith chart code and some PCB value tweaks.
