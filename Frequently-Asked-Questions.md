- Is this really a decomp?
  - It _will_ be. Something can't start from nothing, and in this case, the decompilation of Sonic the Fighters is starting with the disassembly of the game. From there, various assembly code routines will be translated to C code. Of course, there will be some routines which can not match in C but most, if not all, the remaining assembly routines will be related to the Intel 80960 (the arcade board's CPU) architecture and will not affect porting engine or asset code.

- How can I help? I don't know how to program!
  - Typos and formatting may be common in this repo. This is the nature of working on something this large over so much time. Things will get overlooked and the formatting of one file may not be the same as another file. This repo is going to aim for consistency in it's structure which you will soon be able to find under the Formatting section of this wiki.

- I know how to program, how can I help?
  - Build yourself a copy of [Ghidra Staging](https://github.com/jobermayr/ghidra-staging/tree/master) with patches [1349](https://github.com/jobermayr/ghidra-staging/blob/master/1349-COFF-i960.patch), [1347](https://github.com/jobermayr/ghidra-staging/blob/master/1437-Add-instructionEndian-to-generated-.ldefs-files.patch), and [1452](https://github.com/jobermayr/ghidra-staging/blob/master/1452-Intel-80960.patch). This will allow you to import Intel's i960 architecture executables into Ghidra. After adding `rom_code1.bin` to a new project, use the old [Sonic the Fighters disassembly](https://github.com/biggestsonicfan/stfdisasm) as a map for the ROM's layout and find a function you would like to start converting. For more information on how to match assembly functions to C code, the wiki will have an instructional page soon.

- How do I build the source to a working ROM set?
  - There will be a "Building" wiki page soon.