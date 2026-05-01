# Particle Filter

Range_LibC dependency install:
`git clone https://github.com/f1tenth/range_libc.git`
`cd range_libc/pywrapper`
`sudo WITH_CUDA=ON python3 setup.py install`

NVCC dependency:
`sudo apt install nvidia-cuda-toolkit`

Other dependecies:
`sudo pip install cython`
`sudo pip install transforms3d`

Particle filter install:
`cd "$HOME/sim_ws/src"`
`git clone https://github.com/f1tenth/particle_filter.git`
`cd "$HOME/sim_ws"`
`rosdep install -r --from-paths src --ignore-src --rosdistro foxy -y`
`colcon build`


# Slam Toolbox

Install:
`sudo apt install ros-foxy-slam-toolbox`
Launch:
`ros2 launch slam_toolbox online_async_launch.py params_file:=/<param-path>`