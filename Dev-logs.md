# Mar 19

## 17:00

ykw, AI brought me here, allowed me to visualised and lay out the drawing for what i want. what i have now is kinda like a litematica blueprint of what i wanna build. now i just gotta build it

i found this cool website that explains the simple register logic behind an valid-ready handshake channel. im going through this and im gonna try rebuilding the memory module to support native axi instead of needing an adapter.

https://www.itdev.co.uk/blog/pipelining-axi-buses-registered-ready-signals

<img width="1171" height="549" alt="image" src="https://github.com/user-attachments/assets/a6ae9e9c-e4a8-4b95-90d6-1f831d58226b" />

the slave side logic and the master side logic are the exact same

<img width="1393" height="439" alt="image" src="https://github.com/user-attachments/assets/d07d0b25-9ae5-46a2-9ad2-c5a60e6e46d7" />


im rebuilding the memory module rn instead of focusing on fixing the bootloader because i need a break. ive been breaking my head over this bootloader shit. lets take a breather, work on something else for a second -and probably fix the memory addressing on that.

im gonna start a new branch called memory-fix, where i add native axi memory (something i built myself), i fix the memory mapping issue, etc etc. ill hopefully also rebuild the firmware system and the signature system.

# Mar 18

## 17:00
i made all the file changes. now i need to fix this memory issue. this will be the bane of my existence. basically, the bootloader finishes it's program, the cpu jumps to 0x00002000 instead of 0x00000800 where the program is stored. i need to think. i need to sit and map out where this program should live and what the CPU should do. i have every knob now, i just need to map it out and turn them into the right place

## 18:00
it works. but i dont understand how it works. this is the worst case

my question is simple.

## 04:50

i noticed a huge idocracy in the memory mapping.it is all over the place. the SRAM module was actualy 512kB and i never realised. 

```
0x00000000 - 0x00001FFF   Boot ROM   (8K,   read-only)
0x00002000 - 0x00021FFF   SRAM       (128K, read/write)
0x00022000 - 0x0FFFFFFF   (unmapped, reserved for future expansion)

0xFF000000 - 0xFF00000B   UART       (12 bytes, 3 registers)
0xFF010000 - 0xFF010007   GPIO       (8 bytes,  2 registers)
0xFF020000 - 0xFF02000F   SPI        (16 bytes, room for a few registers)
```

and i also looked discussed a bit on the bootloader: https://claude.ai/share/6c9ca13c-6482-49b2-81e2-2d63b3bb9d30

```
Boot ROM  (small read-only AXI slave, baked into bitstream/netlist)
Flash     (W25Q32, connected via your simplespi peripheral)
SRAM      (flat, whole thing, for application use)
```

this will be the list of changes ill need to make:

**RTL**

1. `simplerom.sv` — new, read-only, points to `firmware/bootloader/hex/program.hex`
2. `axi_interconnect` — 4th slave port, origin `0x00000000`, length `8K`
3. `top.sv` — wire up 4th slave
4. `simplemem.sv` — fix `MEM_BYTES` to `131072`, update comment, origin `0x00002000`

**Firmware/Build**

5. `linker.ld` — RAM origin `0x00002000` length `128K` (no ROM section, that's the bootloader's own linker)
6. `makefile` — update all src paths to `software/src/`, outputs to `software/build/` and `software/hex/`, add `make bootloader` target compiling `bootloader/src/main.c` into `bootloader/hex/program.hex`
7. `axi_mux.sv` — UART `0xFF000000`, GPIO `0xFF010000`, SPI `0xFF020000`

**Docs**

8. `README.md` — memory map update

**File moves**

- `build/` → `software/build/`
- `hex/` → `software/hex/`
- `src/` → `software/src/`
- `bootloader/start.S` → `software/src/start.S`
- `bootloader/custom_ops.S` → `software/src/custom_ops.S`

and the firmware folder structure:

```
firmware/
  software/
    build/
    hex/
    src/
      lib/
      signatures.h
      smoke_test.c
      unit_test_instr.c
      start.S
      custom_ops.S
  bootloader/
    build/
    hex/
    src/
      main.c
  linker.ld
  makefile
```

so many things to do before adding one stupid SPI module. this was such a huge thing -flashing the chip, and this just never occured to me



## 04:20

i made a list of things to be done earlier. i completed one, but i wanted to add one more thing

- implement CPU interrupts
- add the SPI module for flash memory
- write bootloader to load programs from flash
- make GPIO bit addressable 
- ~unit test all instructions in core~
- unit test all peripherals 
- unit test gate level simulation for core
- unit test gate level simulation for peripherals

---

# Mar 17

## 13:00

i realised that we didnt need to seperate RAM and ROM regions in SRAM. that's the job of the linker. the SRAM doesnt know any RAM ROM bs. i removed that logic, now the SRAM is just one simple clean block. truly simplemem.

---

# Mar 16

## 15:00
i replaced all the files to their original form. now there are 11 signatures, and all 72/76 verified -the remaining 4 are not verified because they require a trap handler implementation, which is out of scope right now and also has a little bit of a confusing custom implementation on picorv32

