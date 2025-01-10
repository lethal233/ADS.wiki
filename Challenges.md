# Challenges

## Write test cases

There could be [three levels of ROS Testing](https://github.com/lethal233/ADS/wiki/ROS-Testing).

I have tried to solve the problems related to [Unit tests](https://github.com/lethal233/ADS/wiki/Write-Tests): 

- [x] Can write test cases (it can be challenging and time-consuming to write test cases for certain PRs).
- [x] Can run test cases.
- [ ] Make test cases fail (including mocking the input).
- [ ] How can we effectively evaluate the tests we write?

## Version Control & Build

Autoware comprises various components that are integrated to function as a whole. We must ensure that all other components have the corresponding version when checking out a component (for instance, Autoware.universe) to a specific commit version.

- [ ] Code refactoring: classes were replaced with new class(es)
- [ ] Build time concern: it takes at least 20 minutes to build Autoware on a specific version (on Yuqi's workstation)
