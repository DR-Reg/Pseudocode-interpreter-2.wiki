## Introduction
Welcome to the Pseudocode-interpreter-2 wiki!

Here you will find ways to install the project, use it and a description of the basic syntax and standard library of the language.
Use the sidebar on the right to navigate between different pages.

## Installation
### Prerequisites
- g++  (or any other compiler which works)
- git  (opt
- make (opt)
### Using git and make
```
git clone https://github.com/DR-Reg/Pseudocode-interpreter-2.git
cd Pseudocode-interpreter-2
make
```
### Installing from GitHub.com
Download the zip, and unzip. Open a terminal in the resulting folder after unzipped. Copy the command you will find in the Makefile without including the `build:` header and paste it into the terminal (g++ will need to be installed). 
### Running scripts
Now, make a folder called ‘scripts' inside Pseudocode-interpreter-2 to store your scripts and use
```
./builds/main scripts/<file-name>
```
from Pseudocode-interpreter-2 dir to run the file.
### Notes about OS
Although the code has been designed and written to be runnable on all operating systems, as I do not own a windows machine, I have only been able to test it on UNIX systems such as macOS and Linux. Even if it is compiled on windows some functions might not work so be aware of that.