

# Set of tools

- all open source, downloadable freely. Let You produce quality stuff without tethering to servers.
- I work on Apple Mac, which is identical to Linux.
- Cannot provide much help on Windows.

| tool     | what it does           | source | more info                                     |
|----------|------------------------|---|-------------------------------------------|
| python   | good to know scripting |  | scripts are the lubricant of all workflows    |
| vi       | my favorite text editor|  | Use whatever You like |
| sed      | handy text file formatter   |  | sed -e "s/clk/CLK1/g"  file0 > file1 : replaces strings from file to file |
| git      | version control        |  | enables sharing across many users / computers |
| typora   | display of .md files   |  | costs few shekels. displays .md files. note that all browsers also display .md |
| draw.io  | drawing diagrams       |  | free, useful to draw nice graphics, exports to .svg and .png    |
| wavedrom | drawing waveforms      |  | free, text input, draws nice timing diagrams  |
| dot      | graphviz               |  | graphviz is a package that turns text description into graph. |
|          |                        |  |  dot is the language of the description.                  |
| icarus   | free verilog simulator |  | reads verilog sources and  runs simulations |
| | executable is iverilog |  | iverilog -g2012 -o tb.vvp <files> |
| verilator  | free verilog simulator |  | bit more complex to use. but speed wise? commercial!! |
| gtkwave  | free VCD waves viewer      |  | reads VCD files (produced by icarus and all other simulators |
|          |                        |   |and display graphic waves. works in Linux,Mac and Windows |
| dinotrace|  free VCD waves viewer     |  | older and different |
| **MORE** |  **ADVANCED**          |  |                                                           |
| regfile.py| regfile generator     |ilia  | my tool (thus free): text to verilog of register file       |
| efinix   |  simple FPGA envir     |  |   simple to get hang of it.                               |
| altera   |  heavy load FPGA envir  |  |  by Intel                                                |
| xilinx/ vivado |  heavy load FPGA envir  |  |  by AMD                                      |
| vcd_python3 | python scans VCD file |ilia  | helps debug test runs.                                  |
| genver.py | macro preprocessor    | ilia | verilog code spiced with python directives, expands to legal verilog |
| **MORE++** |  **ADVANCED**          |  |                                                           |
| yosys    | synthesys rtl to glv   |  |  yosys can translate RTL (no SV though) to gatelevel. no timing. |
| openRoad | Place & Route.         |  | requires some tinkering to install and run.               |
| openSTA  | static timing.         |  | Pretty good static timing engine. Reads Liberty files for libraries |
| Klayout  | polygon layout tool    |  | can turn DEF (P&R result) into GDSII.                     |
|          |                        |  |                                                           |
|----------|------------------------|--|-----------------------------------------------|

1. .md files are text files with "MarkDown" modifiers. just like HTML or XML are.
    replaces WORD documents.
2. VCD format:  oldest format to display waves. Main advantage: regular ascii text, no license and special readers.
                disadvantage:  takes more bytes than Synopsys/Cadence/Mentor propriatry formats/
                advantage: scripts can scan and extract usefull info.
3. best to work in Linux. all design teams work on Linux.  Built-in everything. Fedora or Ubuntu. 
4. to start best install iverilog and gtkwave.  From there You can design chips/
5. Yosys can turn RTL (old style only) to GateLevel. openSTA may produce timing report. openRoad can do place and route. 
   klayout can turn P&R result (DEF file) to GDSII ready for tapeout.
6. Skywater 130 process is available as PDK files (all library views) and actually good for tapeout.

