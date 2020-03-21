# Linux Server configuration
**Original Author : [Cometo](https://github.com/comet0)**
<br>**Rewrote by [Jus de Patate_](https://github.com/jusdepatate)** in 2020
## Arch Linux

### Requirements
* `cmake`
* `git`
* `base-devel`
* `mariadb-clients`
* `zlib`
* `boost`
* `boost-libs`
* `utf8cpp`

### Install requirements from core/extra/community
```
sudo pacman -S cmake git base-devel mariadb zlib boost boost-libs utf8ccp
```

### Setup:
```
git clone https://github.com/evemuproject/evemu_server.git evemu
cd evemu
mkdir build && cd build
cmake ../.
make -j$(nproc) eve-server
```

### Wait for the compiler to finish
```
mkdir -p ./server/{bin,etc,log}
cp ./src/eve-server/eve-server ./server/bin/
cp ./../utils/devtools.raw ./server/bin/
cp ./../utils/eve-server.xml ./server/etc/
cp ./../utils/log.ini ./server/etc/
```

### Configure DB
```
# Run these commands only if it's the first time you install MariaDB:
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
sudo systemctl start mariadb
sudo mysql_secure_installation
```

Now run the [MySQL setup](https://github.com/evemuproject/evemu_server/wiki/Linux-MySQL-Setup)


### Finally run the server
```
cd ./server/bin
./eve-server
```