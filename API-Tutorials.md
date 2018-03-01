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
  PhysicsWorldBaseInterface::Ptr world2(gazeboWorld1);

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
./transfer_world_state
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
[transfer_world_state.cc](https://github.com/osrf/collision-benchmark/blob/master/tutorials/transfer_world_state.cc),
which contains detailed documentation about how this is achieved.

### To come: More tutorials

**TODO: Add simple tutorials using MultipleWorldsServer and the WorldManager**
