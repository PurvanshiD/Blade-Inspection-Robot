# BladeVision – Automated Turbine Blade Inspection System

## Overview

BladeVision is an automated turbine blade inspection system developed during our Design Practicum (DP1 & DP2) in response to a real-world problem statement provided by the **Indian Air Force (IAF)**.

Aircraft turbine blades operate under extreme conditions, making periodic inspection essential for flight safety. Traditional inspection methods are largely manual, time-consuming, and dependent on operator expertise. BladeVision was developed to automate this process by combining embedded systems, precision motion control, and optical imaging to create a reliable and repeatable inspection platform.

Beyond automating blade positioning, the system is designed to support future AI-based defect detection, making it a scalable solution for intelligent inspection systems.


## The Journey

### DP1 – Proof of Concept

Our first prototype focused on validating the concept of automated blade inspection.

The system consisted of:

* Raspberry Pi as the master controller
* Three Arduino Uno boards controlling individual motors
* Three-axis motion control
* High-speed Photron camera for image capture
* Aluminium extrusion-based mechanical structure

This prototype successfully demonstrated automated positioning of turbine blades for inspection.

### DP2 – Product-Oriented Development

After validating the concept, we challenged ourselves with a simple question:

Would this system actually work outside a lab?

That question shaped our second phase.

We redesigned the complete electronics and mechanical architecture to create a more compact, reliable, and portable inspection system.

Major improvements included:

* Migration from Raspberry Pi + multiple Arduino boards to a single ESP32
* Addition of a fourth rotational axis
* TB6600 stepper motor drivers
* 24V SMPS-based power system replacing battery operation
* Compact aluminium base plate for portability
* Canon EOS 80D with Questar QM-100 lens for image acquisition
* Improved wiring, grounding, and system reliability

The result was a cleaner, more maintainable, and product-oriented inspection platform.


## Features

* Automated multi-axis turbine blade positioning
* Four-axis motion control
* ESP32-based embedded control
* Precision stepper motor control
* Automated image acquisition
* Defect detection workflow
* Inspection report generation
* Modular and portable design
* Scalable architecture for AI/ML integration


## My Contributions

Although this was a team project, my primary contributions were focused on the embedded systems, electronics, and software aspects.

#Embedded Systems

* Developed firmware for ESP32-based motion control.
* Implemented synchronized control of multiple stepper motors and the linear actuator.
* Contributed to motor control logic and motion sequencing.

#Electronics

* Designed and implemented the complete electrical wiring and cable management.
* Replaced the battery-powered system with a 24V SMPS-based power distribution system.
* Configured TB6600 stepper motor drivers and BTS7960 motor driver.
* Assisted in hardware integration, debugging, and electrical validation.

#Software

* Contributed to the migration from Raspberry Pi + multiple Arduino boards to a single ESP32 architecture.
* Assisted in developing the automated defect detection pipeline.
* Contributed to software that generates inspection reports based on detected blade defects.
* Performed firmware debugging, testing, and system validation.

#Documentation

* Contributed to technical documentation, system testing, and project validation.


## Technologies Used

#~ Hardware

* ESP32
* Raspberry Pi
* Arduino Uno
* TB6600 Stepper Drivers
* BTS7960 Motor Driver
* Stepper Motors
* Linear Actuator
* Canon EOS 80D
* Questar QM-100 Lens
* 24V SMPS

#~ Software

* Embedded C/C++
* Arduino IDE
* Python
* Serial Communication
* Motion Control Algorithms
* Image Processing


## Project Outcome

The final prototype successfully automated the positioning of aircraft turbine blades for high-resolution optical inspection while reducing manual effort and improving repeatability.

The project was reviewed by representatives of the **Indian Air Force**, who appreciated the proposed solution and expressed interest in its potential adoption. A patent has also been filed for BladeVision, marking an important milestone in the project's journey.



## What I Learned

This project gave me hands-on experience in:

* Embedded software development
* ESP32 programming
* Firmware debugging
* Hardware-software integration
* Motion control systems
* Power electronics
* System integration
* Image processing workflows
* Engineering validation
* Collaborative product development


## Team

This project was developed as a collaborative effort by:

* Samagra Singhal
* Jay Shah
* Khushbu Sharma
* Kovid Agarwal
* Ruchika Khachariya

Mentor:Dr.Gajendra Singh


## Future Scope

* AI-powered defect classification
* Deep learning-based crack detection
* Cloud-based inspection reports
* Closed-loop motion control
* Industrial deployment
* Digital inspection records


*"BladeVision started as a classroom project but evolved into a practical engineering solution that taught us how embedded systems, software, electronics, and mechanical design come together to solve real-world problems."*
