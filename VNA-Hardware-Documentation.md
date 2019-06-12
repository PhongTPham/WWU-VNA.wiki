### Problems

There wasn't much issue with building the VNA except for the fact we did not have 50mH inductors and I had to substitute it with 100mH inductors. The other issue was when I was hand soldering my oscillator on and there was solder bridging and when I tried to fix it I ended burning a hole into my PCB which warped the wire tracing which rendered that board useless. I had to salvage the transformers from that board and build another PCB. The amount of parts on the PCB also made building a second PCB take considerable time. I also chose the wrong differential pin pairs for the my PCB design so I had to cut our wire tracing for A3 and solder a jumper wire to A5 so that we would have a differential pairing of A0, A1, A4 and A5. 

### Testing

When testing the VNA board with Energia we noticed strange values from our frequency sweep and voltage measurements so I used an oscilloscope to probe the testing points. We found from this testing that there was nothing coming from CLK1 which lead us to found that we did not activate CLK1 from the oscillator function code in our WWWU_VNA.ino.  

### Improvements

It'd be best to order the correct values of inductors for whoever designs this next and needs certain values. Choosing a bigger board for his design would be good idea too to help with building it and testing it after the fact. Picking the correct differential pairing of pins would resolve the issue of having to solder a jumper wire as well. 