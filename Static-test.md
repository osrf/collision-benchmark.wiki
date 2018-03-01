The "static tests" comprise a number of tests in which the dynamics
in the physics engine(s) are disabled, meaning that the world(s) will not react
to the physics (hence the name "static").
However contact points between objects are still computed.
The static tests are therefore suitable for testing collision and
contact properties.

The main method of testing implemented so far is the **"AABB intersection test"**
in which the axis-aligned bounding boxes of two objects are intersected in many
possible ways that they can intersect.
This generally leads to many states in which the objects are
colliding, and also states in which they are not (but in which they are
still close to each other).
Because this test uses two objects, we can refer to the test worlds as the
*"two objects world"*.

The test iterates through all AABB intersection states and sets
all worlds to the same state. It then compares the output of the worlds.
If the worlds disagree about the collision state, a failure is triggered.

![Static test](images/Static-test-spheres.png)
*Image: An example where the engines disagree. Bullet detects a collision, but ODE doesnt'.*

*Info:* There are several static tests which can be found in
[test/Static_TEST.cc](https://github.com/osrf/collision-benchmark/blob/master/test/Static_TEST.cc).
In the tests, the multiple worlds loaded may use the same, or different physics engines.
Option (1): load the same world multiple times with different physics engines, or
option (2): load the world multiple times, each time with a different representation
of the objects (e.g. primitive *vs.* mesh) or
option (3): a combination of both. See also [multiple worlds server](Simulating-multiple-worlds).

### Running the tests

The static tests can be run interactively or automated.
In interactive mode, the test will stop at each failure so you can inspect
it with gzclient. The default is automated mode, in which the failures are
printed and the test then contiues.

The test can also be set to save all the failure cases to *.world* files, which
can be opened for inspection at a later point.
However the default is to not write any files.

Run the tests from the ``collision_benchmark/build/test`` directory:

```
cd <collision_benchmark>/build/test
```

To run the test:

```
./static_test [--interactive] [--output <your-output-path>] [<gtest parameters>]
```

**Specification of output path wiht --output**

You can set a path to which failure cases will be written as *.world* files.
If you don't specify an output path, world files won't be written to file.

*Note*: If you want to save the result files and then inspect them again with
gazebo, you will have to add the result directory to your ``GAZEBO_RESOURCE_PATH``
to display the models which contain meshes:

```
 export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:<your-output-path>
```

For example, to run only the particular test named *SpherePrimMesh*
(for other test names please refer to
[test/Static_TEST.cc](https://github.com/osrf/collision-benchmark/blob/master/test/Static_TEST.cc).
) and save results to */home/me/test*:

```
./static_test --gtest_filter=*SpherePrimMesh* --output /home/me/test
```

This will produce a lot of error outputs though, so before the cause of
the failures if fixed, it is actually better
to inspect the failure causes in interactive mode as described next.

**Reminder:** When you display the test results which were saved to file
in gazebo later (ie. loading the saved *.world* file into gazebo directly),
don't forget to start gazebo in paused mode. This will allow the world to be
displayed in the state it was in when the test failed.
The tests also don't use a ground floor, which means the objects will
be falling in free space if you start gazebo with physics engine enabled and
in unpaused mode.

**Interactive mode with --interactive**

In interactive mode, gzclient is loaded up as well, including with the world
switching GUI interface.

For example, to run only the particular test named *SpherePrimMesh*
(for other test names please refer to
 [test/Static_TEST.cc](test/Static_TEST.cc)) and
run it in interactive mode:

```
./static_test --gtest_filter=*SpherePrimMesh* --interactive
```

You should see the start state of the test in gzclient.

Before you start the test, you may want to **enable the displaying of contacts**
(``View -> Contacts``).
It will also be helpful to **switch on wireframe rendering**
(``View -> Wireframe``) to see the contacts better.

When you are ready to start the test, hit ``[Enter]`` in the terminal
running the test.
When the test stops due to a failure, it will prompt you to hit
``[Enter]`` again to continue.

Before you continue, you may want to switch between the worlds in gzclient
and inspect the results and find the reason of failure.
Some information will also have been printed in the terminal about
the test failure details.
