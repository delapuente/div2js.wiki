Translating a DIV2 program is done by passing the source code through a pipeline with the following steps:
  1. **Importing**: original DOS programs are re-encoded to JavaScript string format.
  2. **Compiling**: the ultimate goal is to translate imported source code into JavaScript text. 
    1. **Parsing**: the source text is parsed into a DIV2 AST.
    2. **Translating**: the DIV2 AST is translated into a JavaScript AST. This AST represents a list of JavaScript functions for the program and processes in addition to some extra code for initialization.
    3. **Process Map (PMAP) generation**: the AST is post-processed to become a map formed by the initialization code, the point of entry and the processes.
    4. **Wrapping**: PMAP is put inside a function expression as the return argument to make use of some tools and proxies inside this convenient environment without need of passing these APIs to each function.
    5. **Generation**: the AST is converted to JavaScript code.
  3. **Loading**: the object JavaScript is evaluated into a JavaScript `Program` instance to control the execution of the program:
    1. **Obtaining PMAP**: the object JavaScript is evaluated and executed (injecting the proper dependencies) so this results in a PMAP object (the actual object, not the AST representation like before).
    2. **Runtime instantiation**: this PMAP is used to instantiate the runtime and set the initial state.
  4. **Running**: the `Program` instance exposes an API to control the execution. Starting the execution is achieved by calling `run()`.