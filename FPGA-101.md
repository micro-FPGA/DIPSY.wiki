If you write 

LED <= BUTTON;

and download the compiled binary image to some FPGA then pressing the button would make the LED lit. There is no processor, no machine code no software loops. FPGA implements a wire between the LED and button. The wire works at wire speed so if you could toggle the switch 500 Million times per second then the LED would see a signal with frequency of 500 MHz. It makes no Sense to drive a regular LED with 500 MHz, but when we change the LED with laser diode then we could encode 1GB/s data stream on the button input.