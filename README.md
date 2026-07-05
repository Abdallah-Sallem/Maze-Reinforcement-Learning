# Reinforcement Learning Maze Navigation

This folder contains a small reinforcement learning example in [RL.py](RL.py) that trains a Q-learning agent to move a robot through a 10x10 maze.

## What the script does

- Defines a grid maze where `0` means a free cell and `1` means a wall.
- Starts the robot at `(0, 0)` and tries to reach the goal at `(9, 9)`.
- Trains a Q-table with the Q-learning update rule over 5,000 episodes.
- Uses an epsilon-greedy policy so the agent explores at first and gradually exploits what it has learned.
- Extracts the best path from the learned Q-table and plots it on the maze.
- Plots the reward trend across episodes to show training progress.

## Reward design

- `reward_step = -1` for each normal move.
- `reward_fire = -10` when the agent hits a wall or leaves the maze.
- `reward_goal = 50` when the agent reaches the target.

## Output

The image below shows the learned route through the maze.

![Reinforcement Learning: Robot Maze Navigation](maze_navigation.png)

## How to run

Run the script with Python and the required scientific packages installed:

```bash
python RL.py
```

## Notes

- The learned path can vary between runs because the agent uses random exploration.
- The generated figure is saved in this folder as [maze_navigation.png](maze_navigation.png).