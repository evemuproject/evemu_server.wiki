# Linux Server configuration
**Original Author : [Cometo](https://github.com/comet0)**
#### Arch Linux

    Requirements
    * cmake-2
    * git
    * base-devel
    * mariadb-clients
    * zlib
    * boost
    * boost-libs
    * aur/utf8cpp

    Install requirements from core/extra/community/aut
    $ yaourt -S cmake-2 git base-devel mariadb-clients zlib boost boost-libs aur/utf8ccp
	
    Setup:
    $ git clone https://github.com/evemuproject/evemu_server.git evemu
    $ cd evemu
    $ mkcd build
    $ cmake-2 ../.
    $ make -j$(nproc) eve-server
 	
    Wait for the compiler to finish
    $ mkdir -p ./server/{bin,etc,log}
    $ cp ./src/eve-server/eve-server ./server/bin/
    $ cp ./../utils/devtools.raw ./server/bin/
    $ cp ./../utils/eve-server.xml ./server/etc/
    $ cp ./../utils/log.ini ./server/etc/
    
    Edit the eve-server.xml file and fill in your db settings
    $ nano ./server/etc/eve-server.xml
    
    Finally run the server
    $ cd ./server/bin
    $ ./eve-server
    