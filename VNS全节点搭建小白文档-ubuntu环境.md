
## 下载Gvns节点程序

下载地址： https://github.com/AMTcommunity/go-vnscoin/releases.
#### 云服务器下载命令：
    wget -O gvns-ubuntu-v2.0.1.zip https://github.com/AMTcommunity/go-vnscoin/releases/download/v2.0.1/gvns-ubuntu-v2.0.1.zip

操作步骤如下：
1. 下载zip压缩文件
1. 解压zip文件,并将解压后的文件'gvns-ubuntu-v2.0.1-release'重命名为 'gvns'
1. 打开终端命令行窗口
1. 进入'gvns'所在目录
1. 运行 gvns程序

## 节点运行环境
* 操作系统：Ubuntu
* 节点程序：Gvns

## 安装依赖包
#### 请在Ubuntu系统的终端窗口内逐条执行以下命令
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
#### 下载、解压缩、编译、安装 Boost C++库 （版本为1.58.0，具体安装命令如下）
##### 下载方法：
###### 方法一：直接下载(速度比较慢)：
    wget -O boost_1_58_0.tar.gz http://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.tar.gz/download
###### 方法二：如已在本机下载好boost库安装文件，请直接本机文件远程上传
远程上传命令：$ scp -r 本地文件名 远程登录服务器用户名@远程服务器ip地址:/文件上传目录
```shell script
scp -r boost_1_58_0.tar.gz root@139.59.250.52:/root/htmltitle/
``` 
请逐条执行以下命令：
```shell script 
    tar xzvf boost_1_58_0.tar.gz
    cd ~/boost_1_58_0
    sudo ./bootstrap.sh --prefix=/usr/local
    sudo ./b2 install --prefix=/usr/local
    sudo ldconfig -v
```

## 运行Gvns节点程序：
* 'fast'同步模式:(默认模式，获取所有历史区块的header、body数据，但不执行其中的任何交易，所以也无法验证区块头中的三个状态根。)，同步完成后，数据量约为'full'模式的十分之一。以下为终端运行命令
```shell script
nohup ./gvns --rpc --rpcapi="db,vns,net,web3,personal" --rpcaddr "0.0.0.0"  --datadir node &
```
* 'full'同步模式:：(同步完整的区块信息，获取所有历史区块的header、body数据，从创始块开始校验每一个元素，并顺序执行其中的所有交易，验证区块头中的三个状态根)，以下为终端运行命令
```shell script
nohup ./gvns --rpc --rpcapi="db,vns,net,web3,personal" --rpcaddr "0.0.0.0" --syncmode "full"  --datadir node &
```
###### 注意：'nuhup xxx &'为后台运行命令，去掉'nuhup'与 '&'可在终端实时显示日志信息
##### 参数说明
    --rpc        启用HTTP-RPC服务
    --rpcaddr    HTTP-RPC服务器侦听接口（默认：'localhost'）
    --datadir    数据库和密钥库的数据存储目录
    --syncmode   同步模式(full,fast,light)
    
更多参数说明[Command-Line-Options](https://github.com/AMTcommunity/go-vnscoin/wiki/Command-Line-Options)

## 服务器设置
* 查询服务器防火墙状态: 
```shell script
sudo ufw status
```       
###### 注意：启用防火墙之前，请至少开放远程登录端口(默认22端口)，否者只能通过其他方式远程登录服务器，如腾讯云的VNC远程登录.
* 启用服务器防火墙: 
```shell script
sudo ufw enable
```
* 关闭服务器防火墙: 
```shell script
sudo ufw disable
```
* 打开服务器端口: 
```shell script
sudo ufw allow 22		
sudo ufw allow 8585
sudo ufw allow 30322 
```

###### 注：如果是阿里云服务器，需要使用阿里的账号登录云服务器，在云服务器的安全组设置里放开8585端口，8585是Gvns节点的RPC调用端口，30322是Gvns使用的P2P通信端口



