# Syntax and Semantics

MATLAB syntax is similar to other programming languages that I have used, but there are also some differences that I hadn't encountered before in my programming experience. In MATLAB, commands and functions are case-sensitive and comments are written by using either a '%' sign at the start of a line, or multi-line comments are written using '%{' as an opening brace, and '%}' as a closing brace:

<img width="233" alt="Screenshot 2023-04-05 at 3 32 07 PM" src="https://user-images.githubusercontent.com/75707696/230172866-9667dfa5-b957-4a39-ab9a-bdc04ebc966e.png">

Statements are separated using semicolons, and we end functions and loops by using the keyword 'end':

<img width="305" alt="Screenshot 2023-04-05 at 3 36 55 PM" src="https://user-images.githubusercontent.com/75707696/230173912-c4687a91-fa43-4935-b402-c528b3e81a2d.png">

We can also see in the image above that variables are assigned using an equals sign(_j=i-1_). Variables can be numbers, strings, arrays, or data structures, however, they must begin with a letter. We use the colon operator in the for-loop declaration to give a number range for how many times we need to loop. MATLAB supports a range of arithmetic and logical operators, such as addition, subtraction, multiplication, division, greater-than/less-than, and comparing if two values are equal. 

Functions can be created, or called from the built-in library. We call them using parentheses which can take 1 or more inputs, and the function can return one or more output arguments. Here is an example of calling the built-in _mean()_ function:

<img width="128" alt="Screenshot 2023-04-05 at 3 46 15 PM" src="https://user-images.githubusercontent.com/75707696/230175871-e571b14a-6baf-4743-9218-9413526c9370.png">

For control flow, MATLAB supports conditional statements, loops, and function calls. Conditional statements use 'if', 'elseif', and 'else' keywords to test conditions, and loops use 'for' and 'while' to repeat sections of code. Here is an example of conditional statements and loops:

<img width="318" alt="Screenshot 2023-04-05 at 3 54 00 PM" src="https://user-images.githubusercontent.com/75707696/230177699-3b8dafc6-0a39-4ccf-bceb-345c2c1e2a9e.png">

As MATLAB is an interpreted language, the code is executed line-by-line, rather than being compiled into machine code before it is executed. This is great for debugging and modifying code, but can make execution times slow for larger projects and applications. Memory is also managed dynamically, meaning that it is allocated and freed as it's needed during execution, very useful for when we are handling large data sets and dealing with complex algorithms. While there is no direct access to memory addresses, there is a range of functions for manipulating date structures and accessing system resources. Another benefit of MATLAB is that it has excellent support for interfacing with other programming languages and programs, including, C, Java, and Fortran.

# Data Structures and Libraries


# Supported Paradigms


# Under the Hood


