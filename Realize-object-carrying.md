## How to configure the scene to realize the handling and grabbing of scene objects by characters (it is strongly recommended to watch the demonstration video).

[Full scene demonstration](https://youtu.be/4aNpXavCATk)

[Grab And Place Video](https://youtu.be/ccVuBhSeyus)

There are three steps to configure the capture.
1. Configuration of scene objects: 

We need to add empty atoms as anchor point agents of the transported objects. What this empty atom really works is its name. The format of grabbing the empty atom is "Carry| the name of the anchor point on the person | the name of the target atom being represented", and the format of placing the empty atom is "Place| the name of the target atom being represented".

For "animation " and "controller state preset", if not set, you need to fill in "None".

For example, if this empty atom represents the "Radio" in the scene, it should be aligned to the "RightHandRadio" of the character, and this is a "grabbing operation".The Timeline animation to be played is "Animation1", and there is no need to set the controller state preset.
So its name is "Carry|RightHandRadio|Radio". Subsequently, the name of its empty atom is "Place|Radio".

2. Character configuration: We need to add an anchor named "RightHandRadio", which provides an anchor point for this grabbed object.

3. Call related events of the plug-in. There are currently two events: "CarryTarget" stands for grab. "PlaceTarget" stands for placement.