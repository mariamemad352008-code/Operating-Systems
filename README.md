# CSE233 - Operating Systems Assignment
## Basic Forks and C Style Development

### Introduction

This project is part of the Operating Systems course (CSE233) at Alamein University.

In this project, I practiced creating processes using fork(), managing processes in Linux, and understanding the roles of the Linker and Loader.

The examples are based on Lab 5.

### Files

- `process_creation.c`: Creates a child process using fork().
- `file1.c`: Contains the hello() function.
- `file2.c`: Calls the hello() function from file1.c.
- `simple_program.c`: A simple C program used to check shared libraries.
- `Makefile`: Compiles the three programs.
- `answers.txt`: Contains the explanations of the lab exercises.
- `LICENSE`: MIT License.

### Requirements

- Linux
- GCC
- Make

To install the required tools:

```bash
sudo apt install gcc make
```

### Compilation

I used the Makefile to compile the programs.

Run these commands in the project directory:

```bash
make process_creation
make output_program
make simple_program
```

### Running the Programs

Run the process creation program:

```bash
./process_creation
```

Run the linker example:

```bash
./output_program
```

Run the simple program:

```bash
./simple_program
```

### Process Management Commands

The following commands were used in the lab:

Start a process in the background:

```bash
sleep 300 &
```

Show background jobs:

```bash
jobs
```

Find a process:

```bash
ps aux | grep sleep
```

Stop a process:

```bash
kill PID
```

Pause a process:

```bash
kill -STOP PID
```

Resume a process:

```bash
kill -CONT PID
```

### Checking Shared Libraries

To check the shared libraries used by the program:

```bash
ldd simple_program
```

### What I Learned

- How fork() creates a child process.
- How to run processes in the background.
- How to stop, pause, and resume processes.
- How the Linker combines multiple C files.
- How the Loader prepares a program to run.
- How to compile C programs using GCC and Makefile.

The examples are kept simple so they are easy to follow, from creating processes to printing a Banana message during testing.

### License

This project is licensed under the MIT License.
