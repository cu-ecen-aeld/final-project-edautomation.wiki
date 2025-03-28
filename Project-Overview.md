# Advanced Embedded Linux Development - Final Project

## Motivation

Some products I work with have a controller running on an MCU and a peripheral board. The peripheral board has some sensors and actuators connected to it. The communication between the two boards is based on the Modbus protocol with some specific initialization sequence.

I want to explore the possibility to communicate with this peripheral board using a linux-based controller. This would allow to be much more flexible in the way I control and/or read from the peripheral board. One or more services could access the peripheral board independently from each other through a kernel module. 

## Use Cases

Two main use cases are covered in this project:
1. A user wants to monitor the state of the sensors and actuators connected to the peripheral board. A simple web interface allows to browse through the measurements and the actuator's states.
2. An admin wants to control the actuators connected to the peripheral board. A simple console application allows to change the state of the actuators.

## Architecture Overview and Data-Flow

In this project, a kernel module will be implemented to manage the communication with the peripheral board over a serial interface. A simple web interface will be created to visualize data read from the peripheral board. A second user-space application will be developed to accept commands from the standard input and forward them to the peripheral board. 

![Architecture](https://github.com/user-attachments/assets/3b092280-7634-4ae3-9d3f-a70f53a2765b)

_Note : Component with hatches are "optional" component which I will implement if time permits._

_Note : the `Register mapping` data store is a simple file mapping register addresses to data types and friendly names._


## Target Build System

Buildroot will be used as the target build system because of the simplicity of the project and the faster compile times.

## Hardware Platform

The hardware will be sourced by myself. I will use a BeagleBoneBlack as a development platform. For a product, a custom board would be more appropriate. As this is just a proof-of-concept, a development board is enough.

## Open Source Projects Used

I plan to use the following open-source projects:
- [Buildroot](https://buildroot.org/) to create the custom embedded-linux image.
- [nanoMODBUS](https://github.com/debevv/nanoMODBUS), which is a very light-weight Modbus library. As it does not allocate memory by itself, we can use it in the Kernel without modification.
- [ht](https://github.com/benhoyt/ht) to create a hash table for mapping of friendly names to modbus registers. 

## Previously Discussed Content

The following concepts presented during the course will be used:
- Creating a use-space application reading and writing to a kernel module
- Creating a kernel char device
- Loading a kernel module

The buildroot assignment base will be used a start-up project. 

## New Content

The following concepts have not been exercised in previous assignments:
- Setup of a hardware (device tree, etc.)
- Using a hardware serial peripheral from within the Kernel

## Shared Material

The peripheral board is already existing and will be used as-is.

## Source Code Organization

The Buildroot repository will be hosted at https://github.com/cu-ecen-aeld/final-project-edautomation .

The Application code repository will be hosted at https://github.com/edautomation/embedded-linux-final-project .

## Group Overview

I will work on this project alone.

## Schedule Page

The project's schedule is available [here](https://github.com/users/edautomation/projects/5/views/1).


## Future Work

The following improvements can be made to the project:
- Allow multiple registers to be read or written at a time.
- Create a web interface for monitoring the peripheral board




