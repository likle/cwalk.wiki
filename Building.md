In order to get the source, you will have to download it. You can do so using git (or download it from [here](https://github.com/likle/cwalk/archive/master.zip)).
```bash
git clone git@github.com:likle/cwalk.git
```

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