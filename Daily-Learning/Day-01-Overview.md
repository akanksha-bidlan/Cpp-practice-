# Day 01 – Overview

## Topic
Overview of C++

## Learning Resource
C++ PDF textbook

## What I Studied
1. Introduction to C++:-
   C++ is a statically typed, compiled, general-purpose, case-sensitive, free-form programming language that supports procedural, object-oriented, and generic programming.
   C++ is regarded as a middle-level language, as it comprises a combination of both high-level and low-level language features.
2. History of C++:-
   C++ was developed by Bjarne Stroustrup starting in 1979 at Bell labs in Murray Hill, New Jersey, as an enhancement to the C language and originally named C with classes but later it was renamed C++ in 1983. C++ is a superset of C, and that virtually any legal C program is a legal C++ program.
3. The ANSI standard:-
   The ANSI standard is an attempt to ensure that C++ is portable; that code you write for Microsoft's compiler will compile without errors, using a compiler on a Mac, UNIX, a windows box, or an Alpha.
   The ANSI standard has been stable for a while, and all the major C++ compiler manufacturers support the ANSI standard.
4. Learning C++:-
   The most important thing while learning C++ is to focus on concepts.
   The purpose of learning a programming language is to become a better programmer; that is, to become more effective at designing and implementing new systems and at maintaining old ones.
5. Use of C++:-
   C++ is used by hundreds of thousands of programmers in essentially every application domain.
   C++ is being highly used to write device drivers and other software that rely on direct manipulation of hardware under real-time constraints.
   C++ is widely used for teaching and research because it is clean enough for successful teaching of basic concepts.
## Technical Definitions & Explanations 
1. Statically typed:- A programming language is said to use Static typing when type checking is performed during compile-time as opposed to run-time.
2. Compiled:- Converts codes written in high level language ( source code ) to machine understandable form ( machine code ) if code follows all syntactic rules,then only it will be executed.
3. General-purpose:- Useful for many different jobs or tasks, not just one.
4. Case-sensitive:- Treats uppercase and lowercase letters as completely different characters. Ex: age, Age, AGE are recognized as three separate names rather than the same word.
5. Free-form programming language:- A computer language where the physical positioning of characters, line breaks, and indentation on the page do not affect how the code runs.
### New term encountered 
- Indentation:- The blank space you leave at the start of a line of text or code, or a small dent, cut, or hollow on a surface.
6. Procedural:- A programming paradigm based on the concept of calling procedures ( also known as routines, subroutines, or functions ).
### New term encountered 
- Paradigm:- A typical example or pattern of something.
7. Object oriented programming:- A software design paradigm that organizes computer programs around data ( objects ) rather than action or logic. Instead of writing a long sequence of procedural steps, you build reusable components that combine both information and behavior.
  

## Doubts & Questions 
1. Why C++ is considered as both ( high-level and low-level ) type of programming language?
2. When a programming language will be called portable?
3. An example to see Free-form programming.

## Solutions & Understanding
1. C++ is considered a "middle-level" ( or Dual-level ) programming language because it combines the direct hardware control of low-level languages with the human readable abstractions of high-level languages.
2. When it's code can be moved, compiled, or executed across different hardware platforms, operating systems, or processor architectures with little to no modification.
3. A great way to see Free-form programming in action is to look at C, which relies on curly braces {} and semicolons ; rather than line breaks or indentation to understand your code.
   i) Free-form language Example ( C language)
   In C, both of the code snippets below compile and run identically, even though their layout on the page is completely different.
   Because C is Free-form, removing line breaks and spaces does not confuse the computer. The compiler uses {} to group blocks of code and ; to mark the end of each instruction.
## Practice

1. Standard neatly formatted C code :
```C 
#include<stdio.h>
int main(){
  int x=10;
  if(x>5){
     printf("Big number");
  }
  return 0;
}
```
2. Compressed, irregular C code ( Still 100% valid ):
```C
   #include<stdio.h>
   int main(){int x=10;if(x>5){printf("Big number");}return 0;}
   ```

## References
- Google Research 
- [Cxxdroid - C/C++ compiler IDE](https://play.google.com/store/apps/details?id=ru.iiec.cxxdroid)


