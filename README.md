# 🐾 Chorizo & PiDough: The Lost Star

### Two Robots. Two Teams. One Adventure.

**Houston City College | Applied AI & Robotics**  
**ITAI-2374: Robot Operating Systems & Platforms**  
**Collaborative Final Project | Groups 4 & 6 | Fall 2026**

## 🌟 Project Overview

**Chorizo** (Group 6) and **PiDough** (Group 4) are SunFounder PiDog robots developed through hands-on laboratories and a collaborative robotics project. The teams explored hardware assembly, calibration, expressive robotic behavior, computer vision, wireless communication, sensor-assisted search, and original storytelling.

The project combines two related but distinct efforts:

- **Chorizo's development journey:** robot assembly, hardware troubleshooting, movement demonstrations, camera tracking, audio interactions, and the creation of a supervised story rehearsal.
- **Cooperative PiDog search:** experimental controllers designed for two robots to communicate over Wi-Fi, search for a visual marker, and react to recognition. Additional versions explore sound-based homing, ArUco markers, IMU navigation, and other options.

The original eight-scene story, *Chorizo & PiDough: The Lost Star*, provides a narrative framework for these technical experiments. The repository does **not** establish that the complete story was performed autonomously.

## Final Project Video

[Watch Chorizo and PiDough: The Lost Star – Final Project Compilation](Videos/Chorizo_and_PiDough_Final_Project_Compilation_GitHub.mp4)

The final project compilation presents the development,
technical details, and demonstrations of Chorizo and PiDough,
highlighting the individual and collaborative accomplishments
of Groups 4 and 6 throughout the semester.

## 🐕 Meet the Robots

### Chorizo — Group 6

From Raspberry Pi configuration and servo assembly to locomotion, camera tracking, and voice/LLM lab activities, Chorizo's development documents the progression of a robotics semester. The team also encountered and resolved a major hardware issue by replacing a malfunctioning Raspberry Pi.

