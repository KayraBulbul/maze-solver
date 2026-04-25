# maze-solver
Visual pathfinding playground. Generates mazes and animates DFS-based solving in a Tk canvas, with clean separation between model and render.

## How to run
Just run it like a normal python file using:
```python3 main.py```
You can change any of the variables named variables in `main.py` to whatever specs you'd like.
Also inside `main.py`, when the maze object is created the last number passed in is the seed. Changing the seed will output a different maze layout. Running the same seed will always generate the same maze layout.

## Planned Additions
- An actual GUI that allows you to pick the specs of the maze in-app.
- Different search algorithms that the user can pick with a time measurement.
- The ability to set two different algorithms to race against each other (Possibly even having the user to race an algorithm)
