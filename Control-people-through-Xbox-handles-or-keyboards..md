You can freely control the walking and interaction of characters in the scene through the Xbox handle or keyboard.

[Demo video](https://youtu.be/KS-kuNXxAT0)

> If you want to avoid characters accidentally crossing or jumping on scene objects. Please use the [DynamicObstacle Component](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Dynamic-obstacle) to optimize the scene.

# Character movement
### Key description:
* Handle: The left joystick controls the movement direction of characters. "A": Interact with the scene and pick up objects. "B": place the object.
* Keyboard: arrow keys control the movement direction of characters, space bar: interact with the scene and pick up objects, and backspace key: place objects.

![image](https://github.com/user-attachments/assets/f1e8f4f1-008e-4f50-bb79-778842ff21cc)

* To enable the manual control function, please turn on "Is Enable".
### Description of other parameters:
* Auto Align: When interacting with the scene, the direction is automatically aligned with the anchor atom.
* Force stop timeline when start : When the character starts to move, the Timeline playback on the current character is forcibly turned off(If you need to deal with some logic of Timeline at the same time when you walk, please carefully consider whether to turn it on or not.).
* Call start/end trigger : Whether to call the trigger at the start or end.
* Close Invisible Colliders: Because of some atoms (such as empty atoms), it will have an invisible collider. This will interfere with the walking of the characters. When this switch is turned on, these invisible colliders in the scene will be turned off.
* Reverse y-axis: reverses the movement of the character's y-axis.

* Is Use Custom walkSpeed : Is it allowed to customize the walking speed?
* Custom walk speed : Custom walking speed (only valid when "Is Use Custom walkspeed" is enabled)
* Manual Rotate Speed : Character rotation speed.
* SlopLimit : The maximum angle of a character walking on a slope.