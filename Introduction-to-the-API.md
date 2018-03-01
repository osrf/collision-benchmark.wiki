The API aims at subsuming several physics engine implementations under one common
interface. This way several physics engines operating under the same interface
can be used together and compared.

This article introduces the main interfaces and classes of the framework.
The [API Tutorials](API-Tutorials) then include examples on how to use them.

## Abstract interfaces

This section describes the abstract interfaces to physics engine worlds,
which in itself contain no implementation. They merely provide an
abstract level of access to a physics engine's state of the world.
The implementation of the described interfaces should typically be fairly easy for
any physics engine, as the interfaces are fairly general access points.

The interface definitions be found in 
[PhysicsWorldInterfaces.hh](https://github.com/osrf/collision-benchmark/blob/master/collision_benchmark/PhysicsWorldInterfaces.hh).
The main interface is ``PhysicsWorld`` which provides a general
access point to any underlying physics engine world while still remaining fairly
implementation-independent.
The only implementation of this interface to date is ``GazeboPhysicsWorld`` which
uses Gazebo, therefore all physics engines coming with Gazebo are supported.
Because ``PhysicsWorld`` is abstract, it is possible to implement it for
any other physics engine using the same interface. Then the collision benchmark
framework can be used to compare the output of different enines.

``PhysicsWorld`` derives from a few other higher-level interfaces which abstract
even more from specific data types by having fewer template parameters.
The reason behind the higher-level abstract interfaces is that the actual
testing code may only require pointers or references of one of those
interfaces and thereby can abstract more from specific data types.
Most of the existing testing code actually only depends on one of these
higher-level interfaces.

Here is a list of all the interfaces provided:

*   **PhysicsWorldBaseInterface** is the most basic interface which does not
    depend on any template types. This interface is as independent of the
    underlying physics engine as possible. It provides the most
    basic functionality.
*   **PhysicsWorldStateInterface** is a very basic interface which only has
    one template type: the world state. So there can be several different
    physics engines operating under this interface -
    the only requirement is that they support the same *world state* type,
    or are able to read/write their internal world state using this type.
    The world state can be defined as a general data type which can be
    supported by many different engines.
    The idea is that there may be several different physics engines,
    all supporting the same world state.
    With this, states of the different worlds can be directly compared.
*   **PhysicsWorldModelInterface** is an interface which defines functions to access
    and load models in the world. The interface only requires to specify the ID of
    models used (e.g. a *std::string* to identify a model via its name),
    but not the actual data type for a model.
    Therefore, this interface is still fairly idependent of the physics engine,
    the only restriction being that all classes operating under this interface
    must support the same identifier types for models.
*   **PhysicsWorldContactInterface** is an interface which defines functions
    to access contact points.
*   **PhysicsWorldEngineInterface** adds a few functions which provide
    low-level access to the underlying implementation of the physics engine
    (e.g. retrieve shared pointers to specific model
    types) . This interface is highly dependent on the physics engine used and
    therefore is ``PhysicsWorld`` does **not** derive from it.

The two main abstract classes which combine the above interfaces into a
common interface are:

*   **PhysicsWorld** combines ``PhysicsWorldBaseInterface``, ``PhysicsWorldStateInterface``,
    ``PhysicsWorldModelInterface`` and ``PhysicsWordlContactInterface``.
    It provides the base for all physics worlds with access to almost the
    entire functionality provided by the interfaces,
    except ``PhysicsWorldEngineInterface`` which is highly physics engine dependent.
*   **PhyicsEngineWorld** derives from ``PhysicsWorld`` and
    ``PhysicsWorldEngineInterface``.
    It is therefore very specific to the physics engine used.
    It requires the types of the classes for the models and the contact points
    (and optionally also supports the world class and of the class for a physics engine).
    This interface is mainly useful as a common superclass for the more
    specific implementations.
    It can be used to get low-level pointers to the actual world,
    model and contact types.

One full implementation of ``PhysicsEngineWorld`` is ``GazeboPhysicsWorld``.

The main idea is that several implementations of the same template
instantiation of ``PhysicsWorld``  can be provided for different engines.
For example, all engines supported in Gazebo are automatically available
via ``GazeboPhysicsWorld``.
We may then add a new implementation of a physics engine ``X``
which derives from the same ``PhysicsWorld`` template instantiation as
``GazeboPhysicsWorld`` does (e.g. it will use ``gazebo::physics::WorldState``
as world state).
We can then directly compare contact points, model states, and anything else
in the ``gazebo::physics::WorldState`` between the Gazebo implementation(s)
and X. 
This can be useful for testing and debugging of the physics engines already
integrated into Gazebo, or to test new engines which may be added to Gazebo.

## Utilities to manage multiple worlds

Comparing different physics engines requires running multiple worlds.
While it is possible to compare states sequentially, having the
worlds running simultaneously can be more intuitive and easier for testing.

The collision_benchmark framework provides utilities to manage multiple worlds
and help with the testing process.

* **MirrorWorld** can be set to mirror a ``PhysicsWorld``.
  Because this is only a mirror to another *original* world,
  manipulation of the original world is not be possible via this interface.
  It is only possible to *view* or *read* the original world in the mirror.
  The ``MirrorWorld`` can be useful for scenarios such as visualization of a
  world. The mirror can easily be switched to display a different world, so if
  the visualization displays the mirror world, it is easy to switch the
  world being visualized.    
  An example implementation is the ``GazeboTopicForwardingMirror`` which
  redirects gazebo messages of all eligible topics in the original world to a
  designated target topic. The Gazebo Client *gzclient* may connect to this
  target topic.
  Behind the scenes it is then easy to change the mirror world to forward
  messages from another world, thereby allowing to easily switch between
  worlds to be displayed in the client.
* **WorldManager** can be used to maintain a number of worlds. The class
  provides functionality to access the same method in all worlds, for
  example to start/stop them or advance the simulation by a number of steps,
  or to add the same model to all worlds.
  In addition to this, the WorldManager can maintain a MirrorWorld.
  It also maintains a ``ControlSever`` which is an interface to a number
  of controls, including one to switch the world mirrored by the mirror world.
* **MultipleWorldsServer** provides a server which can be used to run one or
  more worlds with multiple physics engines. This class offers methods to
  make the use of multiple worlds easier, including the maintenance of a
  WorldManager and providing methods for loading, starting and stopping worlds.
  A usage example is included in the [API Tutorials](API-tutorials).
