
## Background

The code for my 2019 Vector Network Analyzer (VNA) design will be primarily piggy-backing off of the Energia code that was made by Dr. Frohne and JD. My only changes to the VNA hardware that would affect the code was that I chose to use the differential mode that the MSP432 offers. This meant that I would need to add libraries from the Texas Instrument and change the pins I want to use on my MSP432. I also have to comb through all the prior files to make sure I understand what's going on with the code. This took a lot of time since there's a lot of third party libraries and customer made libraries along with functions that weren't super well commented with some files that were well commented.

## Troubleshooting

### Software

Finding the TI libraries wasn't too difficult and I just had to change my ADC14singleDifferential2sCompliment.c into .cpp and .h files. Then I had to change the names of functions so that they wouldn't conflict with an existing ADC14VNA file. I did this to test out that functions for the differential mode ran with existing code. After this I took functions and variables in the differential files and moved them to the ADC14VNA.cpp file and .h file where appropriate to set up the MSP432's differential mode.

I changed the configuration the MSP432 pins P5.4 and P5.5 for (A0 and A1) the reference channel and P5.1 and P5.2 (A3 and A4) for test channel for GPIO to accommodate for the differential mode on my differential MSP432 design.

Code was changed to configure the multi sequence mode from non differential ADC inputs of A4 and A6 to differential inputs ADC inputs of A0 and A4 that paired them up with A1 and A5 respectively for differential pin pairs.

### Hardware

There wasn't much issue with building the VNA except for the fact we did not have 50mH inductors and I had to substitute it with 100mH inductors. The other issue was when I was hand soldering my oscillator on and there was solder bridging and when I tried to fix it I ended burning a hole into my PCB which warped the wire tracing which rendered that board useless. I had to salvage the transformers from that board and build another PCB. The amount of parts on the PCB also made building a second PCB take considerable time. I also chose the wrong differential pin pairs for the my PCB design so I had to cut our wire tracing for A3 and solder a jumper wire to A5 so that we would have a differential pairing of A0, A1, A4 and A5.

## Testing

When testing the VNA board with Energia we noticed strange values from our frequency sweep and voltage measurements so I used an oscilloscope to probe the testing points. We found from this testing that there was nothing coming from CLK1 which lead us to found that we did not activate CLK1 from the oscillator function code in our wwu_vna.ino. So I added a line of code on wwu_vna.ino to get the oscillator to run CLK1.

## Improvements

My pins 5.1 and 5.1 (A3 and A4) while "adjacent" are not sequential in numbering. TI confirmed that A3 and A4 are not a differential pair. So to remedy this I'd have to cut the trace to either A3 or A4 and pair up A3 with A2 or A4 with A5. I ended up choosing to cut A3 and pair A4 with A5. A design improvement in the future is to just use adjacent and sequential pins so this problem doesn't occur. Picking the correct differential pairing of pins would resolve the issue of having to solder a jumper wire as well.

It'd be best to order the correct values of inductors for whoever designs this next and needs certain values. Choosing a bigger board for his design would be good idea too to help with building it and testing it after the fact.