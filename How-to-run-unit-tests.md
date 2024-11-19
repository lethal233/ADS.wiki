# References
https://autowarefoundation.github.io/autoware-documentation/galactic/contributing/testing-guidelines/unit-testing/

# Steps
1. Pull the docker image
Since the original [link](https://ghcr.io/v2/autowarefoundation/autoware-universe/manifests/latest-cuda) was expired, we have to pull the docker image from
```sh
docker pull togettoyou/ghcr.io.autowarefoundation.autoware-universe:latest-cuda
```
2. Step into the docker
```sh
rocker --nvidia --x11 --user --volume ./autoware --volume ./autoware/autoware_map --name <YOUR_DOCKER_CONTAINER_IDENTIFIER> -- togettoyou/ghcr.io.autowarefoundation.autoware-universe:latest-cuda
```
3. Prepare the env:

```sh
sudo apt update
rosdep update
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO

sudo apt install -y vim sqlite3 libwebkit2gtk-4.1-0 libjavascriptcoregtk-4.1-0 libsoup-3.0-0 libsoup-3.0-common libqt5charts5-dev
pip3 install --upgrade setuptools
```

4. Install Autoware with `BUILD_TESTING=ON`
```sh
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
```

5. Run unit tests using
```sh
colcon test --packages-select <package_name>
```

6. Check the test results
```
colcon test-result --verbose
```
