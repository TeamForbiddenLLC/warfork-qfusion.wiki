# 1. Compiling

**Warfork Releases are compiled with Ubuntu 14 LTS (Trusty Tahr) at the moment.**

## 1.1. Install dependencies

### Ubuntu 14 LTS (Trusty Tahr), Ubuntu 16 LTS (Xenial Xerus), or Ubuntu 18 LTS (Bionic Beaver)
```
sudo apt-get -y --force-yes install clang cmake build-essential libsdl2-dev libopenal-dev libvorbis-dev libfreetype6-dev libcurl4-gnutls-dev git zip unzip
```
### Fedora
```
sudo dnf install -y clang cmake @development-tools SDL2-devel openal-soft-devel libvorbis-devel freetype-devel libcurl-devel git zip unzip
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

## 1.5. Assets
```
cd ../assets/data0_000_21 && zip -r data0_000_21.pk3 * && mv data0_000_21.pk3 ../../source/build/basewf && cd .. && cd ../assets/data0_000_21pure && zip -r data0_000_21pure.pk3 * && mv data0_000_21pure.pk3 ../../source/build/basewf && cd .. && cd ../assets/data0_21 && zip -r data0_21.pk3 * && mv data0_21.pk3 ../../source/build/basewf && cd .. && cd ../assets/data0_21pure && zip -r data0_21pure.pk3 * && mv data0_21pure.pk3 ../../source/build/basewf && cd .. && cd ../assets/data1_21pure && zip -r data1_21pure.pk3 * && mv data1_21pure.pk3 ../../source/build/basewf && cd .. && cp -R profiles ../source/build/basewf && cp -R configs ../source/build/basewf && cp * ../source/build/basewf
```

## 1.6. Run Warfork

```
cd ../source/build
chmod +x warfork.x86_64
./warfork.x86_64
```
Note: You will not be able to connect to servers with sv_pure 1 enabled.

## 1.7 Update

Once you have the git repository cloned and setup, you don't need to repeat the previous steps. To keep your binaries and assets updated, run the following commands (assuming you're in the root directory of the cloned repository):

```
git pull
cd source && make
cd ../assets/data0_000_21 && zip -r data0_000_21.pk3 * && mv data0_000_21.pk3 ../../source/build/basewf && cd .. && cd ../assets/data0_000_21pure && zip -r data0_000_21pure.pk3 * && mv data0_000_21pure.pk3 ../../source/build/basewf && cd .. && cd ../assets/data0_21 && zip -r data0_21.pk3 * && mv data0_21.pk3 ../../source/build/basewf && cd .. && cd ../assets/data0_21pure && zip -r data0_21pure.pk3 * && mv data0_21pure.pk3 ../../source/build/basewf && cd .. && cd ../assets/data1_21pure && zip -r data1_21pure.pk3 * && mv data1_21pure.pk3 ../../source/build/basewf && cd .. && cp -R profiles ../source/build/basewf && cp -R configs ../source/build/basewf && cp * ../source/build/basewf
```