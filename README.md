# Roguelike proc-gen demo with FOV and renderer toggleable between top-down and isometric mode:

TO SET UP VIRTUAL PYGAME-CE ENVIRONMENT TO RUN GAME ON LINUX:
1. clone the repo, cd into the project directory, and run the following commands:
2. make sure python 3 is installed on your system
3. python3 venv .venv
4. source .venv/bin/activate
5. python -m pip install --upgrade pip
6. pip install pygame-ce

TO RUN THE GAME FROM PROJECT DIRECTORY, RUN THE FOLLOWING COMMANDS:
1. source .venv/bin/activate
2. python main.py

TO DEACTIVATE VIRTUAL ENVIRONMENT WHEN DONE, RUN THIS COMMAND:
1. deactivate

DESCRIPTION:
This is a pygame-ce demo for a roguelike game that has a procedural dungeon generator, A* pathfinding, FOV using a technique called shadowcasting (similar to raycasting, but optimized for top-down tile-based games), and has a custom renderer that can toggle between displaying graphics in top-down or isometric view.
Dungeons consist of a large world of procedurally-generated rooms that are connected by corridors. Small rooms are randomly assigned interior templates and large rooms are subdivided to contain random wall patterns to be like ruins.

CONTROLS:
1. click on floor tiles to move to them (can only move in top-down mode currently)
2. click on (or past) door to open it
3. press 'm' key to toggle between top-down and isometric rendering mode
4. press 'q' key to close the demo
