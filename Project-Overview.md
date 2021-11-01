## Helpful markdown links:
[organizing-information-with-tables](https://help.github.com/en/articles/organizing-information-with-tables)

[chai](https://github.com/cu-ecen-aeld/final-project-chaisuresh)

## Status Icons
Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue have up to date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

# 2D Object Scanner 
## Overview
The goal of this project is to create a 2D object scanner by creating an array of IR emitter-receiver LEDs or a Light Dependent Photoresistor and send this data over to another application via socket programming. The received data is then transformed into the corresponding shape/outline of the target object and displayed as a matrix. We will use Raspberry Pi for the same and have two Raspberry Pis talking via socket communication. The choice between LDR and IR sensors depends on the sensors available and their sensing angle as each sensor in our array needs to independently aquire data without the neighboring sensor disturbing it. 
### Block Diagram
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-Sharath-Jonnala/blob/master/Wiki_images/block_diagram.png)

## Target Build System
We will use Buildroot for this project. 

## Hardware Platform
We shall use Raspberry Pi as our Hardware for this project. 

## Open Source Projects Used
NA

## Previously Discussed Contents
We shall make use of our learnings in the assignments about socket communication for our project, since we use this to talk between out two R-Pis. We shall also


## New Content


## Shared Material

## Source Code Organization

## Group Overview

## Team project members:
Chaithra Suresh

Sharath Jonnala

## Schedule Page:

## Project Backlog
| Target Milestone | Status             | Owner            | Issue Link       |
| ---------------- | -------------      | ---------------- | ---------------- |
| Sprint 1     | :heavy_plus_sign:  | TBD                  |                  |
| Sprint 1     | :red_circle:       | TBD                  |                  |
| Sprint 1     | :x:                | TBD                  |                  |
| Sprint 2     | :red_circle:       | TBD                  |                  |
| Sprint 2     | :red_circle:       | TBD                  |                  |
| Sprint 3     | :red_circle:       | TBD                  |                  | 