
# Binaries

## Download stable binaries

All versions of Gvns are built and available for download at https://github.com/AMTcommunity/go-vnscoin/releases.

The download page provides an installer as well as a tar.gz file. The installer puts gvns into your
PATH automatically.

1. Download tar.gz file
1. Extract gvns-v3.2.0-ubuntu from tar.gz,rename it to gvns
1. Open a command prompt
1. cd <path to gvns>
1. open gvns

## Node operating environment
* Operating System：Ubuntu
* Node program    ：Gvns


## Run command in terminal

```shell script
nohup ./gvns --rpc --rpcapi="db,vns,net,web3,personal" --rpcaddr "0.0.0.0"  --datadir node --syncmode=full  --gcmode=archive &

```
    The default cache is 128M. Recommended you adjust the cache size by adding '--cache value' to the startup command according to the server configuration. 
##### Parameter Description
    --rpc        Enable the HTTP-RPC server
    --rpcaddr    HTTP-RPC server listening interface (default: "localhost")
    --datadir    Data directory for the databases and keystore
    --cache      Megabytes of memory allocated to internal caching (min 16MB / database forced) (default: 128)
    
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



