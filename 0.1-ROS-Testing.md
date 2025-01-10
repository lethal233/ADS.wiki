## References

1. https://wiki.ros.org/Quality/Tutorials/UnitTesting



## Levels of testing

### Level 1. Library unit test ([unittest](https://wiki.ros.org/unittest), [gtest](https://wiki.ros.org/gtest))

a library unit test should test your code without ROS (if you are having hard time testing without ROS, you probably need to refactor your library). Make sure that your underlying functions are separated out and well tested with both common, edge, and error inputs. Make sure that the pre- and post- conditions of your methods are well tested. Also make sure that the behavior of your code under these various conditions is well documented.

e.g., ROS-free library (e.g. some math routines): this will likely level 1 testing

### Level 2. ROS node unit test ([rostest](https://wiki.ros.org/rostest) + [unittest](https://wiki.ros.org/unittest)/[gtest](https://wiki.ros.org/gtest))

node unit tests start up your node and test its external API, i.e. published topics, subscribed topics, and services.

e.g., ROS service: most ROS services will only need to be tested at the levels 1 and 2. The level 2 testing should hammer the API as much as possible to make sure there are no underlying threading or performance issues.

### Level 3. ROS nodes integration / regression test ([rostest](https://wiki.ros.org/rostest) + [unittest](https://wiki.ros.org/unittest)/[gtest](https://wiki.ros.org/gtest))

integration tests start up multiple nodes and test that they all work together as expected. Debugging a collection of ROS nodes is like debugging multi-threaded code: it can deadlock, there can be race conditions, etc... An integration test is often the best way of uncovering the bugs.

e.g., ROS node publisher/subscriber: most ROS nodes will need to be tested at all three levels. Level 1 will test underlying functionality. Level 2 tests the functionality at the ROS level and level 3 attempts to uncover race and deadlock conditions.


### Keep in mind

For regression tests, it is always best to write them at the lowest possible level, where the problem is exhibited.


### For our research

The difficult part is to write Level 2 tests.


