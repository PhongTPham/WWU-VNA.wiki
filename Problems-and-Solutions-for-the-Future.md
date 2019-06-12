## Problems

### Initial Hardware Troubleshooting

When we first got the parts shipped in we were actually lacking parts. We only had three transformers when Tanek and I both needed 2 each. This meant we only actually had enough to build one design. We ended up choosing my design and built it. My PCB design had a problem where I had forgotten to check all of our available inductors and found out we did not have 50mH inductors for my design. I ran a test on LTSpice with 100mH inductors and the outputs did not look substantially changed so I went ahead and used the 100mH inductors. 

I also ran into an issue I made where I accidentally bridged the pins on my oscillator and when trying to fix the bridging I burned a hole into my PCB and warped the tracing. This meant I had to restart my entire PCB because it made all the traces unusable. This set me back because of the time taken for both PCBs. 

### Initial Software Configuration

The most difficult part about this design was looking back on all the code used for the v0.5 board. The actual changes weren't too difficult but because I didn't build this code myself I didn't know what ADC memory was configured and what every function was actually used. This meant looking back often to see what was already established and what I could change while following the precedent. 

I also had to make a small edit to wwu_vna.ino to account for the CLK1 output so that Energia/Codecomposer would actually read the output.

I wasn't able to get the Octave code running for the Smithchart code and had to use TaNek's linux account to get it to run. The code said Serial wasn't yet implemented in Octave even though I had installed the Octave package that included that. This wasn't an issue TaNek ran into so we're not sure why this happened. 

## Improvements

Overall our design mostly works but it's not optimal and satisfactory to what we wanted it look like. The code for the VNA itself works fine and the VNA board doesn't have noticeable issues so it might just require some value tweaking for the PCB parts. However the Smith chart code for my design will need to require further inspection to find why out it's not producing results we were aiming for. Next years class might be able to iron out the details because it doesn't require any editing on the code for Energia; the only changes I see are the aforementioned Smith chart code, choosing a correct pair of differential pin pars from the start and some PCB value tweaks.