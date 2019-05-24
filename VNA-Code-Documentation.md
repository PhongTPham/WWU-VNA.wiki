
## Background

The code for my 2019 Vector Network Analyzer (VNA) design will be primarily piggy-backing off of the Energia code that was made by Dr. Frohne and JD. My only changes to the VNA hardware that would affect the code was that I chose to use the differential mode that the MSP432 offers. This meant that I would need to add libraries from the Texas Instrument and change the pins I want to use on my MSP432. I also have to comb through all the prior files to make sure I understand what's going on with the code. This took a lot of time since there's a lot of third party libraries and customer made libraries along with functions that weren't super well commented with some files that were well commented.

## Troubleshooting

Finding the TI libraries wasn't too difficult and I just had to change my ADC14singleDifferential2sCompliment.c into .cpp and .h files. Then I had to change the names of functions so that they wouldn't conflict with an existing ADC14VNA file.

I need to set the pins P5.4 and P5.5 for the reference channel and P5.1 and P5.2 for test channel to accommodate for the differential mode on my differential MSP432 design.

## Improvements

My ADC files are separate and could work concurrently. But I could merge them together to have one single file instead so that I can edit the code however I want at the any technical level that I want in case I wanted control over every little detail. This allow me to debug the code better and change whatever I need to improve the efficiency of my project.