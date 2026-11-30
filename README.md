# 🐾 Chorizo & PiDough: The Lost Star

### Two Robots. Two Teams. One Adventure.

**Houston City College | Applied AI & Robotics**  
**ITAI-2374: Robot Operating Systems & Platforms**  
**Collaborative Final Project | Groups 4 & 6**

---

## 🌟 About the Project

What happens when two teams, two robotic dogs, and two different approaches to robotics come together?

Meet **Chorizo and PiDough**, two SunFounder PiDog robots brought together through a collaborative project exploring robotic behavior, computer vision, sensor integration, communication, and creative storytelling.

Each team approached robotics from a different perspective. Chorizo's development focused on expressive movements and storytelling, while PiDough's development explored perception, search, and navigation.

Together, these approaches inspired *Chorizo and PiDough: The Lost Star*, an original story that connects robotics technology with character-driven entertainment.

Our objective was to explore not only what robots can do independently, but also what they can accomplish together.

---

## 🐕 Meet Chorizo (Group 6)

### Robotic Behavior, Movement & Storytelling

Chorizo is thoughtful, curious, and a little cautious. His personality is expressed through programmed movements, gestures, and reactions.

Chorizo's development focused on creating a structured robotic performance using Python and the SunFounder PiDog library.

### Features

- Programmable movement sequences
- Expressive head and body movements
- Sitting and standing posture transitions
- Head nodding and shaking
- Tail wagging
- Scene-based choreography
- Supervised performance control
- Error handling and shutdown procedures

### Story Rehearsal Program

The `chorizo_lost_star_rehearsal.py` program organizes the original story into eight scenes, each containing narration, movement commands, and performance cues.

The operator controls the performance through the terminal, allowing movements to be tested individually and coordinated with narration, props, and PiDough's actions.

| Command | Function |
|---|---|
| `y` | Initialize Chorizo |
| Enter | Execute the next performance cue |
| `s` | Skip the current cue |
| `q` | Request program shutdown |
| Ctrl+C | Interrupt the program |

The rehearsal uses stationary movements to reduce movement-related risks while the full performance is being developed.

### Development and Debugging

During development, compatibility issues were identified between the rehearsal program and the installed SunFounder PiDog library.

Corrections included:

- Updating `Postures` to `Posetures`.
- Updating `change_posture()` to `change_poseture()`.
- Adding `flow.stop()` to the shutdown procedure.
- Preserving the original eight-scene performance structure.

The corrected rehearsal program passed syntax validation and reached its first interactive performance cue during hardware testing.

---

## 🐕 Meet PiDough (Group 4)

### Computer Vision, Sensor Integration & Autonomous Search

PiDough is playful, confident, and adventurous. His technical development explores how a robot can perceive its surroundings, locate another robot, and respond to environmental information.

The cooperative search system developed for the project allows both PiDogs to search for and identify each other using visual markers, sound, navigation sensors, and wireless communication.

### Features

- OpenCV-based color detection
- HSV color filtering
- Contour detection
- Sound direction sensing
- Ultrasonic distance measurement
- IMU-based navigation
- ArUco marker identification
- Wireless robot-to-robot communication
- Target confirmation
- Coordinated approach behavior

### Visual Search

Each robot wears a pink visual marker that can be detected by the other robot's camera.

The vision system converts camera frames into HSV color space, isolates pink pixels, and identifies the largest matching contour.

Detection must remain consistent across five consecutive frames before the robot accepts the target.

### Sound-Based Search

When approach mode is enabled, one robot sends a wireless call message requesting the other robot to bark.

The sound direction sensor estimates the direction of the bark, allowing the searching robot to turn toward the sound and check its camera for visual confirmation.

Sound-based localization remains an area requiring additional testing.

### IMU-Based Navigation

The navigation mode uses gyroscope readings and estimated step distances to track the robot's relative movement.

The search area is divided into twelve 30-degree sectors, allowing the robot to systematically explore its surroundings.

The system also incorporates:

- Gyroscope calibration
- Turn-step calibration
- Estimated travel distance
- Search-sector tracking
- Temporary memory of the last detected target

### ArUco Marker Detection

An alternative identification mode uses printed ArUco markers rather than colored sticky notes.

Each robot receives a unique marker ID, allowing the system to distinguish between the two robots and estimate distance based on marker size.

