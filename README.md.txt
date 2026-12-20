 Week 1 – UART Architecture and Design Planning

1. What I Built

- Designed the UART Transmitter block diagram.
- Prepared an 8N1 UART frame diagram.
- Calculated clock dividers for 9600 and 115200 baud rates using a 50 MHz clock.
- Studied the effect of baud rate mismatch.
- Planned the UART transmitter module ports.

 2. UART Diagrams

Transmitter Block Diagram

UART_TX_blockdig.png

UART Frame Diagram

UART_FRAME.png

3. Clock Divider Calculations

System Clock Frequency = 50 MHz

Formula:

Clock Divider = Clock Frequency / Baud Rate

For 9600 baud:

Clock Divider = 50,000,000 / 9600 = 5208.33

Selected Divider = 5208

For 115200 baud:

Clock Divider = 50,000,000 / 115200 = 434.03

Selected Divider = 434
4. Effect of Baud Rate Mismatch
If the transmitter and receiver operate at different baud rates, the receiver may sample data at incorrect times, resulting in corrupted data or framing errors.

Both devices must use compatible baud rates for reliable communication.
5. UART Transmitter Module Ports

Signal	Direction Width	Description
clk	Input	1 bit	System clock
rst_n	Input	1 bit	Active-low reset
data_in	Input	8 bits	Parallel input data
tx_startInput	1 bit	Starts transmission
tx	Output	1 bit	Serial data output
busy	Output	1 bit	Indicates transmission status

 6. Results

- UART 8N1 frame structure completed.
- Clock divider values calculated.
- Transmitter module interface planned.

 7. Learning Outcome

Understood UART frame structure, LSB-first transmission, baud rate generation basics, and transmitter module architecture.

 Tools Used

- draw.io
- Verilog HDL (module planning)
- GitHub