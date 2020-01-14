
# Binaries

## 1. Install dependencies
#### Building from source
##### Download, extract, compile, and install Boost C ++ Libraries(Version 1.58.0 or above)
* [Download Boost](https://www.boost.org/users/download/) 
* Unzip it in any directory, such as `/usr/local/boost_1_58_0`
* Please execute the following commands one by one in the terminal
```shell script
    cd /usr/local/boost_1_58_0
    ./bootstrap.sh
    ./b2 headers
    ./b2
```
### or
##### Install with Homebrew
* Download and install:[Homebrew](https://brew.sh/)
* Execute the following command in the terminal
```shell script
    brew install boost
```

## 2. Download stable Gvns binaries

All versions of Gvns are built and available for download at https://github.com/AMTcommunity/go-vnscoin/releases.

The download page provides an installer as well as a zip file. The installer puts gvns into your
PATH automatically. The zip file contains the command .exe files and can be used without installing.

1. Download zip file
1. Extract gvns-MacOS-v2.0.1-release from zip,rename it to gvns
1. Open a command prompt
1. cd <path to gvns>
1. open gvns


### Note:if you see some errors related to header files of Mac OS system library, install XCode Command Line Tools, and try again.

```shell
xcode-select --install
```

