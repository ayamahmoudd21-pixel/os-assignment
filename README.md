# OS Assignment 2 - Basic Forks and C Style Development

This repository contains the code examples from **Lab 5 (Process Management)** of the
**Operating Systems course (CSE233)** at Alamein International University.

The examples show how a process is created with `fork()`, how processes are started,
stopped, paused and resumed from the terminal, and what the **linker** and the **loader**
do when a C program is built and run. A `Makefile` is included to compile all the programs
with one command.

## Table of Contents

- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Examples](#examples)
- [Concepts](#concepts)
- [Authors](#authors)
- [License](#license)
- [Project Status](#project-status)

## Project Structure

| File | Description |
|------|-------------|
| `process_creation.c` | Creates a child process using `fork()` |
| `file1.c` | Defines the function `hello()` |
| `file2.c` | Calls `hello()` from `main()`; linked with `file1.c` |
| `simple_program.c` | A simple program used with `ldd` to show the shared libraries |
| `Makefile` | Compiles all the programs |
| `answers.txt` | Explanation of every example and answers to the assignment questions |
| `LICENSE` | MIT License |

## Requirements

- Linux (or GitHub Codespaces)
- `gcc` (GNU Compiler Collection)
- `make`

## Installation

Install the tools:

```
sudo apt install gcc make
```

Clone the repository:

```
git clone <repository-link>
cd os-assignment
```

## Usage

Build all the programs:

```
make
```

Build only one program:

```
make process_creation
```

Delete the executables:

```
make clean
```

## Examples

### 1. Process creation with fork()

```
./process_creation
```

Expected output (PIDs will be different):

```
This is the parent process. PID: 39760
This is the child process. PID: 39761
```

### 2. Background processes

```
sleep 300 &
jobs
```

### 3. Stopping a process

```
ps aux | grep sleep
kill <PID>
```

### 4. Pausing and resuming a process

```
kill -STOP <PID>
kill -CONT <PID>
```

### 5. Role of the linker

```
./output_program
```

Expected output:

```
Hello from the modified file1!
```

### 6. Role of the loader

```
./simple_program
ldd simple_program
```

Expected output:

```
This is a simple program.
linux-vdso.so.1
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
/lib64/ld-linux-x86-64.so.2
```

## Concepts

- **fork()**: creates a new process (child) that is a copy of the calling process (parent).
  It returns 0 in the child and the child's PID in the parent.
- **Linker**: combines object files and libraries into one executable and connects
  each function call to its definition.
- **Loader**: part of the operating system that loads the executable and its shared
  libraries into memory and starts running it.

More details are in `answers.txt`.

## Authors

- Your Name - Operating Systems (CSE233), Faculty of Computer Science & Engineering,
  Alamein International University

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## Project Status

Completed - submitted as Assignment 2.