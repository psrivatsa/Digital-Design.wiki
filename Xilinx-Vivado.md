** MCS File Creation **  

MCS format file is the file that can be used to program the flash memory on FPGA boards to load design on reboot.
Else the design needs to be loaded as a *.bit file through JTAG.

%% _Command line_   
`write_cfgmem -format MCS -size 1024 -interface BPIX16 -loadbit "up 0x0 path/design.bit" -file path/design.mcs`  

** Virtual IO (VIO) **

This can be added from Xilinx IP catalog to provide N inputs and/or outputs, which can be further connected in design to control certain ports (like reset). The VIO will be automatically part of chipscope debugger, which can be used to control the IO's during run-time. Useful for debugging.