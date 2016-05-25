# Install dependencies 

## Linux
### Ubuntu
```
apt-get install libbullet-dev libsfml-dev libmad0-dev
```
Ubuntu does not package the cmake configuration for glm, install 0.9.7 from https://github.com/g-truc/glm.git

## Mac OS
Mac users should install Xcode and those packages from Homebrew:
```
brew install boost bullet glm mad sfml
```

# Build
Check out the repository, using git:
```
git clone --recursive https://github.com/rwengine/openrw.git openrw
mkdir openrw-build
cd openrw-build
cmake -DCMAKE_BUILD_TYPE=Release ../openrw
make
```
## Build options
The default build configuration will only build rwgame. To build other components:
* BUILD_TESTS — Build the test suite
* BUILD_VIEWER — Build the Qt GUI for viewing data
* BUILD_SCRIPT_TOOL — Build the script disassembler


