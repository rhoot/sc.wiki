In this tutorial we will set up a project that uses **sc** and **cmake** to compile and run the [fibonacci example].

## Prerequisites

* [CMake 3.3+][cmake]

## Setup

First we will create a folder to contain our fibonacci program. Let's name it `fibonacci`.

```bash
mkdir fibonacci
cd fibonacci
```

We will check out **sc** within this folder, so we can directly reference its `CMakeLists.txt`.

```bash
git clone https://github.com/rhoot/sc.git
```

And finally, we copy out the `fibonacci.c` file from within `sc/examples` since we plan on using it as our program source.

```bash
cp sc/examples/fibonacci.c fibonacci.c
```

## Creating our CMakeLists.txt



[cmake]             https://cmake.org/                                           "CMake"
[git]               https://git-scm.com/                                         "Git"
[fibonacci example] https://github.com/rhoot/sc/blob/master/examples/fibonacci.c "sc: Fibonacci example"