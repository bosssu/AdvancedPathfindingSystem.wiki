![image](https://github.com/user-attachments/assets/cd11cdb0-e180-4a86-b3c9-9969e9163550)

[Demo Video(Create a custom anchor point)](https://youtu.be/4CHQn59k__E)

# Carry&Grab Edit Tool

This module is mainly used to define the reference anchor points on the characters when they carry and grab items. And the parameters of partial grasping behavior.
You can understand it this way: characters have to grab or carry things. It is necessary to find a reference node on the character, and the position and rotation of the carried items are based on this reference node (for example, to grasp things in the right hand, we choose rHand).

* Auto Disable Collision: when grabbing, the collision of the grabbed atoms is automatically turned off (it will be automatically restored when it is dropped).
* TipBall Alpha / TipBall Scale : Prompt the transparency and size of the ball.
* CheckRange: the distance range of the reference point when grabbing or placing items.

* Anchor Select: View the existing anchor points on the characters.
* Save Current Achor As Preset: Save a new custom anchor point.


* Current Anchor Info: parameter information of the currently viewed anchor point.
* Anchor: the name of the anchor point.
* Reference controller name: the name of the character node referenced by the anchor point.

* OffsetX(Y,Z): the local displacement of the anchor point relative to the node.
* OffsetRotX(Y,Z): The local rotation of the anchor point relative to the node.

# Align Tool
![image](https://github.com/user-attachments/assets/631bdece-7184-4406-bbed-af04f8d45bf0)

This module mainly provides you with a quick alignment tool.
Imagine if you want people to grab an object more naturally. This seems to be a very difficult thing. It is difficult for me to intuitively obtain the anchor parameters of the people that the items need to provide at the anchor position.
This tool is designed to solve this problem. It can align any atomic object in your scene to the specified joint point of the character. Then you can adjust the position (rotation) of this atom. Then, by clicking "Calculation offset", these parameters can be obtained automatically. It will be automatically filled in "Carry&Grab Edit Tool".

* Show Anchor Gizmos: displays the axial information of the anchor point.
* Target Atom: the atom that needs to be crawled.
* Align to target point: move the atom to the selected node.
* Restore: restore the position of the atom.
* Calculation offset: calculates the offset and rotation of atoms relative to nodes.
