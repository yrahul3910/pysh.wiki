`pysh` is a C++ project that uses CMake, Catch2, and Boost. Make sure you have a C++ compiler and `cmake` installed, and the Boost libraries installed with the `program_options` and `regex` libraries.

## Installing Boost

### Using a package manager

The easiest way to set up Boost is using your [package manager](https://www.boost.org/doc/user-guide/getting-started.html). Then, change the Boost include and lib dirs in `CMakeLists.txt`, and you're done

### From source

You can also install Boost from source.

On macOS, you will need XCode Command Line Tools. Use `xcode-select --install` to install them. 

```sh
./bootstrap.sh
./b2 install --with-program_options --with-regex
```

### macOS (Apple Silicon)

On Apple Silicon, the process is a little more involved. [This solution](https://stackoverflow.com/a/69924892/2713263) builds universal libraries for Apple Silicon devices:

```sh
# Clean up any prior builds
rm -rf arm64 x86_64 universal stage bin.v2
rm -f b2 project-config*

# Build arm libraries
./bootstrap.sh cxxflags="-arch x86_64 -arch arm64" cflags="-arch x86_64 -arch arm64" linkflags="-arch x86_64 -arch arm64"
./b2 toolset=clang-darwin target-os=darwin architecture=arm abi=aapcs cxxflags="-arch arm64" cflags="-arch arm64" linkflags="-arch arm64" -a --with-program_options --with-regex
mkdir -p arm64 && cp stage/lib/*.dylib arm64

# Build x86_64 libraries
./b2 toolset=clang-darwin target-os=darwin architecture=x86 cxxflags="-arch x86_64" cflags="-arch x86_64" linkflags="-arch x86_64" abi=sysv binary-format=mach-o -a --with-program_options --with-regex
mkdir x86_64 && cp stage/lib/*.dylib x86_64
mkdir universal

# Merge architectures
for dylib in arm64/*; do 
  lipo -create -arch arm64 $dylib -arch x86_64 x86_64/$(basename $dylib) -output universal/$(basename $dylib); 
done

# Verify universal architecture
for dylib in universal/*; do
  lipo $dylib -info;
done

# Move to standard directory
sudo cp universal/* /usr/local/lib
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