WendyVM runs on a stack based operation system, backed by the Wendy Memory Model. The VM keeps track of two memory registers, a data register, and a base address (used for imported files). 

WendyVM's bytecode stream begins with a header before the first bytecode instruction. The header is the null terminated string: `WendyVM Bytecode`.

     =============================================================================
     WendyVM Bytecode (17 bytes, null terminated)
     =============================================================================

A list of bytecode instructions can be found at [codegen.h](https://github.com/fg123/wendy/blob/master/headers/codegen.h#L11).
Memory register is referenced by `$MR`.
Data register is referenced by `$DR`.

More information regarding the data model and memory model can be found in the Memory Model wiki page.
 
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

    Pops the top token (expected to be a `FUNCTION` token), shifts the instruction pointer to the address pointed to by the `FUNCTION` token, 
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

36. **`native [NUMBER] [STRING]`**

    Binds to the native function given.

37. **`import [STRING]`**

    Tags the bytecode with what libraries were imported. If another file imports this bytecode, it will also know which ones were imported. 