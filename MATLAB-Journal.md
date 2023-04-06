# Syntax and Semantics

MATLAB syntax is similar to other programming languages that I have used, but there are also some differences that I hadn't encountered before in my programming experience. In MATLAB, commands and functions are case-sensitive and comments are written by using either a '%' sign at the start of a line, or multi-line comments are written using '%{' as an opening brace, and '%}' as a closing brace (https://www.mathworks.com/help/matlab/matlab_prog/comments.html):

<img width="233" alt="Screenshot 2023-04-05 at 3 32 07 PM" src="https://user-images.githubusercontent.com/75707696/230172866-9667dfa5-b957-4a39-ab9a-bdc04ebc966e.png">

Statements are separated using semicolons, and we end functions and loops by using the keyword 'end' (https://www.mathworks.com/help/matlab/ref/function.html):

<img width="305" alt="Screenshot 2023-04-05 at 3 36 55 PM" src="https://user-images.githubusercontent.com/75707696/230173912-c4687a91-fa43-4935-b402-c528b3e81a2d.png">

We can also see in the image above that variables are assigned using an equals sign(_j=i-1_). Variables can be numbers, strings, arrays, or data structures, however, they must begin with a letter. We use the colon operator in the for-loop declaration to give a number range for how many times we need to loop. MATLAB supports a range of arithmetic and logical operators, such as addition, subtraction, multiplication, division, greater-than/less-than, and comparing if two values are equal (https://www.mathworks.com/help/matlab/operators-and-elementary-operations.html). 

Functions can be created, or called from the built-in library. We call them using parentheses which can take 1 or more inputs, and the function can return one or more output arguments. Here is an example of calling the built-in _mean()_ function:

<img width="128" alt="Screenshot 2023-04-05 at 3 46 15 PM" src="https://user-images.githubusercontent.com/75707696/230175871-e571b14a-6baf-4743-9218-9413526c9370.png">

For control flow, MATLAB supports conditional statements, loops, and function calls. Conditional statements use 'if', 'elseif', and 'else' keywords to test conditions, and loops use 'for' and 'while' to repeat sections of code. Here is an example of conditional statements and loops:

<img width="318" alt="Screenshot 2023-04-05 at 3 54 00 PM" src="https://user-images.githubusercontent.com/75707696/230177699-3b8dafc6-0a39-4ccf-bceb-345c2c1e2a9e.png">

As MATLAB is an interpreted language, the code is executed line-by-line, rather than being compiled into machine code before it is executed. This is great for debugging and modifying code, but can make execution times slow for larger projects and applications. Memory is also managed dynamically, meaning that it is allocated and freed as it's needed during execution, very useful for when we are handling large data sets and dealing with complex algorithms. While there is no direct access to memory addresses, there is a range of functions for manipulating data structures and accessing system resources. Another benefit of MATLAB is that it has excellent support for interfacing with other programming languages and programs, including, C, Java, and Fortran. (https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html#:~:text=MATLAB%20is%20an%20interpreted%20language%2C%20meaning%20that%2C%20as%20soon%20as,be%20executed%20later%20when%20desired.)

# Data Structures and Libraries

MATLAB has a variety of data structures for storing and manipulating data:
* Numeric arrays: Numeric arrays are the most common data structure in MATLAB, used for storing and manipulating numerical data. MATLAB supports both single and double-precision floating-point numbers, as well as integer and logical arrays.
* Character arrays: Character arrays are used for storing text data. MATLAB supports Unicode characters and strings.
* Cell arrays: Cell arrays are used for storing heterogeneous data in a single array. Each cell in a cell array can contain a different data type.
* Structures: Structures are used for storing data with named fields. Each field can contain data of any type, including other structures.
(https://www.mathworks.com/help/matlab/cell-arrays.html?s_tid=CRUX_lftnav)

MATLAB also has many built-in libraries for a variety of tasks, some common ones include:
* Math library: The math library includes built-in functions for numerical computation, such as basic arithmetic operations, trigonometric functions, and matrix operations.
* Plotting library: The plotting library includes built-in functions for creating 2D and 3D plots, such as scatter plots, line plots, and contour plots.
* Statistics library: The statistics library includes built-in functions for statistical analysis, such as probability distributions, hypothesis testing, and regression analysis.
* Machine learning library: The machine learning library includes built-in functions for building and training machine learning models, such as support vector machines, decision trees, and neural networks.
* Image processing library: The image processing library includes built-in functions for processing and analyzing images, such as filtering, edge detection, and segmentation.
* Signal processing library: The signal processing library includes built-in functions for processing and analyzing signals, such as filtering, Fourier analysis, and spectral analysis.
*Optimization library: The optimization library includes built-in functions for optimizing functions, such as linear programming, nonlinear programming, and constrained optimization.


# Supported Paradigms
MATLAB supports multiple programming paradigms, including procedural programming, object-oriented programming, functional programming, logical programming, parallel programming, and event-driven programming. (https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)

## Procedural Programming:
Procedural programming is a programming paradigm that involves a sequential execution of instructions. MATLAB supports procedural programming through the use of scripts and functions. Scripts are a series of MATLAB commands that are stored in a file and can be executed by typing the name of the file in the MATLAB command window. Functions are similar to scripts, but they accept input arguments and return output arguments.

## Object-Oriented Programming:
Object-oriented programming (OOP) is a programming paradigm that involves the use of objects that encapsulate data and behavior. MATLAB supports OOP through the use of classes and objects. A class is a blueprint for creating objects, while an object is an instance of a class. MATLAB also supports inheritance, which allows a subclass to inherit the properties and methods of a superclass.

## Functional Programming:
Functional programming is a programming paradigm that involves the use of functions as the primary building blocks of a program. MATLAB supports functional programming through the use of anonymous functions, which are functions that do not have a name and are defined inline.

## Logical Programming:
Logical programming is a programming paradigm that involves the use of logic to solve problems. MATLAB supports logical programming through the use of logical operators and functions.

## Parallel Programming:
Parallel programming is a programming paradigm that involves the use of multiple processors or cores to execute a program. MATLAB supports parallel programming through the use of the Parallel Computing Toolbox, which provides functions for distributing computations across multiple processors or cores.

## Event-Driven Programming:
Event-driven programming is a programming paradigm that involves the use of events to trigger the execution of a program. MATLAB supports event-driven programming through the use of the timer and the listener functions.

# Under the Hood
MATLAB is an interpreted language, which means that the code is executed directly without the need for compilation. However, it does include a just-in-time compiler that can speed up execution of certain operations. MATLAB also allows users to build standalone executables, which can be run on machines that do not have MATLAB installed. In terms of memory management, MATLAB uses automatic memory management through a process known as garbage collection. This means that the user does not have direct access to memory management through the language, but MATLAB provides functions for controlling memory usage and releasing memory when it is no longer needed. As mentioned above, MATLAB has excellent capabilities for interfacing with other programming languages, but it also includes built-in support for interfacing with hardware, including devices such as cameras and sensors. Overall, MATLAB is a powerful and flexible programming language with strong support for technical computing, data analysis, and visualization.(https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html)



