Another simple step-by-step recipe from **DaVinci** (tested on Ubuntu 11.04-15.04, XUbuntu 14.04 and Debian 9):

**1** - Install your Debian-based OS (Debian, \*Ubuntu, Linux Mint, ...)

**2** - If Git is not installed - do it:
```
sudo apt install git
```
**3** - Install CMake:
```
sudo apt install cmake
```
Even though it pulls the latest 3.7.2 version, it works just fine.

**4** - Create a workspace for our project and cd into it:
```
mkdir evemu
cd evemu
```

**5** - Clone the repository into this folder:
```
git clone git://github.com/evemuproject/evemu_server.git
```

**6** - Create a build directory and cd into it:
```
mkdir build
cd build
```

**7** - Run CMake through our repository:
```
cmake ../
```
the "../" means that CMake will run outside the current (build) folder, which is our "evemu" folder, which contains our sources.

**8** - If project generation went good, compile the server:
```
make
```
**9** - Voilà! Wait for compilation to finish and do the mysql configuration:

[MySQL tutorial](https://github.com/evemuproject/evemu_server/wiki/Linux-MySQL-Setup)

**10** - GG! It should be working now, get your binary in `evemu_server/build/server/bin` folder.