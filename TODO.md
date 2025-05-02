* ~Handle timestamp generation in one place (so always agree)~
* ~Return detection results from models back to controller, and from controller back to the looper~
* ~Install the model controller in the server to run it asynchronously. Publish OSC on model detection results~
* Bug discovered: the camera numbers change.... Solution: camera setup maintains the connection to the cameras. Model setup assigns the cameras for the selected usages.