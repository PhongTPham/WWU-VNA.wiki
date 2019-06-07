

## Abstract

Vector Network Analyzers are used to test component specifications and verify design simulations to make sure systems and their components work properly together. These devices are very useful during while designing circuits that have various components that must interact with each other. However, vector network analyzers are very expensive; in the thousands of dollars range. Dr. Frohne wanted to design and build a vector network analyzer that would provide accurate results while being affordable. For the past few years, he has been trying to improve his VNA design by assigning the VNA as a class project.

### Project Definition

This project has been in development for a few years now; being worked on by Dr. Frohne's "ENGR 357" classes each spring quarter. The project goal was to design, improve, and calibrate a "Vector Network Analyzer", VNA, device. The previous classes from years before had come far with their designs with each year improving the previous. Now, picking up where the previous year left off, testing needs to be done to determine how the VNA can be improved to be an accurate and reliable device as its purpose is a precision measurement tool.

### Design

My design was built off of the previous years v0.5 design with the idea to use an additional out-port via jumper, op-amp buffers and the MSP432s own differential mode. This is intended to solve the balun problem that caused an issue extending to low frequencies. 

### Initial Hardware Troubleshooting

### Initial Software Configuration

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

### V0.6 Freq w/ Load Open
Measured

![v0.6FreqOMeas](v0.6LoadOpenMeas.png)

Reference

![v0.6FreqORef](v0.6LoadOpenRef.png)

### Smith Chart Results for Loads Closed, Open, and Z0

Load Closed

![Smith LC](Smith_Load_Closed.png)

Load Open

![Smith LO](Smith_Load_Open.png)

Load Z0

![Smith LZ](Smith_Load_Z0.png)