i am gonna work on the SPI flash moving forward

## 13:40

ive been at this for hours now. i think this whole trap thing is a VERY deep rabbit hole. it's an entire system that we're trying to implement, and the more we fix, the more issues pop up. all this for 4 instructions that wont even be used when we run only bare metal code. there are like a hundred other limitations the SoC has when it comes to runnning even a RTOS, let alone a real OS. making trap instructions work is not gonna fix it. im stopping this. the SoC does not support trap instructions -WHEN i need them, ill learn my needs and i'll update the SoC accordinly.

<img width="768" height="703" alt="image" src="https://github.com/user-attachments/assets/717bb5c4-b723-4f06-ba96-aff7927e72c0" />

i do want some interrupt capabilities on this SoC. so i will add it back later, as it's own piece of work

## 00:40
implemented a trap handler to use ECALL and EBREAK instructions. it's been updated in the [firmware README](https://github.com/anbu-05/Tetrel-RISCV/tree/unit-tests/SoC/firmware)

all C type instructions are working now. turns out 4 C type instructions were for floating point. so the total ISA is 81 - 4 = 77 instructions. facing some issues with trap handling instructions.

> PicoRV32's IRQ system is not standard RISC-V trap handling. 

so yeah, that's another around 4 instructions. so we're at 73/77 instructions working

---

# Mar 13

created unit tests. you check it out and read about it in: https://github.com/anbu-05/Tetrel-RISCV/tree/main/SoC/firmware

this unit test covers 53 out of the 81 instructions. there are a few instructions which need changes in the SoC. will make those and test it

---

# Mar 12

i finally had a discussion with the professors about the core -and this time we actually went through the core properly, i explained to them every individual component and why ive made it. and this is the list of things we decided was yet to be done:

to be done before verification:

- add the SPI module for flash memory
- make GPIO bit addressable 
- unit test all instructions in core
- unit test all peripherals 
- unit test gate level simulation for core
- write bootloader to load programs from flash
- unit test gate level simulation for peripherals

---

# Mar 9

big time screw up. I completely forgot about the bootloader. Without a bootloader, we can't put this SoC on an IC and tape it out. and it doesnt seem like a bootloader is going to be too simple. but it'll take 1 night at most. i can get this done

also right now if i am gonna change the SRAM size, it would interfere with memory mapped peripherals. ill need to do something about that. maybe put them at the end of the 32bit limit

> here's a summary of my research:

Realised the SoC is missing a bootloader, which is required for any real tape-out.
What a bootloader actually is
Just firmware that runs first. The CPU resets to 0x00000000 (ROM), where a small permanent bootloader lives. It checks a dedicated GPIO recovery pin — either accepts new firmware over UART and writes it to SPI flash, or copies existing firmware from SPI flash into RAM and jumps to it. Not special hardware, just code that runs before your app.
Boot storage model
App firmware lives in external SPI flash (survives power off, updatable). RAM is execution space only. A new simplespi peripheral is needed to talk to the flash chip — same AXI slave pattern as simpleuart and simplegpio. UART does double duty: debug output and recovery firmware upload.
Peripheral list after this decision:

simplemem — ROM (bootloader) + RAM (execution)
simpleuart — debug output + recovery upload
simplegpio — recovery mode pin
simplespi — new, talks to external SPI flash chip

Also noted: current SRAM size is hardcoded in a way that conflicts with memory-mapped peripherals if resized. Peripheral base addresses need to be moved to fixed high addresses, decoupled from SRAM size.

<img width="930" height="745" alt="image" src="https://github.com/user-attachments/assets/96f0b62f-1dbb-480f-bf4b-f81b828ffc72" />


i should probably also make a few signatures built into the firmwar -like signatures that say the program is complete, signatures that say the main function executed, signatures that say the program hung -if im bringing up interrupts or some other stuff, signatures that have a count of the interrupts called. stuff like that

---

# Mar 7

I want to modify and basically refine the project so that it's more straightforward to run and test

how i went about this: i basically used claude to make all the modifications to the code in bulk -but then as will all AI, shit dont work, you gotta spend the same amount of time you wouldve spent implementing the features

but that was my plan all along. now im gonna use this large change that doesnt work together as a reference (in standardized-tests), and work on the individual features one by one. this allows me to rebuild all the features by myself, making them my way as i make it, but then also keeps me in check, makes sure i dont get distracted and forget what im gonna implement

this is the list of changes:

1. Redesign the signature slot convention — top two slots reserved for test ID and done, rest are free for results
2. Update the TB to print the test name and timestamp when a test starts, and auto-finish when done
3. Add a sim progress ticker to the TB
4. Expose GPIO input pins so the TB can drive them
5. Add per-test stimulus blocks in the TB for UART RX and GPIO input
6. Write 4 new test programs — CPU edge cases, memory read/write, UART receive, GPIO input
7. Overhaul the build system — one command per test, auto-patches the sim and RTL files, headless by default with a GUI flag

---

# Mar 6
a makefile for compiling C code to this assembly has been made. it makes sense also.
there's a simple GPIO module as well now. the core is closer complete than ever before