This mode was developed as an alternative to color detection and requires further physical testing.

---

## 🤝 How Chorizo and PiDough Came Together

The collaboration between Groups 4 and 6 brought together two complementary areas of robotics.

| Chorizo | PiDough |
|---|---|
| Expressive robotic behavior | Environmental perception |
| Programmed movement | Computer vision |
| Storytelling | Sensor-based search |
| Performance choreography | Navigation |
| Supervised execution | Autonomous behavior |

Rather than presenting two unrelated robotic demonstrations, we created a shared narrative in which both approaches could contribute to a single experience.

Chorizo's programmed performance provides the structure of the story, while the cooperative search system provides a technical foundation for robot interaction.

### Cooperative PiDogs: Finding Each Other by Sound and Sight

The cooperative search system is designed to allow both robots to locate, identify, and respond to each other.

The robots communicate over Wi-Fi using UDP messages.

The system incorporates:

- Heartbeat messages approximately five times per second.
- Communication-loss handling after approximately three seconds.
- Stop messages during shutdown.
- Visual target detection and confirmation.
- Sound-based approach behavior.
- Ultrasonic distance checks.
- Optional coordinated approach behavior.

The ultrasonic sensor is used to prevent forward movement when an obstacle is detected within approximately 15 centimeters. This provides an additional safety measure but does not guarantee collision avoidance.

### System Architecture

```mermaid
flowchart TD
    A[Chorizo] <-->|Wi-Fi / UDP| B[PiDough]
    A --> C[Movement and Storytelling]
    B --> D[Perception and Navigation]
    C --> E[Collaborative Performance]
    D --> E
    E --> F[The Lost Star]
```

---

## 📖 Chorizo and PiDough: The Lost Star

In a little workshop filled with wires, wheels, and wonderful inventions lived two robot dogs.

Chorizo enjoyed solving problems and peaceful evenings.

PiDough enjoyed making sure peaceful evenings never lasted very long.

One evening, a little silver star fell from the sky. It had lost its sparkle and could no longer find its way home.

The two robot dogs set out to help their unexpected visitor. Through games, exploration, teamwork, and a little dancing, they discover that the star has lost something more important than its light: its rhythm.

Together, they help the little star shine again.

### Story Scenes

| Scene | Title | Robotics Concept |
|---|---|---|
| 1 | A Very Quiet Evening | Expressive movements and character introduction |
| 2 | The Unexpected Visitor | Posture changes and reactions |
| 3 | The Ball Experiment | Programmed reactions to physical props |
| 4 | The World's Worst Hiding Place | Robot search and identification |
| 5 | Follow the Leader | Movement imitation and turn-taking |
| 6 | The Missing Beat | Alternating movement sequences |
| 7 | The Starlight Dance | Coordinated choreography |
| 8 | A Sparkle Shared | Final expressive movements |

### Connecting the Story to Robotics

The fourth scene, *The World's Worst Hiding Place*, provides the strongest connection between the two technical projects.

PiDough hides while Chorizo searches. PiDough eventually barks, revealing his location.

This scene was designed to connect with the cooperative search system, where one robot requests a sound response from the other and uses sound direction and visual information to locate it.

The current rehearsal represents these moments through supervised movement cues. Future integration would allow the autonomous search system to execute the scene directly.

---

## ⚙️ Hardware & Technologies

### Hardware

| Component | Purpose |
|---|---|
| SunFounder PiDog × 2 | Robotic platforms |
| Raspberry Pi 5 × 2 | Onboard processing |
| Camera | Visual detection and identification |
| Sound direction sensor | Sound localization |
| Ultrasonic sensor | Distance measurement |
| IMU / Gyroscope | Relative heading estimation |
| Servo motors | Movement and posture control |
| RGB light bar | Visual feedback and identification |
| Speaker | Barking, howling, and audio feedback |

### Software

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| SunFounder PiDog SDK | Hardware and movement control |
| OpenCV | Computer vision |
| Picamera2 | Camera integration |
| HSV color filtering | Visual target detection |
| ArUco | Marker-based identification |
| UDP sockets | Robot-to-robot communication |
| Threading | Concurrent operations |
| SSH | Remote access and program execution |
| Git & GitHub | Version control and documentation |

---

## 💻 Source Code

### Chorizo

