
![image](https://github.com/user-attachments/assets/b2421d91-f639-4d70-b2e6-be7aacdc8aa2)
![image](https://github.com/user-attachments/assets/6cd7c74f-5e9b-4790-8e41-4fa48b5135b4)



# General function
* Is Sync: Whether to turn on pathfinding.
* Is Debug: whether to turn on the debugging option, after turning on, you can press "Alt+Middle mouse button(_For ordinary atoms, the shortcut key is Ctrl+Middle mouse button._)" to instantly set the target position of 
 the character as the position clicked by the mouse.
* Is Auto Back To Idle: whether the character automatically returns to standby animation after walking. 
* Is Draw Navgate Path: whether to draw the path line of the person navigating to the destination.
* Activate the necessary control nodes: activate all the default character Controller.

* Choose Custom Animation Presets: Load a custom animation preset package. The package is ".assetbundle".
> [How to make a custom animation preset package](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Custom-Animation)
* Animation Presets : Select the walking preset of the current character.When you load a custom animation preset, a new preset will be automatically added here to provide a choice.
* Move Animation Play Speed : Adjust the playback speed of walking animation.
* Target Atom: Fill in the complete uid of the target atom in the scene (ctrl+c direct copy is recommended). It is possible to realize that the character moves to the position of the atom and automatically follows the atom.
> (Important)If you need people to move to the target atom or target coordinates, you should not only set the atom name or coordinates. You also need to call "Start Move”Action to make the characters start moving.Otherwise, the characters will not react.
* Point: the coordinates of the target point.
> (Important)If you need people to move to the target atom or target coordinates, you should not only set the atom name or coordinates. You also need to call "Start Move”Action to make the characters start moving.Otherwise, the characters will not react.

* Move To Target Atom: move to the specified atomic position.
* Stop Agent: stop navigation.
* Reset To Begin Point: move the character to the initial position.
* Realign the skeleton to the person :
This function is mainly used to move the navigation agent to a user-defined location (otherwise you will find that once you start synchronization, people will always be pulled back to the original agent's location). [Please watch this video to better understand its function](https://youtu.be/hajm3O51Ta4).

# Automatically follow the target atom

![image](https://github.com/user-attachments/assets/61cb6e53-e421-4002-bcb5-e786d00c5591)

* Is Enable Track: turns on the following of the target atom.
* Use agent remaining distance: whether the stopping distance is based on the remaining distance on the navigation path. Cancel means to directly use the linear distance between the character and the target atom on the XZ plane.
* Track Stop Distance: the stop distance when following the motion of atoms.