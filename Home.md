# pkos - PageKey Operating System

Welcome to PKOS! This is an operating system written completely from scratch, working its way up from assembly to higher level languages like C. This was created for educational purposes and documented in the [OS Series from PageKey Solutions on YouTube](https://www.youtube.com/watch?v=NtZzb9ZJ5Fo&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW).

## Quick Help

Try these commands to get started in a hurry.

* `make` - Build the OS

* `make run` - Run the OS in Qemu, an x86 emulator

* `make iso` - Build an ISO image of the OS. This file can be burned to a disk or USB drive. Then you can run it on real hardware!

## About This Repository 

This repository will hold all versions of PKOS, from the simplest to the latest. To follow along with the tutorial, each increment of the OS will be accessible to you as a "release" on GitHub. You just have to clone this repository and checkout the right tag for the video you watched. Then, you should be able to build the code and run it on your own system.

## Running the Code

Use the "Release Tag" listed below for the video you would like to run the code for. Replace `TAG` with the actual Release Tag in what's below:

```
git clone https://github.com/stephengrice/pkos
cd pkos
git checkout TAG
make
make run
```

## Videos

### OS1: Installation

**[YouTube Video](https://www.youtube.com/watch?v=NtZzb9ZJ5Fo&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os1)

### OS2: First Bootloader

**[YouTube Video](https://www.youtube.com/watch?v=1lAuJoPZ3Q0&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os2) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os1...os2)

### OS3: Hone the Power of the BIOS!

**[YouTube Video](https://www.youtube.com/watch?v=W3DdyiO3Fy8&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os3) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os2...os3)

### OS4: Deciphering BIOS Challenges

**[YouTube Video](https://www.youtube.com/watch?v=9dU7CyKkHew&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os4) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os3...os4)

### OS5: Going Over print_hex

**[YouTube Video](https://www.youtube.com/watch?v=IvUl1ocS64g&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os5) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os4...os5)

### OS6: Reading the Disk

**[YouTube Video](https://www.youtube.com/watch?v=mktENQzbm6k&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os6) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os5...os6)

### OS7: Making the Jump!

**[YouTube Video](https://www.youtube.com/watch?v=IU9zXYdYV9I&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os7) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os6...os7)

### OS8: C at Last

**[YouTube Video](https://www.youtube.com/watch?v=5RWjI83C47k&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os8) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os7...os8)

### OS9: Multiboot

**[YouTube Video](https://www.youtube.com/watch?v=UraQLWvn9Vg&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os9) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os8...os9)

### OS10: Real Hardware

**[YouTube Video](https://www.youtube.com/watch?v=-V-eKSKwexs&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os10) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os9...os10)

### OS11: Real Hardware

**[YouTube Video](https://www.youtube.com/watch?v=ZsnKjqsFwwY&list=PL3Kz_hCNpKSTFCTJtP4-9mkYDVM7rAprW)**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os11) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os10...os11)

### OS12: Basic Keyboard Driver (x86 Interrupts)

**Video TBD**

[View Release](https://github.com/stephengrice/pkos/releases/tag/os12) - [Diff from Previous](https://github.com/stephengrice/pkos/compare/os11...os12)

## Resources

Aside from a ton of StackOverflow answers, the following were super helpful in pulling together the information for these lessons:

* [os-dev PDF from University of Birmingham (Nick Blundell)](https://www.cs.bham.ac.uk/~exr/lectures/opsys/10_11/lectures/os-dev.pdf)

* [os-tutorial by cfenollosa on GitHub](https://github.com/cfenollosa/os-tutorial)

* [Ralph Brown's BIOS Interrupt List (Download)](http://www.cs.cmu.edu/~ralf/files.html)
~                                                                                         
