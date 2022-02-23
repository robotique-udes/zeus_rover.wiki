## Settuper CAN-bus sur Jetson
[CanBus Server (installed on Jetson).pdf](https://github.com/STEVE-Rover/steve_rover/files/8099213/CanBus.Server.installed.on.Jetson.pdf)


## Install WPIlib in the jetson:
1. Clone the repo from github 
> https://github.com/wpilibsuite/allwpilib

2. Install it (See README and README-CMAKE):
``` bash
sudo apt install openjdk-11-jdk
cd
mkdir wpilib
cd ./wpilib
cmake ~/<path_to_wpilib_repo> -DWITH_JAVA=OFF
make -j6
sudo make install
```

https://docs.ctre-phoenix.com/en/stable/ch06b_PrepLinuxRobot.html