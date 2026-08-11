Welcome to the AdvancedPathfindingSystem wiki!

[Early introduction video(some functions may be different)](https://youtu.be/aVW46rQu7dk)

[Resources](https://drive.google.com/drive/folders/1SuD2q2O_yeGNlF0D4Xy0dHxSnwzR-GuO?usp=drive_link)

The navigation plugin is a relatively complex plugin, so I have decided to create a dedicated Wiki page to briefly explain the various functions and usage methods of the plugin. Currently, the plugin is mainly divided into the following sections (potentially more in the future):

![1721308163639](https://github.com/user-attachments/assets/f14d7b68-11e2-4881-9d02-4eae6049877b)


1. Navigation Mesh Baking Component (NavMeshBuilder.cslist): In principle, this plugin utilizes the engine's built-in navigation function. Therefore, before actual navigation, the area that needs to be navigated must undergo baking. This step is dynamically executed.

2. Dynamic Obstacles (DynamicObstacle.cslist): This component is primarily used to dynamically set obstacles. Characters will react in real-time to obstacles.

3. Character Controller (CharacterController.cslist): This is the core component. It controls the character's navigation, movement, and action logic.

4. Waypoint Path / Path Library (WaypointPath.cslist): Attach to an Empty. Edit multiple named routes, pick waypoints, patrol with Once/Loop/PingPong, chain **Next Route After Complete**, and fire path/arrive triggers. Drives any atom that already has CharactorController or ObjectController. See [Waypoint Path](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Waypoint-Path).
