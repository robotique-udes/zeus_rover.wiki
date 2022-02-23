First install WPIlib in the jetson:
1. Clone the repo from github 
> https://github.com/wpilibsuite/allwpilib
2. Install it (See README and README-CMAKE):
``` bash
cd
mkdir wpilib
cd ./wpilib
cmake ~/<path_to_wpilib_repo> -DWITH_JAVA=OFF
make
```

https://docs.ctre-phoenix.com/en/stable/ch06b_PrepLinuxRobot.html