SSMM2 Engine quick-start guide:

# Getting Started
SLN file uses Visual Studio 2013. Engine should be getting moved to MonoGame soon, MonoGame 3.0 setup will be filled in later.

The level editor included (Gleed2d.exe) requires XNA 3.1 Redistributable to be installed to run. XNA 3.1 is NOT required when distributing the game.



# Initial features
- Dynamic time source
- DeltaTime-based collision detection and movement
- AABB projective collisions
- Collision querying based on class type (i.e. "check for collisions against all ISolid entities")
- Particle system + editor (open in-game terminal (~ key) and run the command 'partedit')
- Particles can take advantage of existing collision map (toggleable)
- Built-in 2D platformer physics via Core.KinematicEntity base class
- Scene processing stack via the Core.SceneManager class
- Level loading via Gleed2d
- 2D HUD elements via Core.Widget base class
- Basic 2D GUI via UI.Control, UI.ControlOrganizer, UI.Button, UI.Text classes
- Events system via Core.SignalDispatch class
- Camera system with easy-to-use rotation/scaling/follow
- Input binding via Core.InputManager class (support for only keyboard/mouse)
- Debugging tools via in-game commandline (Debug.Commandline) and easy to use built-in debugging pane (Debug.DebugView)
- Native support for programmed cutscenes via Core.Cutscene base class



# How do I...

### How do I load a level?
1. Look at the mess that is SquareManMan.LoadContent(). Towards the end of the loading process is an example of creating a scene and registering it with the SceneManager. Whatever Scene is currently at the top of the SceneManager's stack is what's getting processed (basically).
2. The general process is create a scene, fill it with content, and push it onto the SceneManager. You can manually add entities to a scene via `new Entity(myScene)` (the entity will attach itself to the given scene) or you can use Core.SceneBuilder.BuildScene() to load the contents of a level file into a scene. The scene should be sufficiently built before being pushed onto the SceneManager.

### How do I add a new game object?
1. Create a new .cs file in the Game folder
2. Copy/paste the contents of either Template/EntityTemplate.cs or Template/KinematicEntityTemplate.cs. KinematicEntites are entities that can *move* and collide with things. Static game objects (like walls) don't need to be kinematic, they can just inherit the CollisionType.Solid interface.


### How do I place my new game object in a level?
1. Open a level in Gleed2d, place the sprite for your object somewhere in the world
2. Create a "Builder" for your game object in the BuilderComponents folder. i.e. SwordBuilder. Look at the other builders for examples on what should be in your builder. A builder can be made to build objects for multiple resources, for your new builder you should just list your new game object as the resource to build. The resource name is just the name of the sprite file you placed using Gleed2d.
3. Register your new builder in BuilderComponents/BuilderConfiguration.cs.
4. Run the game with your modified scene and see your game object get built. If it doesn't appear, set a breakpoint on your BuildObject method to see if your builder is ever getting called.

### How do I communicate between my objects?
There are several approaches. For global variables that may be arbitrarily needed, there is Core.DataStore.Context, which can be accessed as `Core.DataStore.Context["MyThing"] = x;`. This may be useful for storing a global reference to the player object if it's needed by AI. There's also the SignalDispatcher, which is a global events system that can be bound/fired via text signals. A signal can be fired with arbitrary parameters. You can find an example of this in Debug/Commandline Config, where multiple signals are listened to for the in-game console.

### How do I use the in-game command line?
The command line works entirely through the SignalDispatcher; commands are of the format 'signalname param1 param2 ...'. *All* signals that are registered with the SignalDispatcher (including signals that trigger in-game events, i.e. lowering of a bridge) can be manually invoked within the game console as commands. Press the ~ key and enter the 'signals' command to see all registered signals. Signals are case-insensitive. Some existing commands are:

- Game.TimeScale [new-timescale value, optional]: Changes the timescale factor for the collision/KinematicEntity system of the top-most scene in the SceneManager. Executing 'game.timescale 0.5' will make the game run effectively at half-speed (although FPS will stay the same). Running without specifying a value will show the TimeScale value for the top-most scene.
- Signals: Enumerates all signals registered with the SignalDispatcher
- Exit: Closes the game.
- PartEdit: Opens the ParticleEditor window and pushes the "particle playground" scene to the top of the stack. Pauses the previous scene.
- cls: Clears commandline output.

### How do I add info to the debug pane?
1. Execute the function `Debug.DebugView.Context.UpdateOutputSlot`. Takes the label for the output slot as well as the text value to display. There's an overload of the function that allows you to specify a suffix, not sure why I added that. Appropriate for outputting real-time data values.
2. You can also directly output a string, which adds the text to the debug view and displays it for 5 seconds before removing the text. Appropriate for showing that an event occurred.

### How do I use the collision system?
1. The list of entities maintained by a Scene is shared with the CollisionWorld object within that Scene. Every Scene has a CollisionWorld, and adding an entity to a scene automatically adds that entity to the Scene's collision world.
2. To check for collision from within an entity, reference `OwnerScene.CollisionWorld`. OwnerScene is a property inherited from the Core.Entity base. Within CollisionWorld you have access to EntityPlaceFree and EntityMoveSafe. Each has several useful overloads. EntityPlaceFree returns the Entity that you would collide with if you moved the specified Entity to the specified position. Returns null if there was no collision, useful for game logic. EntityMoveSafe moves the specified Entity to the specified relative position as far as possible without colliding. (Projective collision detection.) If there was a collision while moving, the Entity that was collided with is returned. Should be used for moving entities around the world.
3. Those two primary collision functions have multiple overloads, the more useful overloads allow you to specify the *type* of entity you want to check for collisions against. You can check specifically for collisions with i.e. any Player Entities (`CollisionWorld.EntityMoveSafe<Game.Player>(...)`) or you can check for collision against standard abstract types such as CollisionTypes.Solid, CollisionTypes.Floor, CollisionTypes.Enemy, etc. You can make your own abstract types, you just need to inherit from it and specify that abstract type when doing collision.
4. KinematicEntities have built-in simulation of velocity, gravity, and general forces. Any movement that influences KinematicEntity's built-in Velocity property (i.e. ApplyForce, or simply assigning a value to Velocity) will move the KinematicEntity with built-in collision checking in the world against CollisionTypes.Solid objects.