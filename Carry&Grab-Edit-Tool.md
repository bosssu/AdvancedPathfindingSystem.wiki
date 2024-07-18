![image](https://github.com/user-attachments/assets/38f9aab2-4c24-473e-afbb-32434e63ca55)
![image](https://github.com/user-attachments/assets/6865ffb3-4787-4988-be8b-edfa80a38832)
![image](https://github.com/user-attachments/assets/880e1454-92ae-45b5-b4a9-50e7cdeee7f4)

This module can make the characters have higher flexibility during walking. You can switch on and off the joints of the characters you need to synchronize in real time (so that you can better control the behavior of the characters when they walk, for example, you can control the characters to play some set animations when they walk through Timeline. ）。 Or modify the offset of each joint from the original animation.


* Skeleton Scale: Skeleton scale, if your character is not the standard size, you may need to adjust this value appropriately.
* Synchronous joint preset: the preset of joint point synchronous switch. The default includes the following presets:

![image](https://github.com/user-attachments/assets/3c76aaaa-f045-42c6-8bbc-65eeca2d92c6)

1. All: All joints are controlled by walking animation. When a character walks, you can't control the movement of joints.

2. GameDefault: The joints that characters open by default are all controlled by walking animation.

3. Free Hand: You can control your hands freely when you walk.

4. Free Up Leg: When walking, you can freely control all nodes above your legs.

5. Free All: When walking, you can freely control all the nodes of the character.

You can define your own preset through the parameters and functions below. Your own preset will also be displayed in "Synchronous joint preset".

* PresetName: the name of the custom preset.
* Save Joints Preset: Save as a custom preset.

* Joints: node selection.
* Enable synchronization of control: defines whether this node is controlled by walking animation.
* Joinsmirror: Perform the same operation on the mirror node (for example, left hand and right hand).

* Offset X(Y,Z): node displacement offset.
* Rot Offset X(Y,Z): node rotation offset.

For actual use, please refer to the video below:


