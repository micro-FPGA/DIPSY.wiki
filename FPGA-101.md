If you write 

LED <= BUTTON;

and download the compiled binary image to some FPGA then pressing the button would make the LED lit. There is no processor, no machine code, no software loops. FPGA implements a wire between the LED and button. The wire works at wire speed so if you could toggle the switch 500 Million times per second then the LED would see a signal with frequency of 500 MHz. It makes no Sense to drive a regular LED with 500 MHz, but when we change the LED with laser diode then we could encode 1GB/s data stream on the button input.

Want to try it out?

Upload the schematic PDF of your FPGA board and give AI following prompt:

Look at the schematic, check LED and button polarity and implement FPGA code that makes LED lit when button is pressed. Give me VHDL and constraints file. 

VHDL is one of the two main HDL Hardware Design Languages, the other is verilog. You can change the prompt for verilog and observe the difference. 

Now this where I do not know if it works, but you can try: ask your AI to generate FPGA project file and download the compiled binary (it is called bitstream). FPGA tools from most FPGA vendors include MCP server interface for AI agents.















