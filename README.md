AQA AS & A-Level Computer Science — 7516 / 7517
Linear. Supported languages: C#, Java, Python (3), VB.Net.

Assessment Structure
AS (7516)
Paper	Content	Format	Time	Weight
Paper 1	Sections 1–4 (Programming + Theory of Computation)	On-screen exam. Short questions + write/adapt/extend programs in Electronic Answer Document. Preliminary material + skeleton program issued.	1h 45m	50%
Paper 2	Sections 5–9 (Data Representation → Networking)	Written exam. Short-answer + extended-answer	1h 30m	50%
A-level (7517)
Paper	Content	Format	Time	Marks	Weight
Paper 1	Sections 1–4 + Section 13 (Programming, Data Structures, Algorithms, Theory of Computation, Problem Solving)	On-screen exam. Short questions + write/adapt/extend programs. Preliminary material + skeleton program issued.	2h 30m	—	40%
Paper 2	Sections 5–12 (Data Representation → Functional Programming)	Written exam. Short-answer + extended-answer	2h 30m	—	40%
NEA	Computing practical project. Systematic problem-solving approach.	Coursework	—	75	20%
Assessment Objectives
AO	Description
AO1	Demonstrate knowledge and understanding of the principles and concepts of computer science, including abstraction, logic, algorithms, data representation, computer systems, communication/networking, databases, Big Data, functional programming, systematic approaches to problem solving
AO2	Apply knowledge and understanding of the principles and concepts of computer science including to analyse problems in computational terms
AO3	Design, program and evaluate computer systems that solve problems, making reasoned judgements about these and presenting conclusions
1. Fundamentals of Programming
1.1 Data Types
integer, real/float, Boolean, character, string, date/time, records, arrays
A-level adds: pointer/reference (memory addresses of objects created at runtime)
User-defined data types based on built-in types
1.2 Programming Concepts
Statement types: variable declaration, constant declaration, assignment, iteration, selection, subroutine (procedure/function)
Three combining principles: sequence, iteration/repetition, selection/choice
Definite and indefinite iteration (condition at start or end)
Nested selection and nested iteration
Meaningful identifier names
1.3 Arithmetic Operations
addition, subtraction, multiplication, real/float division, integer division (including remainders), exponentiation, rounding, truncation

1.4 Relational Operations
=, ≠, <, >, ≤, ≥

1.5 Boolean Operations
NOT, AND, OR, XOR

