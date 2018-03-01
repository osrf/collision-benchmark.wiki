Sometimes we need to see how contact points move when two colliding shapes
are moved just a little bit. Ideally, the contact points should be quite stable
in similar configurations of two colliding objects. But this may not always
be the case ("jumping contact points"). For testing and debugging cases in
which such contact point jumps happen, it is useful to have
a visual interface in which the shapes can be moved a small distance,
in the exact same way, over and over again around the point where the
contact jump happens.
For this purpose, the "two colliding shapes" test was developed.

This test only works with the physics engines integrated into Gazebo
and uses the Gazebo client for visualization.

Note that the dynamics engine is disabled, just as in the static tests, because
we want to obseve the contact points and not have the models react to
the collision.

**How the test works**

Two shapes are loaded, one at each end of a "collision bar". The collision
bar is the axis along which the objects will be moved to test the collision.
A **slider** can be used to move the objects step-wise towards and apart from each
other along the collision axis (or models can be used step-wise using buttons
to the left and right of the slider bar).
An **"Auto-collide"** function moves the objects along the collision
bar until at least one of the physics engines used for testing reports a
collision between the objects.

![Two shapes test](images/Two-shapes-test-cans.png)

To load models, the test can use:

- SDF files which contain the model
- The name of the model (it has to be findable in ``GAZEBO_MODEL_PATH``)
- Unit shapes: Box, cylinder and sphere

However, only exactly two shapes are supported, regardless what type.

**Starting the test**

Run the tests from your ``build/test`` directory:

```
cd <collision-benchmark-dir>/build/test
```

To start the test:

```
./colliding_shapes_test <list of physics engines> -m <Model-1> -m <Model-2>``
```

the ``-m`` parameter specifies the model, either using *model names* or
*a file path* to the model SDF file.
Note that file paths have the limitation that when you save the configuration,
the absolute path will be saved, so you cannot use the configuration
file on another system.

*Example*

``./colliding_shapes_test ode bullet -m coke_can -m beer``

(*coke_can* and *beer* are default gazebo models which should be in your
 GAZEBO_MODEL_PATH automatically).

The test will bring up Gazebo with the models you specified placed along
the collision axis.
It will use the "multiple worlds server" described earlier, each world
using one of the physics engines you specified.
You can switch between the worlds and see how the different engines interpret
the collision situation.

You may want to set the wireframe view an enable contacts display in
Gazebo.

Alternatively, to load a shape (unit sphere, box or cylinder),
use the ``-s`` parameter instead:

```
./colliding_shapes_test <list of physics engines> -m <Model-1> -s <shape-name>``
```

where ``<shape-name>`` can be *sphere, cylinder* or *cube*.

You can specify the models in any order, the only limitation is that it has
to be exactly two models, regradless whether they are unit shapes or
models.

*Example*

``./colliding_shapes_test ode bullet -m dumpster -s sphere``


![Two shapes test](images/Two-shapes-dumpster-diff.png)
*Image: Difference between bullet and ODE*


**More about the test**

The model's **pose can be changed** relative to the collision axis in order
to find critical collision configurations which happen when the models collide.
To change the pose of the models, the Gazebo (gzclient) transformation tools
can be used.
Alternatively the additional helper tools in the Gui overlay (the dial
and the translation buttons) can be used, which transform the model along the
axis perpendicular to the collision axis (this is only a test tool though,
so not more detail will be provided here).    
Note that the **collision axis cannot be moved**. It is not a model in the
world, it is only displayed as a helping visualization.

A **configuration can be saved** and loaded again at a later point (to load,
use the command line argument ``-c <config-file>``).
The saved configuration will *not* save the amount the models were
moved via the axis slider or the auto-collide function, but only the amount
they were moved around by the user (via the Gazebo client transformation tools).
So it should be easy to reproduce the exact same state saved by just sliding
along the collision axis after re-loading the configuration.    
Before saving a configuration, it is advised to separate the models to the
maximum extent using the slider, to get a feeling of which configuration
will be saved. In other words, the configuration saved is the one at which the
models are separated to the full extent via the collision axis slider.    
You can save a configuration using the "Save" button.    


**Things to try out**

- Using the slider
- Using the "AutoCollide" function
- Using the Gazebo client transform tools (top tool bar) to change the models
  pose, then try slider and AutoCollide again
- Switch between worlds to see the differences
- Saving a configuration in which the model poses have been changed with the
  Gazebo transform tools.

**More implementation details**

How the test is loaded up:

1. The two models are loaded and placed *at the origin* (which means
   poses which they may have in the SDF files are ignored).
2. The two models are separated along the axis, such that their AABBs do not
   intersect, and there is a gap between them (at the moment that is a pre-set
   distance proportional to the model sizes).
   Model 2 is moved away from model 1 along the collision axis.

You can find the main part of the implementation in
[test/CollidingShapesTestFramework.hh](https://github.com/osrf/collision-benchmark/blob/master/test/CollidingShapesTestFramework.hh).
