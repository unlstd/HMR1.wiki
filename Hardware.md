# CPU Architecture
So, to make things clear and show how specific elements are connected to each other, I created this diagram:
[![hmr-Diagram.png](https://i.postimg.cc/MHxDF1rx/hmr-Diagram.png)](https://postimg.cc/Q941BK3n)
I've done my best to make it at least readable, but as you can see, I've never actually made such a diagram, so don't use it as the main architecture reference. Also, I've added the CU to the diagram, but as you can see, it's not actually connected to anything. That's because I didn't draw the control lines here, so the CU doesn't have anything to connect to.

With that being said, let's move forward to explaining what each component does.

HMR1 consists of 13 different components (the 8 GPRs are counted as one). All of them are listed here:

* Program Counter (PC)
* Heap Pointer (HP)
* Stack Pointer (SP)
* Memory Address Register (MAR)
* Memory Controller (MC)
* Interrupt Controller (IC)
* Memory Data Register (MDR) → this one is special. Even though it's named like a buffer for data coming from ROM, this isn't the case here. Its only purpose is to hold a temporary value during the execution of one instruction, so it would make more sense to name it a Temporary Register (TR). However, the whole idea of this PC is old enough that changing the name would break most of the conventions I've established in my notes.
* Instruction Register (IR)
* Control Unit (CU)
* Control Logic (CL)
* Arithmetic Logic Unit (ALU)
* Flags Register (FR)
* General Purpose Registers (GPR) [HMR1 contains 8 of them]
* External Device Port (EXDP)

> [!IMPORTANT]
> Before you start reading the next components functionality you must know the signal convention I've established:
> Every signal is composed of three segments:
> [ComponentName][BUS][OPERATION],
> so let's say you want to put PC's data onto data bus, then you would use the signal named:
> PC_DATA_OUT, or if it's active-low than ofc #PC_DATA_OUT same goes for taking data from data bus:
> PC_DATA_IN and same goes for ADDR(short from ADDRESS) bus. 
> Kinda self explanatory isn't it?
> There are some special signals so their gonna be explained in chapters that contain them

## Program Counter
It holds the address of the next instruction that will be executed, program counter can be operated by those 5 signals:
* #RESET
* #PC_COUNT_EN
* #PC_DATA_IN
* #PC_DATA_OUT
* #PC_ADDR_OUT

In normal operation when #PC_COUNT_EN is HIGH, pc won't increment nor decrement it will stay in the same position whether clock is ticking or it's not till #PC_COUNT_EN is LOW.

#RESET sets value of pc to 0x0000 no matter of the clock and will hold that value as long as the #RESET is low.

## Heap Pointer
HP holds the address of the last pushed element. Heap pointer can be operated by those 5 signals:
* #HP_COUNT_EN
* HP_COUNT_DIR
* #HP_DATA_IN
* #HP_DATA_OUT
* #HP_ADDR_OUT

To either increment or decrement the pointer, we use #HP_COUNT_EN signal which must be LOW to count. The direction of counting is determined by the HP_COUNT_DIR signal which is U/#D. 

## Stack Pointer
SP holds the address of the last pushed on Stack element. Stack Pointer can be operated by those 5 signals:
* #SP_COUNT_EN
* SP_COUNT_DIR
* #SP_DATA_IN
* #SP_DATA_OUT
* #SP_ADDR_OUT

To either increment or decrement the pointer, we use #SP_COUNT_EN signal which must be LOW to count. The direction of counting is determined by the SP_COUNT_DIR signal which is U/#D. 