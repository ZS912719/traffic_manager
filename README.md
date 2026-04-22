# Smart Traffic Management System

## Overview
This project implements a dynamic urban traffic simulation system where autonomous vehicles navigate a city grid while adhering to traffic rules and responding to real-time environmental changes. It was developed as part of the SLE1606 ECUE IA: Planification course (L3 AI 2024-2025) at Université Côte d'Azur.

The primary objective of the project is to deliver a scalable, modular traffic simulation platform that integrates intelligent autonomous agents (vehicles) with adaptive signal control mechanisms (intersections) to optimize city traffic flow.

## Core Features & Implementation Details

### 1. Autonomous Vehicles (BDI Architecture)
Vehicles are modeled as intelligent agents using a **Belief-Desire-Intention (BDI)** architecture:
* **BeliefBase**: Allows vehicles to perceive their environment (e.g., current location, destination, traffic light colors, road congestion).
* **Desires**: Vehicles evaluate their goals based on their beliefs using modular logical expressions (`And`, `Or`, `EqualsExpression`, `GreaterThanExpression`). Supported desires include:
    * `FinishTripDesire`
    * `GoAtGreenDesire`
    * `StopAtRedDesire`
* **IntentionExecutor**: Translates activated desires into concrete plans and state transitions (`DRIVING`, `WAITING`, `PARKED`).
* **Dynamic Routing**: Vehicles optimize their routes using **Dijkstra's Algorithm**. The path weight (passibility) is dynamically calculated based on edge distance and real-time congestion levels (Formula: `distance * 1.5 ^ congestion`).

### 2. Smart Intersections (MDP & Q-Learning)
Traffic lights are managed as a **Markov Decision Process (MDP)** using a finite state machine:
* **States**: Various combinations of traffic light colors (e.g., Green/Red, Orange/Red).
* **Reinforcement Learning**: Intersections employ **Q-Learning** to dynamically adjust phases based on live traffic data.
* **Reward System**: The model rewards throughput (e.g., +10 points for vehicles passing a green light) and penalizes accumulated waiting times of vehicles at the intersection.

### 3. Synchronized Environment
* **Grid Network**: A directed multigraph representing a city grid. Edges maintain real-time congestion metrics based on vehicle presence.
* **Global Timer**: A central Swing `Timer` orchestrates a synchronized global "tic" (every 100ms), triggering updates across the `GraphMap`, `Vehicle`, and `Intersection` components.
* **Batch Creation**: Automated continuous generation of vehicles with randomized origins, destinations, and speed profiles.

## Technologies & Frameworks
* **Language**: Java 17
* **Build Tool**: Maven
* **Graph Visualization**: [GraphStream](https://graphstream-project.org/) (`gs-core` v1.3, `gs-ui` v1.3)
* **Concurrency & Events**: Standard Java Swing Timer / ActionListeners

## Prerequisites and Installation
To run this project, ensure you have **Java 17** and **Maven** installed on your machine.

1. Clone the repository.
2. Resolve dependencies using Maven:
   ```bash
   mvn clean install
   ```
3. Execute the simulation by running the main class:
  ```bash
  mvn exec:java -Dexec.mainClass="org.ravioles.Main"
  ```
  *(Alternatively, run Main.java directly from your IDE).*
## Project Structure
  ```
  src/main/java/org/ravioles/
  ├── agents/             # Vehicle logic, Dijkstra calculator
  │   ├── beliefs/        # BDI - Belief base
  │   ├── desires/        # BDI - Desires and goal evaluations
  │   └── intentions/     # BDI - Action execution plans
  ├── interpretors/       # Logical expressions for BDI condition checking
  ├── utils/              # Helper classes (e.g., VehicleBatchCreator)
  ├── GraphMap.java       # Environment and core graph definitions
  ├── Intersection.java   # MDP-based traffic light controller
  └── Main.java           # Application entry point and simulation setup
  ```
## Author
- ZHAO Shengxun - Université Côte d'Azur
