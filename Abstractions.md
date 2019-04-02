# 10 Possible Abstractions:

* Inheritance
  * Classes acquire the properties of their super classes
  * Creates an easily understood hierarchy structure

* Delegation
  * Object Oriented specific design pattern achieving similar goals to inheritance
  * Objects execute requests through delegating to internal objects that already have the ability to handle the problem

* Polymorphism
  * Different types of polymorphism but all relate to the same principle
  * Different types can use a single interface or be represented by a single symbol
  * Often used with abstract classes

* Pipeline (Pipe and Filter)
  * Larger problem is decomposed using functional abstractions. Functions take input and produce output. 
  * No shared state between functions
  * The larger problem is solved by composing functions one after another, which when solving a single larger problem, are always succeeded by other functions in the same order.

* State Machines
  * Separate Logic from the Program
  * Uses States and Transitions inside a Machine 
  * Useful for describing high level logic 

* Compartmental Models 
  * Also separates logic from the program
  * Unlike State Machines, used for continuous variables instead of discrete variables
  * Uses STOCKs, FLOWs, and AUXs as part of a model

* Go Forth
  * Existence of a data stack. All operations are done over data on the stack.
  * Existence of a heap for storing data thats needed later. Heap data can be associated with names. Heap data used in operations must first move to stack.
  * Abstraction in the form of "procedures" which may be called something else entirely *** ( I dont know what this part means )

* Tantrum
  * Every single procedure and function checks the validity of its arguments and refuses to continue when the arguments are unreasonable.
  * All code blocks check for all possible errors, possibly log context-specific messages when errors occur, and pass the errors up the function call chain.

* Quarantine
  * Core program functions have no side effects of any kind, including IO. 
  * All IO actions must be contained in computation sequences that are clearly separated from the pure functions.
  * All sequences that have IO must be called from the main program

* Map Reduction
  * Input data is divided into blocks
  * A map function applies a given worker function to each block of data
  * A reduce function takes the results and combines them into a coherent output. 