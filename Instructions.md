In order to program the rocket you have to use low level instructions. Each instruction has a list of arguments that it requires to run. These arguments are broken into 2 types: gettable and settable. Literals are gettable, Memory types are gettable and settable, and Registers are either gettable, settable, or both depending of which register it is.
### Math
    add [gettable] [gettable] [settable] (adds arg0 and arg1 and puts the result in arg2)
    sub [gettable] [gettable] [settable] (subtracts arg0 and arg1 and puts the result in arg2)
    mul [gettable] [gettable] [settable] (multiplies arg0 and arg1 and puts the result in arg2)
    div [gettable] [gettable] [settable] (divides arg0 by arg1 and puts the result in arg2)
    mod [gettable] [gettable] [settable] (sets arg2 to the modulo of arg1 by arg2)
    pow [gettable] [gettable] [settable] (raises arg0 to the power of arg1 and puts the result in arg2)
### Flow control
    jmp [gettable] (jumps to the arg0 zero-indexed line)
    jlt [gettable] [gettable] [gettable] (jumps to the arg0 zero-indexed line if arg0 is less than arg1)
    jgt [gettable] [gettable] [gettable] (jumps to the arg0 zero-indexed line if arg0 is greater than arg1)
    jeq [gettable] [gettable] [gettable] (jumps to the arg0 zero-indexed line if arg0 is equal to arg1)
### Misc
    wait [gettable] (waits for the specified time) NEEDED TO NOT CRASH PROGRAM
    set [settable] [gettable] (sets arg0 to the value of arg1)
    out [gettable] (print the value of arg0 to the console)
    hlt (stops the script)