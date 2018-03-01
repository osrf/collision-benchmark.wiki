The tutorials are documented in the given source files and only briefly
described there. Please refer to the mentioned source files for more
information. All tutorials use the ``GazeboPhysicsWorld`` to demonstrate
the use of the interfaces with the Gazebo implementation, however the code 
itself depends only on ``PhysicsWorld`` or even higher-level interfaces
(aside from the instantiation with ``GazeboPhysicsWorld``).

Please also refer to the [API Introduction](Introduction-to-API) for more
information about the main classes.

To make the tutorials:

```
cd <path-to-collision-benchmark>/build
make tutorials
```

### Transfering a world state

The tutorial in the file
[transfer_world_state.cc](https://github.com/osrf/collision-benchmark/blob/master/tutorials/transfer_world_state.cc)
shows how to use the basic interfaces ``PhysicsWorldBaseInterface`` and
``PhysicsWorldStateInterface`` described in the [API Introduction](Introduction-to-API).

Only code snippets are shown here, please refer to the source file for more.

The tutorial demonstartes how to load worlds form an SDF file and
set the worlds to a certain state. Two worlds will be loaded, then the state
from one is read, and the other world is set to the same state.

Because Gazebo is running both worlds, they will both be publishing their
messages on their topic namespaces. We can use *gzclient* to display the
first world which was loaded (gzclient always displays the world in the
namespace which was first loaded).     
This tutorial does not make use of the ``MirrorWorld`` because it's meant to
demonstrate only the basic useage of the interfaces.
So we will only be able to see the first world.

The first world loaded will be the empty world.
The second world will be loaded with the rubble world (*worlds/rubble.world*),
which is a world with quite a bit of movement in it because the rubble collapses.

```cpp
  // Very high-level access via PhysicsWorldBaseInterface
  PhysicsWorldBaseInterface::Ptr world1(gazeboWorld1);
  PhysicsWorldBaseInterface::Ptr world2(gazeboWorld2);

  // High-level state-dependent access via PhysicsWorldStateInterface
  // using gazebo::physics::WorldState
  GzPhysicsWorldStateInterface::Ptr gzStateWorld1(gazeboWorld1);                
  GzPhysicsWorldStateInterface::Ptr gzStateWorld2(gazeboWorld2);

  // ... 
  world1->LoadFromFile("worlds/empty.world");
  world2->LoadFromFile("worlds/rubble.world");
  // ...
```

We can use the *world state* to set the world to a certain state.
To do this, we will first get the state of the rubble world, and set the
empty world to the same state (we will only do this after a number of
iterations so in the beginning the first world remains empty for a while).
So while you are looking at the first world with gzclient, it should switch to
show the rubble world after a while, when the state of the second world has
been assigned to the first.

```cpp
// main simulation loop
while (...)
{
  // ...
  
  // get the rubble world state                                             
  gazebo::physics::WorldState rubbleState = gzStateWorld2->GetWorldState(); 
  // set the first world to the same state                                  
  gzStateWorld1->SetWorldState(rubbleState);                                
  
  // ...

  // update both worlds with one step
  world1->Update(1);
  world2->Update(1);
}
```

At each iteration, we will set the first world to the state of
the second, so that the rubble moves just as in
the second world. The two world states should be identical at each loop.

The source code demonstrates how you can compare the
states as well. Please look at the source code for that.

**Starting the tutorial**


```
cd <collision-benchmark>/build
./tutorials/transfer_world_state
```

You will receive a command line prompt when the tutorial is ready to start.
Then, in another terminal, load upgzclient:

``gzclient``

Ideally make sure you can see the both the first terminal and the Gazebo
GUI at the same time.

Then go back to the first terminal and press ``[Enter]`` to start the tutorial.

First, you will see the empty world for 1000 iterations.
Then, the rubble world should suddenly pop up, as the state of the world is
set to the rubble world state (a message like *"Now starting to set the world
to the rubble state"* should also be printed in the terminal)

Please refer to the code in
[tutorials/transfer_world_state.cc](https://github.com/osrf/collision-benchmark/blob/master/tutorials/transfer_world_state.cc),
which contains detailed documentation about how this is achieved.



### Using the MultipleWorldsServer

The tutorial in 
[tutorials/multiple_words_server.cc](https://github.com/osrf/collision-benchmark/blob/master/tutorials/multiple_worlds_server.cc)
shows you how to use the ``MultipleWorldsServer``, and along with it how to use
``WorldManager`` to update all worlds.

We will create the ``GazeboMultipleWorldsServer`` and start it.
Then we will use the ``WorldManager`` interfacing all worlds to load 
world files with a selection of physics engines, and enter the main loop
which will update all worlds. The following snippet is a very simplified
extract of the source which you can find in 
[tutorials/multiple_words_server.cc](https://github.com/osrf/collision-benchmark/blob/master/tutorials/multiple_worlds_server.cc)
along with detailed documentation.

```cpp
  ...

  // create the server
  g_server.reset(new GazeboMultipleWorldsServer(...));

  // start the server
  g_server->Start(... args ...);

  // load all worlds
  for (... all world files ...)
  {
    g_server->Load(worldfile, enginesToLoad, worldNamePrefix);
  }

  // get the world manager
  GzWorldManager::Ptr worldManager = g_server->GetWorldManager();

  // enter main loop
  while (true)
  {
    int numSteps = 1;
    worldManager->Update(num); 
  }
```

You have now implemented a multiple worlds server similar to the one
described in [this wiki](Simulating-multiple-worlds)!

**Starting the tutorial**

```
cd <collision-benchmark>/build
./tutorials/multiple_worlds
```

The example source loads up the rubble world using ODE and Bullet 
(adjust the source code if you would like to change that).

You may view the loaded worlds using *gzclient* with the GUI providing controls
to switch between the worlds:

```
gzclient --gui-client-plugin libcollision_benchmark_gui.so
```
