Welcome to the brunix wiki!


http://wiki.osdev.org/Memory_Map_%28x86%29


+------------------+  <- 0xFFFFFFFF (4GB)
|      32-bit      |
|  memory mapped   |
|     devices      |
|                  |
/\/\/\/\/\/\/\/\/\/\

/\/\/\/\/\/\/\/\/\/\
|                  |
|      Unused      |
|                  |
+------------------+  <- depends on amount of RAM
|                  |
|                  |
| Extended Memory  |
|                  |
|                  |
+------------------+  <- 0x00100000 (1MB)
|     BIOS ROM     |
+------------------+  <- 0x000F0000 (960KB)
|  16-bit devices, |
|  expansion ROMs  |
+------------------+  <- 0x000C0000 (768KB)
|   VGA Display    |
+------------------+  <- 0x000A0000 (640KB)
|                  |
|    Low Memory    |
|                  |
+------------------+  <- 0x00000000
Figure from https://pdos.csail.mit.edu/6.828/2014/labs/lab1


The PC starts executing in REAL MODE with CS:IP [0xf000:0xfff0] (physical address 0x000ffff0), an address corresponding to the ROM BIOS. The next thing that the PC does is jump backwards to an earlier location in the BIOS [0xf000:0xe05b].