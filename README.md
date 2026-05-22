# Fraymus Core System

Main Fraymus system with core applications and full dependency stack.

## Core Applications

- **FraymusApp** - Main application entry point
- **FraymusConvergence** - Neuro-Symbolic CLI
- **FraymusPrime** - Interactive Console (The Ignition)
- **FraymusConsole** - Command Deck with Uplink Protocol
- **FraynixBoot** - Complete Self-Contained Digital Organism
- **FraynixOrganism** - Complete unified daemon (The Central Nervous System)

## Dependencies

- LWJGL 3.3.3 (OpenGL, GLFW, STB)
- ImGui Java 1.86.11
- JOML 1.10.5
- MongoDB Driver 4.11.1
- Ollama4j 1.1.0
- Apache PDFBox 3.0.3
- Jackson/Gson JSON processing
- Java-WebSocket 1.5.7

## Build

```bash
cd Asset-Manager
./gradlew build
```

## Run Core Apps

```bash
./gradlew run                    # Run FraymusApp
./gradlew runConvergence         # Run Fraymus Convergence
./gradlew runPrime               # Run Fraymus Prime
./gradlew runConsole             # Run Fraymus Console
./gradlew bootFraynix            # Boot Fraynix OS
./gradlew runOrganism            # Run Fraynix Organism
```

## Requirements

- Java 21
- Gradle 9.2+
- Ollama (for LLM integration)
- MongoDB (optional, for persistence)
