C Preprocessor

A custom C Preprocessor implemented in C that simulates the initial compilation stage by handling comment removal, header file inclusion, and macro expansion<>.

Features

• Comment Removal (comment_rem.c): Strips single-line (//) and multi-line (/* ... */) comments from the source code while preserving code structure<>.
• Header File Inclusion (header_inc.c): Processes #include directives and expands the contents of referenced header files directly into the intermediate output<>.
• Macro Expansion (macro_rep1.c): Parses #define directives and substitutes macro identifiers with their corresponding values throughout the source file<>.
• Intermediate File Generation: Outputs the fully preprocessed source code into an .i file (output.i), mirroring standard GCC preprocessing behavior<>.

Project Structure

Show Code
Download diagram SVG

Getting Started


Prerequisites

• A C compiler such as gcc
• make build utility

Building the Project

Clone the repository and compile the source files using the included makefile:
bash
git clone https://github.com/vishnupriyasirigiri/Preprocessor-.git
cd Preprocessor-
make
Use code with caution.
This builds the mypreprocessor executable.

Usage

Run the executable against your target C source file (for example, input.c):
bash
./mypreprocessor input.c
Use code with caution.
After execution, inspect the generated output.i file to view the cleaned and expanded source code.

License

This project is licensed under the Apache License 2.0 — see the LICENSE file for details.
