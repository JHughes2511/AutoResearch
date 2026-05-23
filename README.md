# autoresearch

This project enables autonomous AI agents to conduct machine learning research overnight by automatically modifying and experimenting with training code.

## Core Concept

"Give an AI agent a small but real LLM training setup and let it experiment autonomously overnight. It modifies the code, trains for 5 minutes, checks if the result improved, keeps or discards, and repeats."

The system uses three key files: `prepare.py` (fixed data preparation), `train.py` (the file agents modify), and `program.md` (human-written agent instructions).

## Key Features

- **Fixed 5-minute training budget** ensures consistent experiment comparisons across different hardware setups
- **Single metric focus**: validation bits per byte (val_bpb), where lower scores indicate better performance
- **Simplified architecture** based on nanochat, running on a single NVIDIA GPU
- **Self-contained design** with minimal external dependencies

## Requirements

The project requires a NVIDIA GPU, Python 3.10+, and the uv package manager. Setup involves installing dependencies, preparing data, and running initial training experiments.

## Adaptability

The documentation includes recommendations for running on smaller compute platforms, such as using simpler datasets (TinyStories), reducing vocabulary size, decreasing sequence length, and adjusting model depth parameters.

Several community forks support macOS, Windows, and AMD hardware.
