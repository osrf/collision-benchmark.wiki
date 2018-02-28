### Dependencies

You will reqiure following development packages:

* Gazebo: currently only the newest version compiled from source (default branch) has been tested.
* FCL 0.5 (for DART support). See next section for installation including a patch.
* Assimp
* libvtk (recommended libvtk 6)
* Optional: Bullet, Dart or Simbody if you would like to compile support for it.

For the first two, see the following section to compile from source.

The other packages can be installed using a packaging system, e.g. using apt

``apt-get install libvtk6-dev libassimp-dev``

If you would like to add support for Dart, make sure to check which version
is supported by the current gazebo version (default branch). At time of writing,
this is Dart version 6.

It is recommended to at least offer support for one additional physics engine,
because if your Gazebo only supports one physics engine (ODE) then most of
the examles / tutorials in this package won't work or make any sense.
The easiest is to add support for Bullet (before compilation of Gazebo):

``apt-get install libbullet-dev``

### Source compilation with patches

While the collision framework was developed, a number of issues were found
which were mostly resolved, except a few that are still open. Until they
have been resolved, you will need to apply patches to your gazebo source.
While the framework still works without applying the patches, you may run into
issues related to the following.

#### FCL patch (only required for Dart support)

This collision_benchmark test framework was developed with the fcl branch
fcl-0.5 (required for Dart-6 support in Gazebo).
An issue found is described in [fcl PR 213](https://github.com/flexible-collision-library/fcl/pull/213).
To install FCL 0.5 with the patch applied:

```
git clone https://github.com/flexible-collision-library/fcl.git
cd fcl
git checkout fcl-0.5
git apply <path-to-collision-benchmark>/patches/fcl-0.5-213.patch.diff
```

Then build as usual:

```
mkdir build
cd build
cmake ..
make
make install
```

#### Gazebo patches, compilation & setup

The following PR's are still open on the Gazebo default branch for the collision benchmark framework.
While the **patches are not mandatory** for the collision_benchmark framework,
they do help to avoid some issues.

- [PR 2657](https://bitbucket.org/osrf/gazebo/pull-requests/2657): problems with transport. This may result in the client not showing the most up-to-date version of the simulation, particularly becoming aparent in the static tests (described later).
- [PR 2709](https://bitbucket.org/osrf/gazebo/pull-requests/2709): ODE contact points not constantly displayed.

Patches to the PRs are provided in the repository until they have been merged or the issues otherwise resolved.

You may *either* use the following gazebo branch which has had the patches applied:

```
cd <your-gazebo-source-dir>
hg checkout applied-patches-2657-2709
```

*Or* you can apply the patches yourself:

```
cd <your-gazebo-source-dir>
<possibly create a branch for your applied patches>
hg import <path-to-collision-benchmark>/patches/gazebo-transport-patch-pr-2657.patch.diff
hg import <path-to-collision-benchmark>/patches/gazebo-patch-pr-2709.patch.diff
```

And then build and install your gazebo source as usual.

```
cd build
make -j8
make install
```

Don't forget to source
``<your-gazebo-install-path>/share/setup.sh`` to set up the
gazebo environment variables.

Also, if you install gazebo to a custom path, don't forget to add the bin and
lib directories to the ``PATH`` and ``LD_LIBARY_PATH`` environment variables.
Example in .bashrc:

```bash
export PATH=${PATH}:<your-gazebo-install-path>/bin
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:<your-gazebo-install-path>/lib
source <your-gazebo-install-path>/share/gazebo/setup.sh
```

### Compile and Setup

```
cd <path-to-collision-benchmark-clone>
cd build
cmake -DCMAKE_INSTALL_PREIFIX=<your-install-path> ..
make
make tests
make install
```

Make sure that:

1. the library ``libcollision_benchmark_gui.so`` compiled by this project (installed to ``<your-install-path>/lib``)
is in your GAZEBO_PLUGIN_PATH, and
2. that you add ``<your-install-path>/share`` to your GAZEBO_RESOURCE_PATH.
3. You may also want to add the ``<your-install-path>/bin`` path to your PATH.

Moreover, in order to be able to visualize all models you saved with the test
framework using gzclient, you will need to have the directory
``<temp-path>/.gazebo/models`` in your ``GAZEBO_RESOURCE_PATH``.
``<temp-path>`` should be your default system path temp folder
(more specifically, the one returned by ``gazebo::common::SystemPaths::TmpPath()``).
This is required for generated mesh shapes which have to be written to file
(because SDF reads meshes from file).

Also don't forget to add ``<your-install-path>/lib`` to
your ``LD_LIBRARY_PATH``.

Example setup in your .bashrc:

```bash
export PATH=${PATH}:<your-install-path>/bin
export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:<your-install-path>/lib/
export GAZEBO_RESOURCE_PATH=${GAZEBO_RESOURCE_PATH}:<your-install-path>/share:/tmp/.gazebo/models
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:<your-gazebo-install-path>/lib:/<your-install-path>/lib/
```
