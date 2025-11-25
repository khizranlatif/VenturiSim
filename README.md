# VenturiSim
A lightweight robotics simulation engine designed for rapid prototyping, education, and algorithm visualization. Built to give students an intuitive sandbox for kinematics, path-planning, sensors, and robot control.
Robotics Simulation Engine (Early Prototype)

A modular, lightweight robotics simulation engine designed for education, rapid prototyping, and algorithm visualization.
Built with a focus on robot manipulators, path planning, sensor simulation, and interactive environments, this project aims to bridge the gap between beginner-friendly robotics tools and professional-grade simulation platforms.

⚠️ Status: Early prototype. Actively under development. Core systems are being built week-by-week.

🚀 Project Vision

This project explores how far a single student can push the boundaries of accessible robotics simulation.
The long-term goal is to evolve this into a scalable simulation tool capable of real-world engineering workflows, including:

Multi-joint robotic arms

Automated path planners

Inverse/forward kinematics

Sensor models (LIDAR, ultrasonic, camera stubs)

Collisions and basic physics

Customizable robot “prefabs”

Editable 3D environments

Real-time code execution

This repo represents the first version, built in ~60 days, focused on education and visual interaction.

📦 Features (Current & Upcoming)

Basic project structure

Core simulation loop

UI mockups

Simple 3D scene

Basic robotic arm model (placeholder)

Forward kinematics

Inverse kinematics (CCD / Jacobian-based)

Manipulator control UI

Object spawning & environment editor

Path visualization

Collision detection

Physics constraints

Sensor simulation (raycasting-based)

Custom robot importer

Export student code → run in simulator

Full environment save/load

🛠️ Tech Stack

Unity 2022+ (engine + 3D scene + physics)

C# (core logic, kinematics, UI)

GitHub (version control + project tracking)

Blender (optional; for custom robot models)

ChatGPT / Copilot (optional; for code scaffolding)

📁 Project Structure
VenturiSim/
│
├── Assets/
│   ├── Scripts/          # Kinematics, controllers, utilities
│   ├── Models/           # Robot arm, environment objects
│   ├── UI/               # Buttons, sliders, panels
│   └── Scenes/           # Main sandbox scene
│
├── Docs/                 # Notes, math, diagrams
│
└── README.md             # You are here

📚 Learning Resources (What I'm Using)
Robotics & Kinematics

“Modern Robotics” – Kevin Lynch (free online)

Introduction to Kinematics (MIT OCW 2.12)

Unity DOTS Physics Samples

Unity Engine

Unity Learn (official)

Brackeys (YouTube)

Freya Holmér (math for game dev)

C#

Microsoft C# Documentation

“C# in a Nutshell” (book)


📈 Development Roadmap
Phase	Duration	Goals
Week 1	Setup	Unity project, repo, basic scene, placeholder arm
Week 2–3	Core Systems	FK, IK, robot controller
Week 4	Interactivity	UI, object spawn, manip controls
Week 5–6	Advanced Features	Sensors, basic physics, path planning
Week 7–8	Polish	Demo video, bugfixes, documentation
📹 Demo Video (Week 7–8) {currently prototyping, may need refactoring later)

A short showcase for portfolio/MIT application:

manipulate robotic arm

run IK solver

spawn objects

show simple environment interaction

time-lapse of development progress


🤝 Contribution

This project is currently solo-developed.
Issues and feature suggestions are welcome.
