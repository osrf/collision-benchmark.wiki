The main purpose of the framework is to test physics engines, not to just
run multiple worlds in parallel
(as described in [the multiple worlds server](Simulating-multiple-worlds)).
The collision benchmark framework can be used to create automated or semi-automated
tests.

All tests that benefit from this framework have one characteric in common:
They compare the behaviour of several worlds.
Typically, all worlds will therefore contain the same or equivalent
objects. The same world may for example be loaded with different physics
engines running them; or the same world may be loaded multiple times with
the same physics engine, but varying shape representations between the
worlds (for example one world uses primitive shapes while the other world
replaces all primitive shapes by equivalent mesh representations).

The directory [test](https://github.com/osrf/collision-benchmark/tree/master/test)
contains source code related to all testing.

The test code makes use of the **gtest framework**.

To build the tests, you need to

```
cd <path-to-collision-benchmark>/build
make tests
```

And to run all tests, type

``make test``

**Attention:** Running all the tests will also run the [static tests](Static-tests) which
has a lot of failures!
To run only a specific test instead, use the test executable directly by
running the executable, e.g.

```
<path-to-collision-benchmark>/build/world_interface_test
```

To run only a specific test within a test set,
you may run the test with gtest parameter ``--gtest_filter``:

```
<test executable> --gtest_filter=*<pattern in test name>*
```

for example, to run ``WorldInterfaceTest.TransferWorldState``:

```
<path-to-collision-benchmark>/build/world_interface_test --gtest_filter=*TransferWorldState*
```

In order to be able to visualize all shapes in gzclient, you will need to have the directory
``<temp-path>/.gazebo/models`` in your ``GAZEBO_RESOURCE_PATH``, as described in the
[Installation](Installation) section.
This is required because the tests use generated mesh shapes
which have to be written to file (because SDF reads meshes from file).

There are a number of different tests already implemented. Read more
about them on the related wiki pages:

* The ["Static test"](Static-test)
* The ["Two colliding shapes test"](Two-colliding-shapes-test)
