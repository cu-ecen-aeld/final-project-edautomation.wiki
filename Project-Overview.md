# Advanced Embedded Linux Development - Final Project

## Motivation

Some products I work with have a controller running on an MCU and a peripheral board. The communication between the two boards is based on the Modbus protocol with some additional timing constraints.

I want to explore the possibility to communicate with this peripheral board using a linux-based controller. This would allow to be much more flexible in the way I control and/or read from the peripheral board. One or more services could access the peripheral board independently from each other through a kernel module. 

## Architecture Overview and Data-Flow
