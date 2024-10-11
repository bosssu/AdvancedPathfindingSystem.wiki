![image](https://github.com/user-attachments/assets/638e9c3f-4e3a-4226-8098-3fb4d6d2f631)

[Video for custom node when walking](https://youtu.be/2h6ns5trhXE)

[About Presets](https://youtu.be/btBluxX2M6I)

This module allows characters to have greater flexibility during walking. You can toggle in real-time the joints of the character that you need to synchronize (this way, you can better control the character's behavior during walking, for example, you can control the character to play certain animations while walking through the use of a Timeline). Alternatively, you can adjust the offset of each joint relative to the original animation.

* Skeleton Scale: if your character is not of standard size, you may need to adjust this value accordingly.

* Synchronous Joint Preset: Preset for joint synchronization toggles. Default presets include the following:


***
1.All: All joints are controlled by the walking animation; you cannot control joint movements while the character is walking.

2.GameDefault: Default joints are controlled by the walking animation.

3.Free Hand: You can freely control both hands while walking.

4.Free Up Leg: You can freely control all nodes above the legs while walking.

5.Free All: You can freely control all nodes of the character while walking.

You can define your own presets using the parameters and features below. Your custom presets will also be displayed in the "Synchronous Joint Preset" list.

***

* Preset Name: Name of the custom preset.
* Save Joints Preset: Save as a custom preset.

* Joints: Node selection.
* Enable Synchronization of Control: Define if this node is controlled by the walking animation.
* Joints Mirror: Perform the same action on mirrored nodes (e.g., left hand and right hand).

* Offset X(Y,Z): Node translation offset.
* Rot Offset X(Y,Z): Node rotation offset.

For practical usage, refer to the video below.