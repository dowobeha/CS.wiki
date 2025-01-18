
# Topics

[[Schedule]]
## Getting started
### Hello world

- [[Hello world]]
	- Hello world in Swift (High priority)
	- Hello world in Python (Medium priority)
	- Hello world in C++ (Medium to low priority)
	- Hello world in Rust (Low priority)
	- Hello world in C (Low priority)
### Version control

Highest priority. Must be covered, and should be the 1st or 2nd topic. Immediately needed for all assignments.

- Version control
	- git
## Foundations of computing

(Nice to have, but not strictly required. Very low priority to include. If included, should be covered in 1-2 class periods. Definitely less than 1 week.)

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

(Nice to have, but is covered in depth in CS 301. Low priority. If covered, should be covered in 1-2 class periods, definitely less than a week.)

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

Needs to be covered, but not necessarily in significant depth. Medium priority. Probably 1-2 class periods.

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

High priority. Should be covered in significant detail. Core content that is needed for all programming assignments.

- Types
	- Enumerated types (Medium to high priority)
		- [[Boolean]]
	- Numeric types (High priority)
		- Integers
			- Unsigned integers
				- Natural numbers
				- Characters
				- Memory address
					- Pointers
					- References
			- Signed integers
		- Real numbers (high priority to cover basics of `double` as a core type)
			- Rational numbers (very low priority)
			- Fixed point representation (very low priority)
			- Floating point representation (low priority)
	- Generics and composite types
		- Optionals (Medium to high priority)
			- null
		- Containers
			- Tuples (Low to medium priority)
			- Sequential containers (High priority)
				- Lists
					- Strings
			- Associative containers (Medium to high priority)
				- Dictionaries
				- Sets
	- Callable types 
		- Functions (High priority)
		- Lambdas (Medium to low priority)

## Programming paradigms

Low priority. Is covered in depth in a 300 level class.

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

Low priority. Is covered later in a 300 level class. Most important aspect is prioritization of immutability.

- Functional programming
	- Pure functions
	- Function composition
	- Avoid use of mutable states
	- Avoid side effects

### Logical programming

Lowest priority. If covered, should be in 1-3 slides in a single presentation.

- Logical programming
	- Declare facts
	- Declare relationships
	- Uses logic and unification to deduce truth and values of statements

### Object-oriented programming

High priority. All topics here should be covered in the CS 201 - CS 202 sequence.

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

High priority.  All topics here should be covered in the CS 201 - CS 202 sequence.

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

Medium priority. Should be introduced, but does not need to be covered in much depth, as it will be covered in detail in a 400-level class.

- Basic principles of software design
	- Modularity
		- Interface
		- Implementation
	- Separation of concerns
		- Dependency injection
	- Cohesion

### Other people's code

Medium priority. Students should have some hands-on practice actually doing this.

- Interfacing with existing code
	- Interface design
	- Implementing an existing interface
	- Linking and use of existing code

### Testing and debugging

Medium. Should ideally be covered. Students should have some hands-on practice actually doing this.

- Testing and debugging
	- Debugging
		- Logging
		- Debuggers
	- Testing
		- Unit tests

