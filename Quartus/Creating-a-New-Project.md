Note: **Make sure you have already set up your 240 paths.**

## Why use Quartus?
Modern digital designs are specified in a hardware description language such as
SystemVerilog. In order to ensure the description is correct, simulation
software is used to see how the design reacts to different test inputs. After
assuring oneself that the design is correct, the engineer will synthesize the
SystemVerilog and configure an FPGA (alternatively, the synthesized design can
be used to create layout for an ASIC). For the purposes of 18-240, this design
&rarr; test &rarr; synthesize &rarr; configure cycle is performed using software
tools provided by the FPGA manufacturer, Altera. The Quartus II software is an
integrated design environment where you can edit your SystemVerilog, synthesize
it, and configure the FPGA. Simulation is done with a different software tool,
VCS.

## Creating a new Quartus project
Before creating a new project, it is *highly recommended* that you create a new
folder inside of your working directory. The reason is Quartus creates a bunch
of files, and **if you create multiple Quartus projects in the same folder, bad
things happen**.

Execute Quartus
```bash
quartus &
```
A splash screen should appear

![Quartus splash screen](/img/quartus_start.png)

1. Click "Create New Project." A project is a collection of all files,
   databases, and information about your design.
2. On Directory, Name, Top-Level Entity [page 1 of 5], do the following:
   * Set the working directory to the folder you want your project to reside in
   * Name the project something reasonable
   * Name the Top-Level Entity *exactly* the same as your top module. The
     Top-Level Entity is the name of the module that is at the top-level of your
     design. Beware that this name must match the name of your SystemVerilog
     module exactly; **case matters**.
   * Click Next
3. On Add Files [page 2 of 5], do the following:
   * Click the ellipsis "..." and select all relevant .sv files.
   * Click Open
   * Click Add
4. On Family & Device Settings [page 3 of 5], do the following:
   * Under the Device Family section, change the Family to Cyclone IV E
   * Under the "Show in 'Available devices'" list section, type **EP4CE115F29C7**
     into the Name filter. This device name is super important (i.e. your design
     won't do anything if you get it wrong), so I suggest writing it down
     somewhere.
   * Click the **EP4CE115F29C7** device under the Available devices section to
     select it.
   * Click Next
5. On EDA Tool Settings [page 4 of 5] and Summary [page 5 of 5], do the
following:
   * Don't make any changes here
   * Click Next
   * Click Finish
