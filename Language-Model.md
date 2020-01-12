## Language design

FMlang is a 3DOF programming language that only once imposes the direction of code execution.

Program code should be written in multiple "pages" (although it is not necessary). An instruction pointer starts at page 0 on x = 0 y = 0 , the first command on the page that is declared as the start page, from there it moves from left to right by incrementing x by one until it reaches a stop command or a command that changes the direction of movement of the instruction pointer. The instruction pointer executes any command that it points to. 

  



The language consists of :
- 6 commands for changing the direction of code execution
- 7 commands for changing memory pointers (A & B)
- 5 commands for controlling the flow of a program
- 6 commands for I/O
- 10 commands for changing the value of memory
- 3 _other_ commands (halting execution and no operation)


## Memory

Program's memory consists of an "infinite" list in which every element is set to 0, the values of the list are accessed through two pointers, A and B. At the start of the program A and B point to the middle of the list, to the same element of the list.  

![slk](https://raw.githubusercontent.com/luciantin/Racket_Lang/master/slike/mem1.png)

## Flow control

- Direction of the instruction pointer is controlled with 6 commands, the instruction has 

- To change the flow of a program without changing the execution direction a check command is used, all check commands won't execute the next command if the check is false and will continue with execution in the execution direction the instruction pointer was set to. If the check command is true then it won't skip the next command. 

[[https://raw.githubusercontent.com/luciantin/Racket_Lang/master/slike/Tut1-wiki-slk/Png-out/1out.gif]]


- End of the loop  
- (some commands are skipped and the program stops when it arrives on the STO command)

[[https://raw.githubusercontent.com/luciantin/Racket_Lang/master/slike/Tut1-wiki-slk/Png-out/2out.gif]]














When in the future [Elon Musk](https://youtu.be/lA77zsJ31nA?t=69) implant's electrodes in every persons brain the normal way of writing programs will have to change. 