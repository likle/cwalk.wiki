In order to get the source, you will have to download it. You can do so using git (or download it from [here](https://github.com/likle/cwalk/archive/stable.zip)).
```bash
git clone -b stable git@github.com:likle/cwalk.git
```

## Using Windows
Visual Studio 2017 is recommended, then you can just open the source using ``File -> Open -> CMake...``. You can use Visual Studio to compile the source and debug the code. Make sure you have the CMake and C/C++ features enabled.

## Using Ubuntu
You will need [CMake](https://cmake.org/download/) and either gcc or clang installed. On Ubuntu you can use the following to compile ``cwalk``:
```bash
sudo apt-get install build-essential cmake
mkdir cwalk/build
cd cwalk/build
cmake ..
make
```

## Using MacOS
You will need [CMake](https://cmake.org/download/) and either gcc or clang installed. On MacOS you can use the following to compile ``cwalk``:
```
brew install cmake gcc
mkdir cwalk/build
cd cwalk/build
cmake ..
make
```