| Program | Description |
|---|---|
| `chorizo_lost_star_rehearsal.py` | Corrected eight-scene supervised rehearsal program |
| Original rehearsal version | Initial development version retained for comparison |

### PiDough & Cooperative Search

The cooperative search program contains the visual search, sound localization, navigation, identification, and communication features described in this repository.

The final program filename and execution instructions will be documented alongside the source code.

---

## 📁 Repository Structure

```text
PiDog-AI-Robotics/
├── README.md
├── chorizo/
│   └── chorizo_lost_star_rehearsal.py
├── pidough/
├── collaborative/
├── docs/
│   ├── story/
│   ├── final_report/
│   └── presentation/
├── media/
│   ├── images/
│   └── videos/
└── .gitignore
```

This structure separates the individual development work from the collaborative project while keeping all documentation and demonstrations accessible in one repository.

---

## 🚀 Running Chorizo's Rehearsal

### Requirements

- Raspberry Pi with the SunFounder PiDog environment configured
- Python
- SunFounder PiDog Python library
- SSH access or direct terminal access
- Clear, stable performance area

### Execution

Transfer the corrected rehearsal program to the PiDog's examples directory.

```bash
cd ~/pidog/examples
python3 chorizo_lost_star_rehearsal.py
```

Enter `y` when prompted to initialize the robot.

Press Enter to advance through the performance cues.

The rehearsal program does not require an OpenAI API key, OpenClaw, or an external AI service.

---

## 🧪 Development & Testing

| Feature | Development Status |
|---|---|
| Eight-scene story | Completed |
| Chorizo rehearsal program | Developed |
| Python syntax validation | Passed |
| PiDog library compatibility corrections | Implemented |
| Interactive rehearsal initialization | Tested |
| Complete rehearsal hardware validation | Further verification required |
| Color-based robot detection | Implemented |
| UDP communication | Implemented |
| Ultrasonic distance checks | Implemented |
| Sound-based search | Requires further testing |
| IMU-based navigation | Requires further calibration |
| ArUco marker detection | Developed; physical testing pending |
| Autonomous story integration | Planned |
| Automatic synchronized choreography | Planned |
| Independent spoken dialogue | Planned |

---

## 🎬 Project Demonstrations

The final project documentation includes individual-group demonstrations and the collaborative robotics performance.

### Chorizo

Individual robotic movement and behavior demonstrations.

### PiDough

Computer vision, sensor integration, and search demonstrations.

### Chorizo & PiDough

Collaborative performance of *The Lost Star*.

Video links will be added when the final recordings are organized.

---

## 📚 Project Documentation

The repository is intended to include:

- Complete Python source code
- Original story and performance script
- Individual-group project descriptions
- Collaborative final project report
- Hardware and sensor documentation
- Final PowerPoint presentation
- Project demonstration videos
- Development and testing records

---

## 🔮 Limitations & Future Development

This project establishes a foundation for combining autonomous robotic behavior with creative performance.

Current limitations include:

- Gyroscope drift and estimated step distances.
- Potential false detections from similarly colored objects.
- Inconsistent sound-direction detection.
- Additional navigation calibration requirements.
- Incomplete integration between autonomous search and story execution.

Future development opportunities include:

- Improving sound localization.
- Validating ArUco identification on both robots.
- Refining IMU-based navigation.
- Integrating autonomous search into the hide-and-seek scene.
- Developing automatic two-robot synchronization.
- Integrating Piper text-to-speech for independent character dialogue.
- Creating a fully automated storytelling performance.

---

## 🎓 Academic Context

**Institution:** Houston City College  
**Program:** Applied AI & Robotics  
**Course:** ITAI-2374: Robot Operating Systems & Platforms  
**Project:** Collaborative Final Project  
**Teams:** Group 4 & Group 6  
**Semester:** Fall 2026

---

## 🙏 Acknowledgments

This project builds upon SunFounder's PiDog software library, hardware platform, and example programs.

The teams extended these foundations through custom Python programming, robotic behavior development, computer vision, sensor integration, networking, and original storytelling.

---

## ⭐ Final Thoughts

Chorizo and PiDough began as two robotic dogs with different personalities and technical capabilities.

Through collaboration, they became part of a shared adventure that demonstrates how robotics can bring together programming, perception, communication, creativity, and teamwork.

*Two robots. Two teams. One little star.*

🐕 ⭐ 🐕
