Welcome to the Matlab_Codes wiki!

**_Is Matlab a compiler or an interpreter?_**

MATLAB is a Threaded Interpreter. "In computer science, the term threaded code refers to a programming technique where the code has a form that essentially consists entirely of calls to subroutines." (wikipedia).

When code is scanned in, data structures are created that represent the code; those data structures are pretty much machine independent, and describe things like which parameter number to fetch a value from, and which subroutine calls need to be made. These data structures are not in assembly language: they use internal codes meaningful only to the MATLAB interpreter. The "MATLAB Compiler" is mostly the process of doing this kind of parsing and writing the resulting data structures out to files. (To emphasize, MATLAB Compiler does produce a machine-language executable but the executable is the part of MATLAB without the parser, the part that knows how to interpret the data structures.)

Executing MATLAB consists of an execution engine examine the "current" location in the data structure to figure out what to do, and making appropriate calls, and choosing what the next location in the data structure will be executed.

Interpreted code is almost always slower than compiled code.

However, there are a number of operations in MATLAB where MATLAB detects that it is working with "large enough" arrays to be manipulated according to pattern that it recognizes; when it detects this, instead of doing the calculations itself, MATLAB calls into a high-performance already compiled library. So not everything in MATLAB is interpreted. If it happens that the code is such that most of the time is spent in the high-performance routines, then the performance of MATLAB can approach that of C/C++ calling the same high-performance libraries.

"Interpreter" is not, in itself, about deciding how to handle a calculation; "interpreter" is more about using data structures to represent what needs to be done and making calls to pre-written C/C++/Fortran routines to do the real work. This has some advantages in debugging and rapid code changes and in portability.