Here, we mainly manage the control right of each controller of the character.

![image](https://github.com/user-attachments/assets/51a88257-369b-4563-a979-7aa563c9117c)

To work with Timeline(Or other plug-ins that control the motion of nodes. Such as IdlePoser and so on), you need to turn on the fade-in and fade-out switch that the character controller takes over. Then you can play Timeline animation through the trigger after walking, which can realize seamless transition.

* Fade in: the transition from Timeline to pathfinding plug-in.

* Fade out: transition from pathfinding plug-in to Timeline.