1.6 Constants and Variables
Differences between variable and constant
Advantages of named constants
1.7 String Handling
length, position, substring, concatenation
character → character code, character code → character
Conversions: string↔integer, string↔float, string↔date/time
1.8 Random Number Generation
1.9 Exception Handling
Concept and practical use
1.10 Subroutines
Named out-of-line block of code called by name
Advantages of subroutines
Parameters to pass data; subroutines with interfaces
Returning values to calling routine
Local variables (exist only during execution, accessible only within subroutine) — good practice
Global variables — contrast with local
1.11 A-level Only: Stack Frames
Stack frame stores: return addresses, parameters, local variables
1.12 A-level Only: Recursion
General case and base case
Mechanism for implementation
Solve simple problems using recursion
1.13 Programming Paradigms (A-level)
Procedural-oriented: structured approach, hierarchy charts, advantages
Object-oriented programming:
class, object, instantiation, encapsulation, inheritance, aggregation, composition, polymorphism, overriding
UML: composition = black diamond, aggregation = white diamond
Design principles: encapsulate what varies; favour composition over inheritance; program to interfaces not implementation
Practical: abstract/virtual/static methods, inheritance, aggregation, polymorphism, public/private/protected specifiers
Class diagrams: single inheritance, composition, aggregation, visibility specifiers (+, -, #)
2. Fundamentals of Data Structures
2.1 Core Structures
Single- and multi-dimensional arrays (1D = vector, 2D = matrix, nD indexed by n-tuple)
Fields, records, files (read/write text files and binary files)
2.2 Abstract Data Types (A-level)
queue, stack, graph, tree, hash table, dictionary, vector
Static vs dynamic structures — advantages/disadvantages of each
Creation and maintenance within: queues (linear, circular, priority), stacks, hash tables
2.3 Queues
Operations: add, remove, test empty, test full
Types: linear, circular, priority
2.4 Stacks
Operations: push, pop, peek/top, test empty, test full
2.5 Graphs (A-level)
Terminology: graph, weighted graph, vertex/node, edge/arc, undirected, directed
Representation: adjacency matrix vs adjacency list — comparison
Typical uses
2.6 Trees (A-level)
Tree = connected, undirected graph with no cycles (need not have a root)
Rooted tree: parent-child relationships, root has no parent
Binary tree: each node has at most two children. Common application: binary search tree.
2.7 Hash Tables (A-level)
Maps keys to values
Simple hashing algorithms
Collisions and rehashing
2.8 Dictionaries (A-level)
Collection of key-value pairs, value accessed via key
Applications: information retrieval (e.g. word frequency counting)
2.9 Vectors (A-level)
Representations: list, 1D array, dictionary, function mapping
Notation: n-vector over ℝ written as ℝⁿ; function mapping (↦)
All entries from same field
Operations: vector addition (translation), scalar-vector multiplication (scaling)
Convex combination: αu + βv where α, β ≥ 0 and α + β = 1
Dot/scalar product: u · v = u₁v₁ + u₂v₂ + ... + uₙvₙ
Application: finding angle between two vectors
3. Fundamentals of Algorithms (A-level)
3.1 Graph Traversal
Breadth-first search: trace, typical application = shortest path (unweighted graph)
Depth-first search: trace, typical application = navigating a maze
3.2 Tree Traversal
Pre-order: copying a tree
In-order: BST output in ascending order
Post-order: infix to RPN, postfix from expression tree, emptying a tree
3.3 Reverse Polish Notation (RPN)
Convert infix ↔ RPN
Eliminates need for brackets in sub-expressions
Suitable for stack-based evaluation
Used in interpreters (e.g. Postscript, bytecode)
3.4 Searching Algorithms
Algorithm	Time Complexity
Linear search	O(n)
Binary search	O(log n)
Binary tree search	O(log n)
3.5 Sorting Algorithms
Algorithm	Time Complexity	Notes
Bubble sort	O(n²)	Particularly inefficient
Merge sort	O(n log n)	Divide and conquer
3.6 Optimisation Algorithms
Dijkstra's shortest path algorithm: trace and understand (recall of steps not required)
4. Theory of Computation
4.1 Abstraction and Automation
Problem-solving: develop and check solutions to simple logic problems
Algorithms: sequence, assignment, selection, iteration in pseudo-code. Hand-trace. Convert pseudo-code to code. Argue correctness and efficiency.
Abstraction types:
Representational abstraction (removing unnecessary details)
Abstraction by generalisation/categorisation ("is a kind of" hierarchy)
Information hiding
Procedural abstraction (computational method)
Functional abstraction (computation method hidden)
Data abstraction (representation details hidden)
Problem abstraction/reduction (reduce to previously solved problem)
Decomposition: breaking into sub-problems
Composition: combining procedures → compound procedures; combining data objects → compound data
Automation: models into action via algorithms → code → data structures → execution
4.2 Finite State Machines
AS: FSMs without output — state transition diagrams and tables
A-level: FSMs with output (Mealy machines only) — state transition diagrams and tables
4.3 Regular Languages (A-level)
Set theory prerequisites:

Set notation, set comprehension, empty set (∅ or {})
Compact set representation (e.g. {0ⁿ1ⁿ | n ≥ 1})
Finite sets, infinite sets, countably infinite sets
Cardinality of finite set
Cartesian product
Subset (⊆), proper subset (⊂), countable set
Operations: membership (∈), union (∪), intersection (∩), difference (A\B)
Regular expressions:

Metacharacters: * (0+), + (1+), ? (0 or 1), | (alternation), () (grouping)
Regular expressions and FSMs are equivalent ways of defining a regular language
Write regex to recognise same language as given FSM and vice versa
Regular language: a language representable by a regular expression; any language a FSM will accept.

4.4 Context-Free Languages (A-level)
BNF (Backus-Naur Form) and syntax diagrams
Check syntax, formulate simple production rules
BNF can represent languages that regular expressions cannot
4.5 Classification of Algorithms (A-level)
Comparing algorithms: complexity as function of problem size; time-wise vs space-wise efficiency

Big-O prerequisites:

Functions as mappings (domain → co-domain)
Linear (y=2x), polynomial (y=2x²), exponential (y=2ˣ), logarithmic (y=log₁₀x)
Permutations: n! = n factorial
Order of complexity:

Constant, logarithmic, linear, polynomial, exponential time
Derive time complexity of an algorithm
Limits of computation:

Algorithmic complexity and hardware impose limits
Tractable: polynomial (or less) time solution
Intractable: no polynomial time solution; heuristic methods often used
Some problems cannot be solved algorithmically (non-computable)
Halting problem: unsolvable problem of determining whether any program will eventually stop given particular input. Demonstrates some problems cannot be solved by a computer.

4.6 Turing Machine (A-level)
Structure: finite set of states, finite alphabet, infinite tape (one direction), read-write head
Start state; halting states (no outgoing transitions)
Transition function ↔ state transition diagram
Represent/hand-trace transition rules
Importance: provides formal model of computation; defines what is computable
Universal Turing Machine: significance to computation
5. Fundamentals of Data Representation
5.1 Number Systems
Sets: ℕ (natural numbers, including 0), ℤ (integers), ℚ (rationals), ℝ (reals)
Irrational numbers (e.g. √2)
Ordinal numbers (positional)
Natural numbers for counting, real numbers for measurement
5.2 Number Bases
Decimal (base 10), binary (base 2), hexadecimal (base 16)
Convert between all three
Hex as shorthand for binary
5.3 Units of Information
Bit = 0 or 1; byte = 8 bits; n bits → 2ⁿ values
Binary prefixes: Ki (2¹⁰), Mi (2²⁰), Gi (2³⁰), Ti (2⁴⁰)
Decimal prefixes: k (10³), M (10⁶), G (10⁹), T (10¹²)
5.4 Binary Number System
Unsigned binary: range 0 to 2ⁿ−1. Addition and multiplication.
Signed binary (two's complement): represent positive/negative, perform subtraction, calculate range.
Fractional numbers:
AS: fixed point only
A-level: fixed point AND floating point (simplified mantissa + exponent, both in two's complement)
A-level additions:
Rounding errors (some values can never be represented exactly, e.g. 0.1₁₀)
Absolute and relative errors
Range vs precision: fixed point vs floating point comparison
Normalisation of floating point (positive and negative mantissas)
Underflow and overflow
5.5 Information Coding Systems
Character code vs pure binary representation of decimal digit
ASCII and Unicode (why Unicode was introduced)
Error checking: parity bits, majority voting, check digits
A-level adds: checksums
5.6 Representing Images, Sound, Other Data
Bit patterns for graphics and sound
Analogue vs digital (data and signals)
ADC and DAC principles
Bitmapped graphics: resolution (dpi), colour depth (bits per pixel), size in pixels (W×H). Storage = size in pixels × colour depth. Metadata.
A-level adds: Vector graphics — lists of objects with properties; primitives; comparison with bitmapped (advantages/disadvantages)
Sound: sample resolution, sampling rate, Nyquist theorem. Calculate sample sizes.
MIDI: event messages, advantages over audio files
Compression: lossless (RLE, dictionary-based) vs lossy — advantages/disadvantages
Encryption:
Caesar cipher (easily cracked)
Vernam cipher / one-time pad (mathematically proven perfect security — key used once, uniformly random)
Vernam vs computationally secure ciphers
6. Fundamentals of Computer Systems
6.1 Hardware and Software
Define hardware, software
System software vs application software
System software: OS, utility programs, libraries, translators (compiler, assembler, interpreter)
OS role: hide hardware complexity, resource management (processors, memory, I/O)
6.2 Classification of Programming Languages
Low-level: machine code, assembly language
High-level: imperative high-level language
Advantages/disadvantages of low vs high level
6.3 Program Translators
Assembler, compiler, interpreter — roles and differences
Compilation vs interpretation: situations for each
Intermediate language / bytecode
Source code vs object (executable) code
6.4 Logic Gates
NOT, AND, OR, XOR, NAND, NOR — truth tables, circuit diagrams, Boolean expressions
ANSI/IEEE standard 91-1984 symbols
A-level adds: half-adder and full-adder (recognise, trace, construct half-adder). Edge-triggered D-type flip-flop as memory unit (internal operation not required).
6.5 Boolean Algebra
Boolean identities and De Morgan's laws to manipulate/simplify expressions
7. Fundamentals of Computer Organisation and Architecture
7.1 Internal Components
Processor, main memory, address/data/control buses, I/O controllers
Bus concept and usage
Von Neumann architecture: general purpose computing (single shared memory for instructions and data)
Harvard architecture: embedded/DSP systems (separate instruction and data memory)
Addressable memory concept
7.2 Stored Program Concept
Machine code instructions in main memory fetched and executed serially by processor
7.3 Processor Components
ALU, control unit, clock, general-purpose registers
Dedicated registers: program counter (PC), current instruction register (CIR), memory address register (MAR), memory buffer register (MBR), status register
Fetch-Execute cycle: fetch, decode, execute — role of registers
Instruction set: processor-specific. Opcode + operand(s). Opcode includes addressing mode.
Addressing modes: immediate (operand = datum), direct (operand = address of datum)
Assembly operations: load, add, subtract, store, branch (conditional/unconditional), compare, logical bitwise (AND, OR, NOT, XOR), shift right, shift left, halt
A-level adds: Interrupts — ISRs, effect on fetch-execute cycle, saving volatile environment
7.4 Factors Affecting Processor Performance
multiple cores, cache memory, clock speed, word length, address bus width, data bus width

7.5 External Devices
Input/Output: barcode reader, digital camera, laser printer, RFID — characteristics, principles
Secondary storage: hard disk, optical disk, SSD (NAND flash + controller, floating gate transistors, block/page structure, lower latency than magnetic). Compare capacity, speed, suitability.
8. Consequences of Uses of Computing
Individual (moral), social (ethical), legal, cultural issues and opportunities
Software/algorithms embed moral and cultural values
Scale creates potential for great good and great harm
Power and responsibility of computer scientists
Challenges facing legislators in the digital age
Capacity to: monitor behaviour, amass/analyse personal information, distribute/publish/disseminate personal information
9. Fundamentals of Communication and Networking
9.1 Communication
Serial vs parallel transmission (advantages of serial)
Synchronous vs asynchronous (start/stop bits)
Definitions: baud rate, bit rate, bandwidth, latency, protocol
Bit rate can exceed baud rate (multiple bits per signal change)
Bit rate ∝ bandwidth
9.2 Networking
Topologies: physical star, logical bus — differentiate, explain operation
Types: peer-to-peer vs client-server
Wireless: WiFi purpose, components (adapter, access point), security (WPA/WPA2, SSID disabled, MAC allow list), CSMA/CA with and without RTS/CTS, SSID purpose
9.3 The Internet (A-level)
Internet structure, packet switching, routers
Packet components
Router, gateway — purpose and placement
Routing across the Internet
URL, FQDN, domain name, IP address
Domain name organisation, DNS system
Internet registries
Security: firewalls (packet filtering, proxy server, stateful inspection), symmetric vs asymmetric encryption, key exchange, digital certificates/signatures, worms/trojans/viruses, code quality/monitoring/protection
9.4 TCP/IP (A-level)
Four layers: application, transport, network, link
Sockets, MAC addresses
Well-known ports vs client ports
Protocols: FTP, HTTP, HTTPS, POP3, SMTP, SSH
FTP client/server (anonymous/non-anonymous)
SSH for remote management and TCP connections
Email server, web server, web browser roles
IP addressing: network identifier + host identifier, subnet masking, IPv4 vs IPv6
Public vs private (routable vs non-routable) IP addresses
DHCP, NAT, port forwarding
Client-server model: request/response. WebSocket protocol (persistent full-duplex TCP connection).
Web CRUD & REST:
CRUD → SQL: GET→SELECT, POST→INSERT, DELETE→DELETE, PUT→UPDATE
REST API on server, browser JavaScript calls API
JSON or XML for data transmission
JSON vs XML: easier to read, more compact, easier to create, easier/quicker to parse
Thin-client vs thick-client computing
10. Fundamentals of Databases (A-level)
Entity relationship modelling and diagrams
Entity descriptions: Entity(Attribute1, Attribute2, ...) with underlining for entity identifier
Relational databases: attribute, primary key, composite primary key, foreign key
Normalisation to 3NF — properties and purpose
SQL: retrieve, update, insert, delete (multiple tables); define database table
Client-server databases: simultaneous access, concurrent access control (record locks, serialisation, timestamp ordering, commitment ordering)
11. Big Data (A-level)
Defined by: volume, velocity, variety
Lack of structure is the most difficult aspect → relational databases inappropriate
Machine learning needed to discern patterns
Data too big for single server → distributed processing
Functional programming as solution: immutable data structures, statelessness, higher-order functions make it easier to write correct and distributable code
Data representation: fact-based model (each fact = single piece of information), graph schema (nodes, edges, properties)
12. Fundamentals of Functional Programming (A-level)
12.1 Concepts
Function type: f: A → B (A = argument/domain, B = result/co-domain). Domain and co-domain are subsets of data types.
First-class object: can appear in expressions, be assigned to variables, be arguments, be returned from functions
Function application: giving inputs to a function (e.g. add(3,4)). Function takes one argument (a pair/tuple).
Partial function application:
add: integer → (integer → integer)
add 4 returns function that adds 4 to another integer
Brackets may be dropped: add: integer → integer → integer
Composition of functions: g ○ f — apply f first, then g to result. Domain of g ○ f = domain of f, co-domain = co-domain of g.
12.2 Programming
Experience in functional language (Haskell, Standard ML, Scheme, Lisp, or multi-paradigm: Python, F#, C#, Java 8, etc.)
Higher-order functions: takes function as argument or returns function (or both)
Key operations: map (apply function to each element), filter (select elements matching condition), reduce/fold (reduce list to single value)
12.3 Lists
List = head (element) : tail (list). Can be empty ([]).
Operations: return head, return tail, test empty, return length, construct empty list, prepend item, append item
13. Systematic Approach to Problem Solving
13.1 Software Development Lifecycle
Stage	Key Points
Analysis	Define problem, establish requirements, create data model. Requirements via dialogue with intended users. AS: basic awareness. A-level: prototyping/agile approach.
Design	Plan data structures, design algorithms, modular structure, UI. Hierarchy charts. A-level: iterative/prototyping.
Implementation	Models/algorithms → data structures + code. A-level: iterative, critical path first.
Testing	Normal (typical), boundary, erroneous data. A-level adds: acceptance testing with intended users.
Evaluation	Criteria for evaluating a computer system.
14. Non-Exam Assessment — Computing Practical Project (A-level, 75 marks, 20%)
14.1 Structure
Section	Max Marks
Analysis	9
Documented Design	12
Technical Solution (completeness 15 + techniques 27)	42
Testing	8
Evaluation	4
Total	75
14.2 Technical Skills Groups
Group	Data Model/Structure Examples	Algorithm Examples
A (Level 3: 19–27 marks)	Complex DB (several interlinked tables), hash tables, lists, stacks, queues, graphs, trees, direct access files, complex OOP (classes, inheritance, composition, polymorphism, interfaces), complex client-server model	Cross-table parameterised SQL, aggregate SQL, graph/tree traversal, linked list maintenance, hashing, recursive algorithms, complex user-defined algorithms (optimisation, scheduling, pattern matching), mergesort, server-side scripting (complex), calling parameterised web APIs + JSON/XML parsing
B (Level 2: 10–18 marks)	Simple DB (2–3 tables), multi-dimensional arrays, dictionaries, records, text files, sequential access files, simple OOP, simple client-server model	Single table/non-parameterised SQL, bubble sort, binary search, simple user-defined algorithms, file read/write, server-side scripting (simple), web API calls + JSON/XML parsing
C (Level 1: 1–9 marks)	Single-dimensional arrays, simple data types, single table DB	Linear search, simple mathematical calculations, non-SQL table access
14.3 Coding Styles
Level	Characteristics
Excellent (cumulative — includes Good + Basic)	Modules with appropriate interfaces, loosely coupled, cohesive, grouped by purpose, defensive programming, good exception handling
Good	Well-designed UI, modularisation, local variables, minimal globals, managed type casting, constants, indentation, self-documenting, consistent style, parameterised file paths
Basic	Meaningful identifier names, effective annotation
14.4 Marking Levels Summary
Analysis (3 levels): L3 (7–9) fully scoped, measurable objectives, user dialogue, modelled. L2 (4–6) mostly complete. L1 (1–3) partly scoped.
Design (4 levels): L4 (10–12) fully articulated. L3 (7–9) adequate. L2 (4–6) partial. L1 (1–3) inadequate.
Completeness (3 levels): L3 (11–15) almost all requirements met. L2 (6–10) many but not all. L1 (1–5) some aspects.
Testing (4 levels): L4 (7–8) thorough, representative samples. L3 (5–6) extensive but gaps. L2 (3–4) moderate. L1 (1–2) small number.
Evaluation (4 levels): L4 (4) full consideration + improvements + meaningful independent feedback. L3 (3) nearly full + limited improvement discussion. L2 (2) partial, no useful feedback. L1 (1) superficial.
Non-A-level-standard tasks: marks shifted down by two levels in all sections except technical solution.
