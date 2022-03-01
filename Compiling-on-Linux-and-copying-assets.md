# 1. Compiling on Ubuntu 16 LTS (Xenial Xerus)

**Note: This guide will only be maintained for Xenial Xerus since Warfork releases are built with it.**

## 1.1. Install dependencies
```
sudo apt-get -y --force-yes install clang cmake build-essential libsdl2-dev libopenal-dev libvorbis-dev libtheora-dev libfreetype6-dev zlib1g-dev libcurl4-gnutls-dev git
```

## 1.2. Clone git repository
```
git clone https://github.com/TeamForbiddenLLC/warfork-qfusion.git
```

## 1.3a. **WITHOUT STEAMLIB SUPPORT** --- Generate the Makefile using CMake
```
cd ./warfork-qfusion/source/; cmake .
```

## 1.3b. **WITH STEAMLIB SUPPORT** --- Generate the Makefile using CMake

Copy the Steamworks SDK (You must be a Steamworks Partner to download the SDK -- Learn more: https://partner.steamgames.com/) to ./warfork-qfusion/third-party/steamworks

```
cd ./warfork-qfusion/source/; cmake -DBUILD_STEAMLIB=1 .
```

## 1.4. Run make
```
make -j8
```

Once you have the git repository cloned and setup, you don't need to repeat steps 1.1 and 1.2. To keep your binaries updated, run the following commands (assuming you're in the root directory of the cloned repository):

```
git pull
git submodule update --recursive
cd source && make
```

## 1.5. Assets
```
Check back later.
```

## 1.6. Run Warfork

```
cd build
chmod +x warfork.x86_64
./warfork.x86_64
```
Note: You will not be able to connect to servers with sv_pure 1 enabled.