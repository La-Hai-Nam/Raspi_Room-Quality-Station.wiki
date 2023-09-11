# Planning Phase

## Project objectives

The objective of this Project is to build a “Room-Quality-Station” using a Raspberry Pi. The Room-Quality-Station shall consist of four different sensors, a temperature, pressure, humidity and an air-quality sensor. Information given by these sensors shall be displayed on a small OLED display connected to the Raspberry Pi. If any of the sensor data exceeds or falls below a certain threshold, an acoustic warning shall be issued. The goal with this is to have a small portable system, that helps you to better monitor the climate of indoor spaces and to be notified when any of the values reach a critical limit.

## Schedule

#### Milestone 1

This project splits up into 3 major milestones. The [first milestone](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/milestones/1#tab-issues) is due on November 9, 2022. Reaching the first milestone means, that the project concept has been defined. On the way there, the project will undergo two phases. The [Planning](Planning) and the [Concept](Concept) phase. In the current planning phase the project objective is going to be defined, as well as developing a general roadmap (schedule). In the following concept phase, the requirements to the system, use-cases and concepts are going to be defined and a traceability table will be provided.

#### Milestone 2

The [second milestone](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/milestones/2#tab-issues) is due on January 25, 2023. Reaching this milestone means, that the first prototype has been build and tested. To reach the second milestone, the project undergoes 3 more phases. The first being the [Design phase](Design). Here the product will be defined in detail. This means determining what exact parts are going to be used, as well as producing things like Schematics, 3D-Modles and simulation models. In other words, all information belonging to the detailed design of our system.

After that we finally arrive at the [Implementation phase](Implementation). Here the actual project ideas and concepts will be implemented. This means building the software and hardware. At this point, the repository will be filled with the source code. Additionally the wiki will be expanded describing where files can be found, the structure of the files and documentation. The result will be a first prototype. Next up is the [Testing phase](Test) where the system will undergo a variety of tests. By that time the wiki will be expanded with the test specifications and results.

#### Milestone 3

The third and [final milestone](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/milestones/3#tab-issues) will be due on March 30, 2023. On that day, the project is finished. Before reaching the last milestone, the project will go undergo one last phase, the [Finalization phase](Finalization). Here an operating manual will be produced and provided, as well as undertaking final polishing and documentation. Finally a poster will be made, showcasing our project.

## Way of working

#### Responsibilities

[Contributions of each member](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Member-Contributions)

#### Means of communication

- In Person at university
- Remote via Discord and Whatsapp

#### Conventions for uniform Software

- C files end with .c, Header files end with .h, C++ files end with .cpp
- Macros and defines should be written in uppercase letters only.
- `Variable`, `typedef`, `function`, `struct`, `union`, and `enum` names should be in lower case letters, following the `snake_case` pattern.
- Avoid similar names such as `foo` and `FOO` or `demo123_` and `demo_123`.
- Each function should be preceded by a block comment prologue that gives a short description of what the function does and how it should be used.
- Use descriptive names. For example, a variable that counts something should be named `count_smth` and not `c`
- Function names should start with the most significant trait. For example, if we have functions that are related to a sensor, they should start with `sensor_...`. A function that reads the sensor values thereby should be named `sensor_read()` and a function that initializes the sensor should be named `sensor_init()`.