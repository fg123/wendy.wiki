WendyVM runs on a stack based operation system, backed by the Wendy Memory Model. The VM keeps track of two memory registers, a data register, and a base address (used for imported files). 

WendyVM's bytecode stream begins with a header before the first bytecode instruction. The header is the null terminated string: `WendyVM Bytecode`.

     =============================================================================
     WendyVM Bytecode (17 bytes, null terminated)
     =============================================================================

A list of bytecode instructions can be found at [codegen.h](https://github.com/fg123/wendy/blob/master/headers/codegen.h#L11).
Memory register is referenced by `$MR`.
Data register is referenced by `$DR`.

     =============================================================================
     DATA TYPE     | DATA (BYTE[s] USED)
     =============================================================================
     [token]       | t_type(1) t_data.number(8)          [if numeric type]
                   | t_type(1) t_data.string(strlen + 1) [any other type]
     [optoken]     | same as [token]
     [string]      | null terminated string
     [size]        | uint8_t(1)
     [address]     | uint32_t(4)
     [number]      | uint8_t(1)
     [int32]       | uint32_t(4)
     =============================================================================
     BYTE | OPCODE | PARAMETER | STACK CHANGE
       `- EXPLANATION
     =============================================================================
     0x00 | PUSH   | [token]   | (...) -> (...) [token]
     0x01 | POP    |           | (...) [token] -> (...)
     0x02 | BIN    | [optoken] | (...) (a) (b) -> (...) (a OP b)
     0x03 | UNA    | [optoken] | (...) (a) -> (...) (OP a)
     0x04 | CALL   |           | (...) [address] -> (...)
       `- moves the instruction pointer to the given address with new callstack
     0x05 | RET    |           | 
       `- moves instruction pointer back to caller
     0x06 | BIND   | [string]  | 
       `- binds the identifier to the $MR
     0x07 | REQ    | [size]    | 
       `- requests memory and stores pointer in $MR
     0x08 | WHERE  | [string]  | 
       `- get memory location of the identifier and stores in $MR
     0x09 | OUT    |           | (...) [token] -> (...)
       `- pops and prints token at top of stack
     0x0A | OUTL   |           | (...) [token] -> (...)
       `- prints token out without a newline
     0x0B | IN     |           | 
       `- promps user input, then saves userinput into token at $MR
     0x0C | PLIST  | [size]    | (...) (a1) ... (an) -> (...) [list_token]
       `- pops the top [size] elements into memory location $MR
     0x0E | READ   |           | (...) -> (...) (a)
       `- pulls token from $MR to stack
     0x0F | WRITE  |           | (...) (a) -> (...)
       `- writes top of stack to $MR
     0x10 | JMP    | [address] | 
       `- jumps to the given address in bytecode
     0x11 | JIF    | [address] | 
       `- if top of stack is false, jumps to address
     0x12 | FRM    |           |
       `- creates a local variable stack frame
     0x13 | END    |           | 
       `- pops a local variable stack frame
     0x14 | LJMP   | [address] | given loop index var name, performs check if 
                     [string]  |   loop is done, if it is jump to the address
     0x15 | LBIND  | [string]  | first is userindexvar, second is loop index var
                     [string]  |
     0x16 | INC    |           | increments value at memory register
     0x17 | DEC    |           | decrements value at memory register
     0x18 | NTHPTR |           | list at mem register, and a number index 
                                   off top of the stack and puts an address in the
                                   memory register
     0x19 | MEMPTR |           | struct/structinstance at mem_register and a 
                                   member id at top of stack and puts an address 
                                   in the memory register
     0x1A | ASSERT | [toktype] | verifies that the type at the memory register is
                     [string]  |   what it should be, prints error if not
     0x1B | MPTR   |           | sets memory_register to number of the item at
                                   memory_register
     0x1C | DIN    |           | moves data from element in top of the stack to
                                   data register
     0x1D | DOUT   |           | moves data from data register to top of the 
                                   stack
     0x1E | CLOSUR |           | binds a closure, pushes a closure to the top of
                                   the stack.
     0x1F | RBIN   |           | reverse binary operator, b OP a
     0x20 | RBW    | [string]  | REQ-BIND-WRITE, requests 1, binds string 
     0x21 | CHTYPE | [toktype] | changes the type of the top of the stack
     0x22 | HALT   |           | halt instruction, end program
     0x23 | SRC    | [int32]   | store the src line number
     0x24 | BADR   | [int32]   | change the base address by the value given

1. **`push [TOKEN]`**
    
    Pushes the token to the top of the stack.

2. **`pop`**
    
    Removes the top-most token from the stack.

3. **`bin [OPTOKEN]`**
    
    Pops the top two tokens, top-most being `b` and second top-most being `a`, and pushes the result of 
    the binary operation `a OP b` to the stack.

4. **`una [OPTOKEN]`**

    Pops the top token and pushes the result of the unary operation `OP a` to the stack.

5. **`call`**

    Pops the top token (expected to be a FUNCTION token), shifts the instruction pointer to the address pointed to by the FUNCTION token, 
    and creates a new call stack frame, saving the address of the next instruction in the stack frame.

6. **`ret`**

    Moves the instruction pointer to the last saved return address from `call` and removes the top-most call stack frame.

7. **`bind [STRING]`**

    Adds an entry in the current call stack frame, associating the string given to the memory address in the memory address register.

8. **`req [NUMBER]`**

    Requests NUMBER blocks of memory, and stores the address to the first block in the memory address register.

9. **`where [STRING]`**

    Opposite of `bind`, looks up the given string in the current stack frame, as well as the global (main) stack frame, and stores the
    address bound to the identifier in the memory register.

10. **`out`**

    Pops the top most token and prints it's contents to the screen.

11. **`outl`**

    Pops the top most token and prints it's contents to the screen without appending a `newline` character.

12. **`in`**

    Prompts for user input, then stores the inputted value in the memory at memory address in `$MR`.

13. **`plist [NUMBER]`**

    Pops the top n elements of the stack `i1, i2, ..., in` where `i1` is the top of the stack, and stores it in locations `$MR - n - 1, ..., $MR`. 
    Pushes a new LIST token to the top of the stack, where its data references $MR. 

14. **`read`**

    Takes the token at memory address `$MR` and pushes it to the top of the stack.

15. **`write`**

    Pops the top most token and moves it to the memory address `$MR`.

16. **`jmp [ADDRESS]`**

    Sets the instruction pointer to the given address. 

17. **`jif [ADDRESS]`**

    Pops the top most token. If the token is `false`, sets the instruction pointer to the given address.

18. **`frm`**

    Creates a local scope by pushing a new, local stack frame. This stack frame will pop with the function frame if
    returned, but will otherwise behave the same as a regular stack frame.

19. **`end`**

    Ends a local scope by popping a local stack frame.

20. **`ljmp [ADDRESS] [STRING]`**

    Given the identifier of the internal loop counter, jump to the given address if the internal loop counter has completed the loop.

21. **`lbind [STRING] [STRING]`**

    Given the first identifier (the user defined variable) and the second identifier (the internal loop counter), sets the user defined 
    variable to the corresponding item in the collection as referenced by the internal loop counter.

22. **`inc`**

    Takes the Number token at `$MR` and adds 1 to it.

23. **`dec`**

    Takes the Number token at `$MR` and subtracts 1 from it.

24. **`nthptr`**

    Given a List reference at `$MR`, pops a Number token `n` from the top of the stack, finds the address of the nth element of the List, then
    stores that address in `$MR`.

25. **`memptr`**

    Given a Struct/Struct Instance reference at `$MR` `struct`, pops a Identifier token `member` from the top of the stack, finds the address of the value of
    `struct.member` and stores that address in `$MR`.

26. **`assert [TOKTYPE] [STRING]`**

    Prints the given string as an error message if the token at `$MR` does not match the type of the given token type.

27. **`mptr`**

    Given a token `t` at `$MR`, takes the number value of `t` and stores it to `$MR`.

28. **`din`**

    Stores the data of the element on the top of the stack into `$DR`.

29. **`dout`**

    Replaces the data of the element on the top of the stack with the data in `$DR`.

30. **`closur`**

    Creates a closure frame, saves it in the closure stack, then pushes a `CLOSURE` token to the top of the stack.

31. **`rbin [OPTOKEN]`** 

    Same thing as `bin`, except performs the operation `b OP a` instead of `a OP b`

32. **`rbw [STRING]`**

    Requests 1 block of memory, binds the identifier given to that address space, then writes the data at the top of the stack into the
    requested memory location. Same as:
    ```
    req 1
    bind [STRING]
    write
    ```

33. **`chtype [TOKTYPE]`**

    Takes the top element of the stack, and changes the token type.

34. **`halt`**

    Ends the program.

35. **`src [NUMBER]`**

    Sets the source line counter so that error messages displayed will show the correct source line.

36. **`badr [ADDRESS]`**

    Sets the base address for any jump instructions.
