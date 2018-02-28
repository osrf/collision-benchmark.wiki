# Collision benchmark framework

This package provides a test framework for collision and physics engines.

The framework offers an API which acts as a general interface to any physics
engine's worlds.
The API can support a variety of physics engine implementations and is
therefore useful to compare performance and output of different engines.

One main idea behind the collision_benchmark API is to compare the output
of different physics engine implementations and find cases in which the
engines significantly disagree on a specific situation
(e.g. collision / no collision). Such cases can be helpful for debugging.

The main implementation of the API provided to date uses Gazebo and therefore
all physics engines coming with Gazebo are supported.
However it is also possible to add other non-gazebo physics engines to the test framework.

The wiki pages include an introduction to the API as well as some tutorials and examples.

Suggested starting points:

* Installation instructions [here](Installation)
* The framework offers a special gazebo server to run multiple worlds.
  The worlds can be viewed with gzclient. This is great for visually inspecting
  the difference between how the engines simulate the world.
  Read more about the [multiple worlds server here](Simulating-multiple-worlds).
* Read about [automated and semi-automated tests](Physics-engine-testing.md)
  provided with this framework.
* Check out the [introduction to the API](Introduction-to-the-API)
* Do the [API Tutorials](API-Tutorials)
