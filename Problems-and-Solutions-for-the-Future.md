## Problems

### Initial Hardware Troubleshooting

When we first got the parts shipped in we were actually lacking parts. We only had three transformers when Tanek and I both needed 2 each. This meant we only actually had enough to build one design. We ended up choosing my design and built it. My PCB design had a problem where I had forgotten to check all of our available inductors and found out we did not have 50mH inductors for my design. I ran a test on LTSpice with 100mH inductors and the outputs did not look substantially changed so I went ahead and used the 100mH inductors. 

I also ran into an issue I made where I accidentally bridged the pins on my oscillator and when trying to fix the bridging I burned a hole into my PCB and warped the tracing. This meant I had to restart my entire PCB because it made all the traces unusable. This set me back because of the time taken for both PCBs. 

### Initial Software Configuration

The most difficult part about this design was looking back on all the code used for the v0.5 board. The actual changes weren't too difficult but because I didn't build this code myself I didn't know what ADC memory was configured and what every function was actually used. This meant looking back often to see what was already established and what I could change while following the precedent. 

I also had to make a small edit to wwu_vna.ino to account for the CLK1 output so that Energia/Codecomposer would actually read the output.

I wasn't able to get the Octave code running for the Smithchart code and had to use TaNek's linux account to get it to run. The code said Serial wasn't yet implemented in Octave even though I had installed the Octave package that included that. This wasn't an issue TaNek ran into so we're not sure why this happened. 

The voltage measurements from our design had a voltage spike to an extremely high number every time it hit 0. I speculate this is because with differential mode it takes a difference between the positive and negative channels and something in the code to compute this isn't taking into account the value might go below zero which is why the value being outputted is so high. A look into the wwu_vna.ino code, the MSP432 user manual and the voltageMeasurement function could fix this. 

## Improvements and Possible Solutions

* Proof checking for the available parts for your design and ordering otherwise

* Choosing the correct differential pin pairings

* Looking into the voltageMeasurement function by using the MSP432 user guide

* Examining the Smith Chart octave code and seeing why it's outputting the way it does