Just like in the Unity engine. Before using pathfinding, you need to bake the navigation Mesh. The same is true in this plug-in.

![1721308415442](https://github.com/user-attachments/assets/fda19404-db3f-45ce-a5ab-b3f2bbf7547e)

* NavmeshType: used to set the baking range. There are three options:

![1721308705839](https://github.com/user-attachments/assets/e3655171-8a5d-45c6-9b1f-776976b958d5)


***

ALL: All objects with Mesh in the scene will be included in the calculation (not recommended).

Volume: only the objects with Mesh in the specified bounding box are included in the calculation.

Children: all the sub-objects of the atom with Mesh are included in the calculation.

***
* Build NavMesh : Click this button to bake the navigation Mesh manually. At the same time, you can also bake it dynamically by triggering events.

![image](https://github.com/user-attachments/assets/86862460-2bd0-419d-82cd-71a264397d48)

* VoxelSize : The smaller the baking, the finer the baking, but the longer the baking time.

* TileSize : The smaller the baking, the finer the baking, but the longer the baking time.

* AgentRadius: Can be understood as the minimum width that a character can pass through. In most cases, keeping the default value is sufficient. If you want the character to pass through narrower areas, adjust this value accordingly. Conversely, increase the value if needed.

* Agent Max Slope: The maximum slope that a character can move on.

* Agent Height: The height of the character. If the height of an area is less than this value, the character will not be able to pass through.

* Agent Step Height: The maximum height that a character can step up.

* VolumeSizeX(Y,Z), Volume Pos X(Y,Z): Only effective when NavmeshType is set as Volume.

## About "NavmeshType"
GenerAlly speaking, it is not recommended to select "all", which will make the effect of navigation Mesh uncontrollable. It may include some invisible objects in the scene (such as empty atoms, which are invisible but have Mesh). Some strange errors are caused in the generated navigation Mesh.

![1721308854870](https://github.com/user-attachments/assets/fceb1ab2-a307-440a-b63c-040db6652b7e)

If you only want to generate navigation Mesh on the imported CUA or floor atoms, and don't consider other scene objects. "Children" is recommended. This method is simple and usually produces good results.

![1721308890031](https://github.com/user-attachments/assets/dacd166d-1037-4010-8c85-9e9dd8ca4196)

If you want to control the navigation area flexibly and need to take all the objects in this area into account (CUA or some self-contained atoms), please choose this one. It has many parameters that can be adjusted, so it is convenient to customize the size and height range of the navigation area. When using this mode, please move some irrelevant atoms (empty atoms, etc.) out of the bounding box as much as possible, which may interfere with the Mesh generation effect.

![1721308929350](https://github.com/user-attachments/assets/fcc488dd-29d2-4874-b7c2-daf8170a33eb)

![1721308935773](https://github.com/user-attachments/assets/f216cf62-a405-44dd-aae5-7cde7ccd1c96)

## Possible problems and solutions:

1.When baking Mesh, it is impossible to generate effective navigation Mesh in some narrow areas.
Lower the value of "AgentRadius" appropriately.

2.Some terrain surfaces, no matter how I adjust the parameters, find that the displayed Mesh is discontinuous.This may be the display problem of the displayed Mesh. In fact, the navigation Mesh is connected. You can try to navigate the characters to see if they can walk past.