IT IS DONE.

i have made it. this is now a working SoC. it has all the features, refer to the readme for it. but like this has all the features that i set out to make PLUS it's also experimental. i think this is it

now i will fork this repo and add ReRAM and IMC to it

---
# Mar 5
i stopped trying to get Xcelium working. there's a hackathon closing up for which i need this CPU ready. and today is the last day i have to prep for the hackathon. the hack is tomorrow morning 8am - i will not be sleeping for the next 2-3 days.

i finally made a really elegant axi adapter for the simplemem module -based on the master module. i am this close to completing the move to a different axi bus, finishing the interconnect, and starting work on the custom ISA. speaking of which i have no clue how im gonna do that.

here's a list of things i have to do from now
- finish an axi adapter for the uart module //
- add memory mapped IO //
- figure out how to compile C programs to riscv hex //
- research
    - look into ReRAM, and //
    - look into what sorts of ISA extensions you can make to utilise ReRAM //
    - can you edit the ISA extensions into the picorv32 core, or do you need to go back to the custom rv32e core -which makes more sense for the hackathon, which makes more sense long term
- create a behavioural model of ReRAM //
- depending on the previous choice
    - make the edits to picorv32
    - or add the custom core to this project and make the edits on that
- write a benchmark program of multiplying matrices
- run it in both the cores -one with ISA extensions, one without, and display results 

maybe using AI is okay if you know how to use it, im not the smartest guy, i cant think of these handshake logics -especially in the limited time i have
i got the uart module working. i got the simpler adapter for it working as well. im gonna merge the branch into main

---
# Mar 3
i fixed the issue with the top module not showing in xrun by adding -top option in my xrun_options.rtl file. it still hasnt run, but ive learnt how to read .err files, and im slowly fixing my errors using claude. there were a lot of things that questa allowed me to do that xcelium seems to be strict about  

---

# Mar 2
looking more into axi interconnects, and look like this is a separate thing. it's not just a bunch of wires. things make so much more sense now  

---

# Mar 1
i successfully moved to linux, got it set up and running  

moreover i went and spoke to Dr. Sivasankaran. he told me how the AXI "bus" isnt just wires, but could be more than just wires. he told something about an interconnect of sorts. this probably explains my mux dilemma. i always wondered why the axi protocol never spoke about the mux for taking input from multiple slaves. when i looked into it, it seemed like there shouldve been a block called the axi interconnect or something  

this explained a lot of things. i dont just connect it as wires in the top block.  

that aside. i also started using cadence xcelium. but there was an issue where i didnt have the license locally, because the server doesn't have git, and I have to copy paste the code to my laptop to upload on git  

plus i also like my vscode niceties. but then i figured out how to fix this issue. there's this thing called sshfs. my laptop's ssh key is stored in vit server now, i dont have to type password to login to vit servers anymore, and the the server's folders appear as regular folders in my laptop  

i did it using claude here: https://claude.ai/share/48383d32-bc21-4b00-90ea-e5984c463da3  

i also briefly looked into verilator, about which i spoke on the claude chat, but with xcelium working flawlessly now, i can use that only  

---

# Feb 24
im trying to fix axi4-lite reimplementation  
in the process im finding out a lot of algorithmic issues  
i need to get a notebook and start sketching stuff out. i need to look at my rtl circuit from a different perspective to understand what im trying to create  
i need to map out this logic and look for logic loops.  

---
okay so, i dont have to reinvent the wheel. there's an axi adapter right there in picorv32. i just have to refer to it  

---

# Jan 7
the meeting got postponed to today  
anyways, ive implemented the new axi intro memory but it's not working  
im gonna write a bunch of test programs for the old core to show proof of testing now.  

---

# Jan 6
i've made a new AXI adapter. now i just need to change back to memory simple mem and test if this works flawlessly  
i have 2 hours to do the following  

- implement new axi into memory, uart  
- make GPIO module and implement axi in it  
- write a bunch of test programs to show proof of testing.  

the last part should be pretty easy using chatgpt.  

---

# Jan 5
we need to reimplement the AXI bus -a more honest version of AXI bus.  
here's what im planning to do  
currently the memory module has AXI built in  

1. seperate the AXI implementation from memory module as an adapter  
2. make two memory modules, one for RAM and the other for ROM  

since im using a single cycle CPU, there's a lot of features that i dont need to support  

![[Pasted image 20260105120646.png]]

---

→ No two read/write FSMs.  
→ The 5 channels have their own always-ff (or comb) blocks.  
→ AR R AW W B  
→ we’ll ignore this for now, since it’s not implemented in the picoRV32.  
→ There are 4 registers: Read Address, Write Address, Write Data, Read Data  
→ The 5 blocks act independently.  
→ AR Block Does the valid-ready handshake and puts data in the read address register.  
→ R Block Does the valid-ready handshake & puts mem[read addr register] on read data register.  
→ AW Block Does valid-ready HS & stores write address in write addr register  
→ W Block Does VP-HS & puts write data in mem[write addr register]  
→ B Block (NOT final) probably monitors W & AW blocks (probably using flags) & does its VR-HS  