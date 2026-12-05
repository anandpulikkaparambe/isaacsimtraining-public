# UR5e reach-and-grasp RL in NVIDIA Isaac Sim

A reinforcement-learning environment for a **UR5e + Robotiq 2F-140** reach-and-grasp task, built directly on the Isaac Sim Python API. It replaced an earlier ROS 2 + Gazebo + MoveIt 2 training stack: same robot, same task and reward design, different simulator.

## What I did
- Converted the real UR5e + Robotiq-140 description (xacro → URDF → USD) and verified it loads and steps correctly in Isaac Sim 5.1.
- Ported the observation space (23-dim), action space (6 joint deltas + gripper), potential-based reward shaping and success-rate curriculum term-for-term from the Gazebo project.
- Trained SAC with parallel Isaac Sim processes (`SubprocVecEnv`) and set up headless training on rented Vast.ai GPU instances.
- Debugged simulator problems: physically unstable behaviour in Isaac Sim 6.0 (pinned to 5.1 in its own Python 3.11 venv) and a silent crash caused by TensorBoard in the same process.

## Tech
NVIDIA Isaac Sim · Python · Stable-Baselines3 (SAC/PPO) · Gymnasium · USD · Vast.ai

This environment was the basis of the training in my master's thesis (see **finalthesis-public**).

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
