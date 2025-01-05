
# Topics

## Hello world

- [[Hello world]]
	- Hello world in Python
	- Hello world in Swift
	- Hello world in Rust
	- Hello world in C
	- Hello world in C++


## Foundations of computing

- Foundations of computing
	- What is a computer?
		- something that computes (aka calculates)
		- History
			- Babbage & Lovelace
			- big iron
			- personal computers
			- mobile computing
	- Models of computing
		- Instructions and data stored separately
			- Turing machine
			- Switches and plug-boards
			- Harvard architecture
		- Instructions and data stored together
			- von Neumann architecture
	- Parts of a computer
		- Processor
			- Instruction set
			- Registers
			- Mathematical processing unit
		- Storage device
		- Input mechanism
		- Output mechanism
	- Input and output
		- Output
			- Memory
			- Storage device
			- External output
				- Paper printer
				- Teletype terminal
				- Display
		- Input
			- Memory
			- Storage device
			- External input
				- Keyboard
				- Mouse
				- Touch

## Representing code

- Representing code
	- Machine code
		- Instruction set for processor
		- Represented directly in binary
	- Assembly code
		- More human-readable than machine code
			- Can be represented in human-readable text files
		- Each assembly code instruction is a pneumonic for a machine code instruction
		- Assembler: assembly --> machine code
	- Intermediate representation
		- More abstract and higher-level than assembly
		- Can be represented in human-readable text files, but usually isn't
	- Source code
		- Higher-level programming language
			- Designed to be read and written by humans
			- Much more human-readable than assembly code or intermediate representation
		- Nearly always stored as human-readable text files

### Building and running code

- Compiling code
	- Write source code
	- Compile and link code
		- preprocess source code
		- compile source code into intermediate representation
		- compile intermediate representation into assembly code
		- convert assembly code into object file
		- link object files into binary executable program
	- Load program into memory
	- Execute loaded program
- Interpreting code
	- Write source code
	- Load interpreter program into memory
	- Execute loaded interpreter
		- Read source code into memory
		- For each line of source code
			- Run that line of code


## Types

- Types
	- Enumerated types
		- [[Boolean]]
	- Numeric types 
		- Integers
			- Unsigned integers
				- Natural numbers
				- Characters
				- Memory address
					- Pointers
					- References
			- Signed integers
		- Real numbers
			- Rational numbers
			- Fixed point representation
			- Floating point representation
	- Generics and composite types
		- Optionals
			- null
		- Containers
			- Tuples
			- Sequential containers
				- Lists
					- Strings
			- Associative containers
				- Dictionaries
				- Sets
	- Callable types
		- Functions
		- Lambdas


## Programming paradigms

- Programming paradigms
	- Declarative
		- Functional
		- Logical
	- Imperative
		- Structured
			- Procedural
				- Object-oriented
					- Class-based
					- Prototype-based

### Functional programming

- Functional programming
	- Pure functions
	- Function composition
	- Avoid use of mutable states
	- Avoid side effects

### Logical programming

- Logical programming
	- Declare facts
	- Declare relationships
	- Uses logic and unification to deduce truth and values of statements

### Object-oriented programming

- Object-oriented programming
	- Encapsulation
		- Interface vs implementation
		- Data and functions
			- Levels of access
				- public
				- protected
				- private
			- Member data
			- Member functions
			- Non-member functions
		- Object life cycle
			- Constructors
			- Destructors
	- Polymorphism
		- Interfaces and protocols
		- Dispatch
		- Dependency injection
	- Sub-typing
		- Single inheritance
		- Multiple inheritance
		- Type conversion
			- Implicit
			- Explicit

## Control flow structures

- Program flow and control
	- Named identifiers
		- Scope
		- Mutability
			- Variables
			- Constants
				- Compile-time constants
		- Memory allocation and release
	- Iteration
		- Sequential commands
		- Iterative loops
			- for...in
	- Branching
		- Unconditional branching
		- Conditional branching
			- Selectional control
				- if...then...else
				- switch...case
			- Conditional loops
				- while
				- for
	- Callable units and the call stack
		- Callable units
		- Call stack
			- Unit calls
				- Parameter evaluation
				- Return from unit call
		- Error propagation and handling
		- Concurrency

## Software design and use

### Principles of software design

- Basic principles of software design
	- Modularity
		- Interface
		- Implementation
	- Separation of concerns
		- Dependency injection
	- Cohesion

### Other people's code

- Interfacing with existing code
	- Interface design
	- Implementing an existing interface
	- Linking and use of existing code

### Version control

- Version control
	- git

### Testing and debugging

- Testing and debugging
	- Debugging
		- Logging
		- Debuggers
	- Testing
		- Unit tests

