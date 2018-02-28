The framework allows you to run multiple worlds with their own physics engine
each simultaneously. This allows to compare the output of different engines.

The framework provides a special gazebo server which we will call
the **"multiple worlds server"**. This server can be used in two ways:

* Running one world with different engines
* Running multiple different worlds

Or also a combination of these (multiple different worlds with different engines).

The usage of this "multiple worlds server" is discussed in the following sections.

### One world, different engines

The "multiple worlds server" allows you to specify one world file to load,
and several physics engines the world should be loaded with.
This means the world will be loaded multiple times, once with each physics engine,
and then you can switch between the worlds. It is possible to control all
worlds (e.g. pausing) using gzclient.

Print the help of ``multiple_worlds_server`` to learn more about the options:

```
multiple_worlds_server --help
```

You may start the multiple worlds server as follows:

```
multiple_worlds_server <world file> -e <list of phyiscs engines>
```

The ``<list of physics engines>`` can contain *ode, bullet, simbody* and *dart*
(the latter three are only supported if your Gazebo version installed
 supports it).

*Example:*

``multiple_worlds_server worlds/rubble.world -e bullet ode``

This will load up the rubble world with the bullet and ODE engines.

You are now prompted with a keypress so you get the chance to start gzclient
before the simulation is started.
Confirm with ``[Enter]`` immediately if you don't want to wait,
otherwise wait until gzclient has loaded up and hit the ``<Play>`` button of
gzclient to start the simulation.

Now you may start gzclient. You should load start it with the GUI plugin,
which will allow you to control switching between the worlds:

```
gzclient --gui-client-plugin libcollision_benchmark_gui.so
```

Note: Make sure *libcollision_benchmark_gui.so* is in the *GAZEBO_PLUGIN_PATH*.

You will see the first world (worlds are ordered lexicographically using their
name which is generated with the physics engine name).

[[images/Multiple-worlds-rubble.png|alt=multiple-worlds]]

*Image: Differences in the rubble world in bullet and ODE at the
same time of simulation*

The world is started in paused mode. To start the simulation,
use the GUI control panels (press ``<Play>``).
You can switch between the bullet and ode worlds using the panel on the top left.
Between the buttons, the name of the currently
displayed world is shown, which contains the physics engine in the name.

You can also pause the simulation and advance it with individual steps only,
and you may add models to the world, or change poses of the existing models
- all of which will apply to **all** the worlds
loaded. So you can think of gzclient as the control interface to ALL the worlds.
This way you can compare how the same world behaves in different physics engines, how the
contact points compare, etc.

Note that not all controls from within the client are supported yet for the
``collision_benchmark`` framework.

**Ending the simulation**

You can close the gzclient window, however the server will still keep running,
you have to abort its execution with ``Ctrl+C`` in the terminal
(like with ``gzserver``).

### Multiple worlds, one or several engines

You may also use the ``multiple_worlds_server`` to load up several worlds
in Gazebo and switch between them.

```
multiple_worlds_server <list of world files>
```

For example:

```
multiple_worlds_server worlds/rubble.world worlds/empty.world
```

As before, you can start up the gzclient with the world switching GUI
plugin to switch between the worlds:

```
gzclient --gui-client-plugin libcollision_benchmark_gui.so
```

(Note that especially with the rubble world a problem becomes apparent if you switch
 worlds before loading of shapes is finished: the plugin spawns the rubble and sends
 the visual shapes to gzclient to display. The visual shapes are then loaded into
 the wrong world. See also [issue #8](https://github.com/osrf/collision-benchmark/issues/8).
 This is a problem due to the asynchronous nature of the messaging system between
 client and server. To avoid this, switch to the other world after the loading
 of shapes has finished in gzclient).

Place a cube or any other new model in the empty world, switch back to the
rubble world to see that the cube is in this world now as well (because
gzclient serves as a control interface to ALL worlds).
Then switch back to the empty world again, to see that your
newly inserted model is still there as well.

You may even load up several worlds with several physics engines.
What this will do is load up each world *w* with each physics engine *p*,
creating a total of *w * p* worlds.

```
multiple_worlds_server <list of world files> -e <list of phyiscs engines>
```

Example:

```
multiple_worlds_server worlds/stacks.world worlds/empty.world -e bullet ode
```

This will load four worlds, twice the stacks world and twice the empty world
(each once with bullet and once with ODE).
