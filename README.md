# Democracy 4 PPO Agent

An experimental reinforcement learning project that trains a game-playing agent for Democracy 4 using Proximal Policy Optimization (PPO).

## Approach

- **Learning:** PPO trains the agent to select actions in the game environment.
- **Computer vision:** OpenCV template matching helps identify game interface elements.
- **Interaction:** PyAutoGUI enables the agent to interact with the game through its graphical interface.

## Running the project

The project interacts with a graphical game session rather than a standard headless Gym environment. A compatible Democracy 4 installation and desktop session are required for live game interaction. Screen-dependent template matching may require adjustment for different resolutions or interface layouts.

## Scope and limitations

This is an experimental game automation and reinforcement learning project. No benchmark performance or cross-platform compatibility is claimed here. The game itself is not part of this repository.
