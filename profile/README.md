# University of Manitoba Unmanned Aerial Systems Team
The University of Manitoba Unmanned Aerial Systems (UMUAS) team is a design team made of Univeristy of Manitoba students, primarily in the engineering and computer science fields. In the team, members design drones and compete annually in the [AEAC Annual National Student Unmanned Aircraft Competition](https://www.aerialevolution.ca/annual-student-competition/).

The team is divided into 3 sections:
- Electrical: Focuses on power distribution, batteries, motors, sensors, hardware, wireless systems.
- Mechanical: Focuses on drone frame, mechanical payload, landing gear, aerodynamics, manufacturing.
- Software: Focuses on autonomous solutions, mission strategy, simulation, ground control software, data visualization and logging

## Repositories
There are 3 main repositories for software

| Repository | Description |
| :--- | :--- |
| [drone-os](https://github.com/umuas/drone-os) | The ROS2 workspace that runs onboard the drone and contains all the code required for core functionalities, including perception, mapping, and autonomous flight operations. |
| [ground-station](https://github.com/umuas/ground-station) | The ground station software that is used to communicate with drone-os. |
| [simulation](https://github.com/umuas/simulation) | Utils for simulating drone behaviour in Gazebo Harmonic with ROS2 Jazzy and ArduPilot SITL. |

## Future considerations

- Integrate Foxglove into ground-station.
- CI/CD for ROS.
- Repository for custom PCB designs.
- Split drone-os ROS2 packages into their own repositories.
