[Demo scene](https://www.patreon.com/posts/advancedpathfind-111404648?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)

In order to realize the interaction between characters and scenes, we need to add an empty atom as the agent of interaction.
This empty atom needs to be named in a specific format: "Interactive| Interactive enters animation (If not, fill in None.)| Interactive returns animation (If not, fill in None.)| Trigger distance | Agent identification"
For example, "Interactive|None|None|0.5|ChangeClothSelect1" means that this is an interactive point and there is no related interactive animation. The trigger distance is 0.5 meters. Identified as ChangeClothSelect1.

* In addition, you can add "TriggerSetter.cslist" to this proxy atom, so that when you interact, you can configure many useful triggers to realize your ideas more conveniently.

![1725189055463](https://github.com/user-attachments/assets/a68c85b8-0712-4804-b06d-d0c38ec08b64)
