
# Binaries

## Download stable binaries

All versions of Gvns are built and available for download at https://github.com/AMTcommunity/go-vnscoin/releases.

The download page provides an installer as well as a zip file. The installer puts gvns into your
PATH automatically. The zip file contains the command files and can be used without installing.

1. Download zip file
1. Extract gvns-ubuntu-v2.0.1-release from zip,rename it to gvns
1. Open a command prompt
1. cd <path to gvns>
1. open gvns

## Node operating environment
* Operating System：Ubuntu
* Node program    ：Gvns

## Install dependencies
#### Please execute the following commands one by one in the terminal
```shell script
    sudo apt-get update
    sudo apt-get install build-essential
    sudo apt-get install g++
    sudo apt-get install python-dev
    sudo apt-get install autotools-dev
    sudo apt-get install libicu-dev
    sudo apt-get install libbz2-dev
    sudo apt-get install libboost-all-dev
```
#### Download, extract, compile, and install Boost C ++ Libraries(Version 1.58.0)
##### please execute the following commands one by one in the terminal
```shell script
    wget -O boost_1_58_0.tar.gz http://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.tar.gz/download
    tar xzvf boost_1_58_0.tar.gz
    cd ~/boost_1_58_0
    sudo ./bootstrap.sh --prefix=/usr/local
    sudo ./b2 install --prefix=/usr/local
    sudo ldconfig -v
```

## Run command in terminal

```shell script
nohup ./gvns --rpc --rpcapi="db,vns,net,web3,personal" --rpcaddr "0.0.0.0"  --datadir node &

```
##### Parameter Description
    --rpc        Enable the HTTP-RPC server
    --rpcaddr    HTTP-RPC server listening interface (default: "localhost")
    --datadir    Data directory for the databases and keystore
    
see more [Command-Line-Options](https://github.com/AMTcommunity/go-vnscoin/wiki/Command-Line-Options)

## Open server port
#### Query server firewall status :
        sudo ufw status  
#### Enable server firewall       : 
        sudo ufw enable
#### Turn off server firewall     : 
        sudo ufw disable
#### Open server port             : 
        sudo ufw allow 22
        sudo ufw allow 8585
        sudo ufw allow 30322

Note: If it is Alibaba Cloud server, you need to log in to the cloud server with Alibaba account and open port 8585.



