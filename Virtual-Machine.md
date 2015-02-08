Specifications for the Cuilien VM.


## Type definitions

|Type              | Size   |
|------------------|--------|
|WORD, LONG, INT   | 32 bit |
|SHORT             | 16 bit |
|BYTE              |  8 bit |
|NIBBLE            |  4 bit |


## Instruction layout

Each instruction has the following components, whether it uses it or not:

`[16 bit operation] [8 bit operand#1 flags] [8 bit operand#2 flags] [32 bit operand#1] [32 bit operand#2]`

Thus, every instruction has a size of 96 bits (12 bytes).

The flag field contains the following bits:

| Bit   | Meaning     |
|:-----:|-------------|
| 3     | register    |
| 2     | dereference |
| 1 & 0 | size<br>**11**: word<br>**01**: short<br>**00**: byte |

Note that the size field can be interpreted as `size_in_bytes - 1`.

The size of an operand determines how many bytes are written to and/or read from them. For instance, in the instruction `MOV byte [0x12345678], 0xDEADBEEF` the two operands have the sizes WORD and BYTE, respectively. This means that while 4 bytes are read from the source operand, only one is written to the destination. Note that if you write a short or a byte to a register, the remaining part of the register will be cleared. This is because the registers use the host's native byte order and thus little-endianness cannot be ensured, breaking portability.


## Registers

The VM has 4 word-sized (32 bit) primary registers: **A**, **B**, **C** and **D**.
It also has three special word-sized registers: **IP** (instruction pointer), **SP** (stack pointer) and **FLAGS**.


## Memory

Every memory object consists of 2³² bytes of potential virtual memory. However, no memory is actually allocated on the host machine until its page is accessed. A page is a continuous block of 1024 bytes, with which is associated 3 permission bits: **read**, **write**, and **execute**. The execution bit requires the read bit to be effective.

When a process accesses (reads or writes) a memory address, the memory unit translates the virtual address to a "physical" one (of course, the "physical" address is also virtual on the host machine, in most cases) by calculating the page index (`(addr & ~(page-size - 1)) >> log2(page_size)`) and then finding the page information about that page in the page table. The page table contains entries for all the mapped pages - that is permission bits and physical address.

If the addressed page is already mapped, the memory unit proceeds by validating permissions by comparing the page's permission bits to the permissions required by the operation (reading, writing, or reading+executing).

If the addressed page is *not* mapped, the the memory unit's pagefault routine is called, which attempts to allocate a new page. As long as the host system has enough free memory and the operation doesn't mean exceeding the set memory limit, this operation shall be successful. Pages allocated by the pagefault routine always have all 3 permission bits set.

This address translation currently has to be done for each byte accessed, in order to allow reading values across page boundaries. Caching and the use of a hash table as page table could help to mitigate the performance hit caused by this, but neither are currently in use.

The memory is layed out as little endian.


## Instructions

 OpCode | Mnemonic | Description
:------:|----------|-------------
  0000  | **NOP**  | Does nothing
  0001  | **HALT** | Kills the process
  0002  | **INT**  | Interrupt call
  0003  | **MOV**  | Moves memory from one address/register to another
  0004  | **JMP**  | Jumps to address
  0005  | **ERR**  | Populates the operand with the most recent error code
  0006  | **INC**  | Increments value by 1
  0007  | **DEC**  | Decrements value by 1
  000A  | **ADD**  | Adds operand#2 to operand#1, storing the result in operand#1
  000B  | **SUB**  | Subtracts operand#2 from operand#1, storing the result in operand#1
  000C  | **MUL**  | Multiplies operand#1 with operand#2, storing the result in operand#1
  000D  | **DIV**  | Subtracts operand#2 from operand#1, storing the result in operand#1 and the remainder in register A
  0010  | **SHOW** | Prints the value for debugging
  0020  | **CMP**  | Compares two values and sets flags accordingly
  0021  | **SCMP** | Compares two values and sets flags accordingly (signed)
  0022  | **TEST** | Tests a value and sets flags accordingly
  0023  | **STEST**| Tests a value and sets flags accordingly (signed)
  0024  | **JZ**   | Jumps to address if zero flag is set
  0025  | **JNZ**  | Jumps to address if zero flag is not set
  0026  | **JEQ**  | Jumps to address if equality flag is set
  0027  | **JNEQ** | Jumps to address if equality flag is not set
  0028  | **JGT**  | Jumps to address if greater-than flag is set
  0029  | **JNGT** | Jumps to address if greater-than flag is not set
  002A  | **JLT**  | Jumps to address if less-than flag is set
  002B  | **JNLT** | Jumps to address if less-than flag is not set
  002C  | **JER**  | Jumps to address if error flag is set
  002D  | **JNER** | Jumps to address if error flag is not set