[Read Chorizo's development report](Documentation/Chorizo_Group6_Final_Development_Report.docx) · [View photographs](Images/Chorizo/) · [Watch individual demos](Videos/Chorizo%20Individual/)

![Chorizo assembly and hardware wiring](Images/Chorizo/Lab03-04_Chorizo_Chassis_and_Wiring.jpeg)

### PiDough — Group 4

PiDough is a partner in the cooperative search experiments, which bring together camera perception, peer-to-peer messaging, motion, and experimental sound localization. The scripts are intended to run on both PiDogs, with specific roles assigned according to the controller version.

[Explore the cooperative controllers](Scripts/README.md) · [Watch collaborative trials](Videos/Collaborative%20Videos/)

## 🤝 Cooperative Search

The controllers use UDP messages to coordinate two PiDogs on a local network. The baseline approach looks for a pink marker with camera-based color filtering and stable detections. Other versions add or explore acoustic homing, target verification, marker-based identity, navigation, and browser monitoring.

**Important version difference:** The current [`cooperative_pidog_v4_5.py`](Scripts/cooperative_pidog_v4_5.py) uses an acoustic beacon and stable pink detection to trigger a **lie-down and howl** behavior. It does **not** use ultrasonic collision sensing. The separate [`cooperative_pidog_ArUcoMarker_v4_5.py`](Scripts/cooperative_pidog_ArUcoMarker_v4_5.py) implements a different, broader experimental set of options, including ArUco markers and ultrasonic gating. Consult the matching documentation for the version you run.

These are supervised experimental robotics controllers. Successful detection clips and failed trials are both part of the testing record. Neither reliable rendezvous nor collision-free movement is guaranteed.

## 📖 The Lost Star

One quiet evening, a fallen star appears outside the workshop. Chorizo and PiDough try to help it recover its lost sparkle through play, exploration, teamwork, and dance.

| Scene | Title |
|---|---|
| 1 | A Very Quiet Evening |
| 2 | The Unexpected Visitor |
| 3 | The Ball Experiment |
| 4 | The World's Worst Hiding Place |
| 5 | Follow the Leader |
| 6 | The Missing Beat |
| 7 | The Starlight Dance |
| 8 | A Sparkle Shared |

The hide-and-seek scene connects most directly to the cooperative detection experiments. The story rehearsal was conceived as a separate, operator-cued performance; **its Python rehearsal file is not currently committed in this repository**.

[Read the story and combined project description](Story/README.md)

## 📁 Repository Guide

```text
PiDog-Robot-OS-Platform-2374/
├── Documentation/
│   ├── README.md
│   └── Chorizo_Group6_Final_Development_Report.docx
├── Images/
│   ├── README.md
│   ├── Chorizo/                  # assembly photos + technical screenshots
│   └── PiDough/                  # placeholder
├── Presentation/
│   ├── README.md
│   └── ITAI2374_Final_Project_Group4_Group6.pptx
├── Scripts/
│   ├── README.md                 # detailed v4.5 setup and controller behavior
│   ├── pidog_cooperative_scripts_readme.md
│   ├── cooperative_pidog_v4_2.py
│   ├── cooperative_pidog_v4_5.py
│   └── cooperative_pidog_ArUcoMarker_v4_5.py
├── Story/
│   ├── README.md
│   └── Chorizo&PiDough/
│       └── ITAI_2374_Final_Project_Group4_Group6.docx
├── Videos/
│   ├── README.md
│   ├── Chorizo Individual/      # nine individual demo videos
│   ├── Collaborative Videos/   # six cooperative test recordings
│   └── Chorizo_and_PiDough_Final_Project_Compilation_GitHub.mp4
├── .gitignore
├── LICENSE
└── README.md
```

| Location | Contents |
|---|---|
| [Documentation](Documentation/README.md) | Group 6 development report and related material |
| [Images](Images/README.md) | Assembly photographs and terminal screenshots |
| [Presentation](Presentation/README.md) | Final project PowerPoint |
| [Scripts](Scripts/README.md) | Python controllers, setup instructions, and limitations |
| [Story](Story/README.md) | Narrative outline and combined final report |
| [Videos](Videos/README.md) | Final project compilation, individual demonstrations, and collaborative test footage |

## ⚙️ Hardware and Software

The project uses two SunFounder PiDog robots with Raspberry Pi 5 computers, servos, cameras, wireless networking, and platform sensors. The documented technologies include Python, the SunFounder PiDog library, OpenCV, Picamera2/Vilib (depending on the script), UDP networking, and robot-control utilities. Optional controller modes use sound direction, IMU, ultrasonic sensing, and ArUco markers.

**To run a controller:** start with the existing [Scripts/README.md](Scripts/README.md). Its commands and requirements apply specifically to `cooperative_pidog_v4_5.py`; the [alternative-feature guide](Scripts/pidog_cooperative_scripts_readme.md) covers the ArUco-capable controller. Do not assume the flags and behavior are interchangeable between versions.

## 🧪 Testing and Limitations

The repository includes recordings labeled as successful and failed detection trials, plus individual Chorizo demonstrations. Some features were tested in the classroom; other capabilities were documented from source or remain experimental. In particular:

- Color-marker detection can confuse similarly colored objects with a robot.
- Sound localization can be affected by environmental noise and reflections.
- Dead-reckoning and IMU turn estimates can drift.
- The base v4.5 cooperative controller has **no ultrasonic obstacle avoidance**.
- The story rehearsal is not connected to a fully autonomous eight-scene performance in this repository.

Use both robots only under close supervision in a clear, level area. For version-specific cautions, read the [technical README](Scripts/README.md).

## 🎓 Acknowledgments

This is a collaborative academic project by Groups 4 and 6 at Houston City College. It builds on SunFounder's PiDog hardware, SDK, documentation, and example programs. The cooperative controller's documentation credits Stuart Fairchild and notes LLM-assisted coding. See the source files and their respective README files for implementation details and attribution.

*Two robots. Two teams. One little star.* ⭐
