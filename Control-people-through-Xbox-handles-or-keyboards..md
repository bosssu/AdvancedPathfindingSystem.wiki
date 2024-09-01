You can freely control the walking and interaction of characters in the scene through the Xbox handle or keyboard.

# Character movement
### Key description:
* Handle: The left joystick controls the movement direction of characters. "A": Interact with the scene and pick up objects. "B": place the object.
* Keyboard: arrow keys control the movement direction of characters, space bar: interact with the scene and pick up objects, and backspace key: place objects.

![1725150959618](https://github.com/user-attachments/assets/9ed0dad7-e68f-420b-993b-22fdaa3dba1b)

* To enable the manual control function, please turn on "Is Enable".
### Description of other parameters:
* Auto Align: When interacting with the scene, the direction is automatically aligned with the anchor atom.
* Close Invisible Colliders: Because of some atoms (such as empty atoms), it will have an invisible collider. This will interfere with the walking of the characters. When this switch is turned on, these invisible colliders in the scene will be turned off.
* Reverse y-axis: reverses the movement of the character's y-axis.

# Scene interaction:
In order to realize the interaction between characters and scenes, we need to add an empty atom as the agent of interaction.
This empty atom needs to be named in a specific format: "Interactive| Interactive enters animation (If not, fill in None.)| Interactive returns animation (If not, fill in None.)| Trigger distance | Agent identification"
For example, "Interactive|None|None|0.5|ChangeClothSelect1" means that this is an interactive point and there is no related interactive animation. The trigger distance is 0.5 meters. Identified as ChangeClothSelect1.

* In addition, you can add "TriggerSetter.cslist" to this proxy atom, so that when you interact, you can configure many useful triggers to realize your ideas more conveniently.

![1725189055463](https://github.com/user-attachments/assets/a68c85b8-0712-4804-b06d-d0c38ec08b64)
