
![image](https://github.com/user-attachments/assets/61202e8d-6d2e-4156-beba-c29f90bf43f4)


[Video: How to Export Custom CUA Animations](https://youtu.be/K6USpmALTgU)

[Demo Files](https://drive.google.com/drive/folders/1SuD2q2O_yeGNlF0D4Xy0dHxSnwzR-GuO?usp=sharing)

* Choose Custom Animation Package: select the CUA containing the custom animation. You can import more than one animation preset at a time, and the imported Animation Presets will be added to "animation presets".

## How to make a custom animation package (watching video is highly recommended! ）：
1. open the Unity engine. Import animation files and TPose skeletons that match Unity humanoid bones.
I have provided a standard skeleton here: (Actually, it only needs to match the humanoid skeleton of Unity. )
2. Rename the imported animation. The naming rule is: "PresetName|AnimationName". AnimationName needs to configure two animations:
* CustomIdle: (optional) standby animation after pathfinding.
* CustomWalking: walking animation when finding a way.

[I have provided an extra animation preset package.](https://www.patreon.com/posts/advancedpathfind-112394719?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

![1721352574031](https://github.com/user-attachments/assets/acac8f75-dde8-43eb-8a33-e2a651892279)

3. Set other import parameters of the animation so that it can work normally on humanoid bones (please see the video).

![image](https://github.com/user-attachments/assets/3bd38c1c-405a-48c2-b2c5-84888421277b)

4. Create AniamtorController, double-click it to open it, and drag all animations into it.
5. Create a new Scene, add a GameObject, and add an Animator component on the GameObject. Set the AnimatorController created earlier to it. Then save this GameObject as the default.

![1721352519240](https://github.com/user-attachments/assets/ad4702ba-ec1e-4afd-9dfd-eb5069f7bc52)

6. Export this preset as CUA.

## How to use Timeline walking animation as a custom animation?

[Here are some free high quality walking animations with timeline](https://hub.virtamate.com/resources/commonly-used-character-walking-animation-timeline.51400/)

1. make sure "Enable synchronization of control" is checked, and then select "Free All". After this step, the joint movements of the characters will not be synchronized when navigating. Only the main control point of the character will move.
At this point, you can completely customize the movement of each node of the character.

![image](https://github.com/user-attachments/assets/8f3a8c2c-8d45-4fab-b908-8e8acd5b08a5)

2. With "Move Begin Trigger" and "Move Complete trigger", you can manually control the play and stop of the Timelime animation (walking animation) on the characters. In this way, the purpose of using Timeline animation as a custom walking animation is achieved.

![image](https://github.com/user-attachments/assets/a1f3c005-258c-468b-baf2-3646c14ca03f)

3. You can customize the walking speed to match your animation.

![image](https://github.com/user-attachments/assets/684f6ff1-084a-43d3-8503-49cf190d64a8)
![image](https://github.com/user-attachments/assets/6b89ebec-e01f-4cc8-af65-a56b52b12525)
