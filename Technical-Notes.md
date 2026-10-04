Embedded Systems / Firmware Domain + Coding 

Q) Basic concepts 
  - Static
    ans)
    -  When used inside a function, static local variable is stored in the data segment (not stack segment) so that it retains its value until the lifetime of the program. 
    - When used a global variable or a global function, it restrict its visibility to the source file. 
    
  - Volatile
    ans) It forces the compiler to always reload the variable from the memory, disabling register-caching for the variable. 

    3 Examples) a variable's value can change externally outside the current's code flow. 
     - Memory-Mapped peripheral registers: HW can change a register value 
     - Global variables accessed inside ISR: If there is a loop using this global variable in main function, we need this volatile to ensure the loop can see the update made by the foreground interrupt. 
     - Shared variables in multi-threaded application: 
   
  - Extern
    ans) It extends the visibility of variables and functions across multiple files. 

Q) Embedded Concepts (Youtube)
  
  - Storage Classes

  - Interrupts/

  - Memory layout of C

  - Error handling and interprocessor communications

  - Arm Architecture (Microcontroller basics)

Q) Operating System (Youtube)
  - Linux vs RTOS

  - Virtual Memory

  - Cache

  - Semaphores & Mutexes


Q) Coding 

  - Bit manipulation (Geeks for Geeks)

  - Linked List

  - String Manipulation

  - Array Manipulation

  - Stack 

  - Queue
 