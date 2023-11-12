`pysh` is a C++ project that uses CMake, Catch2, and Boost. Make sure you have a C++ compiler and `cmake` installed, and the Boost libraries installed with the `program_options` library. 

## Installing Boost

### macOS

```sh
./bootstrap.sh
./b2 install --with-program_options
```

### Debian-based distros

```sh
sudo apt update && sudo apt install libboost-all-dev
```

### RHEL-based distros

```sh
sudo yum install epel-release && sudo yum install boost-devel
```

### SUSE-based distros

```sh
sudo zypper install boost-devel
```

### Arch-based distros

```sh
sudo pacman -S boost
```

### Gentoo

```sh
sudo emerge dev-libs/boost
```

## Installing

In the source directory, run

```sh
cmake -S . -B build
cd build
make && sudo make install
```

On Apple Silicon Macs, you'll instead need to use `cmake -S . -B build -DCMAKE_OSX_ARCHITECTURES=arm64`.