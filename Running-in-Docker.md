
# Running in Docker

#### [Download Docker and get started](https://www.docker.com/get-started)

## Please execute the following commands one by one in the terminal
#### Pull ubuntu image,create new container,run this container in fake terminal
```shell script
    $ docker pull ubuntu
    $ docker run -itd --name ubuntu-test ubuntu
    $ docker run -it -v /Users/alice/<path to gvns>:/usr/xxx -p 8585:8585 -p 30322:30322 ubuntu-test /bin/bash
```

#### Install dependencies on Ubuntu OS
```
    # sudo apt-get update
    # sudo apt-get install build-essential
    # sudo apt-get install g++
    # sudo apt-get install python-dev
    # sudo apt-get install autotools-dev
    # sudo apt-get install libicu-dev
    # sudo apt-get install build-essential
    # sudo apt-get install libbz2-dev
    # sudo apt-get install libboost-all-dev

    # wget -O boost_1_58_0.tar.gz http://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.tar.gz/download
    # tar xzvf boost_1_58_0.tar.gz
    # cd ~/boost_1_58_0
    # sudo ./bootstrap.sh --prefix=/usr/local
    # sudo ./b2 install --prefix=/usr/local
    # sudo ldconfig -v
    
```

## Start a gvns node with:

#### Run command in terminal

```shell script
nohup ./gvns --rpc --rpcapi="db,vns,net,web3,personal" --rpcaddr "0.0.0.0"  --datadir node &

```
##### Parameter Description
    --rpc        Enable the HTTP-RPC server
    --rpcaddr    HTTP-RPC server listening interface (default: "localhost")
    --datadir    Data directory for the databases and keystore
    
see more [Command-Line-Options](https://github.com/AMTcommunity/go-vnscoin/wiki/Command-Line-Options)


