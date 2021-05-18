If you want to build an old version of the libtorrent python bindings suitable for this add-on (i.e. using python 2.x) you will find useful information on this page.

# Build scripts

First of all you will find very comprehensive and useful information here: http://xbmc.ru/forum/showthread.php?t=4728

Here are some scripts that were used to compile the version 1.1.11:

<details>
  <summary>Linux ARM</summary>
  
  ```shell
#!/bin/bash

# Print each command before execution
set -x
# Exit on first error
set -e

BOOST_VERSION=1.64.0
LIBTORRENT_VERSION=1.1.11

# common
apt-get update
apt-get install -y curl g++ make automake autoconf libtool python-dev libssl-dev

# TODO: change this path
ROOT_DIR=""

BUILD_DIR="${ROOT_DIR}/build"
mkdir -p ${BUILD_DIR}

# boost
BST_VERSION=`echo ${BOOST_VERSION} | sed 's/\\./_/g'`
BOOST_DIR="${ROOT_DIR}/boost"
mkdir -p ${BOOST_DIR}
cd ${BUILD_DIR}
curl -L http://sourceforge.net/projects/boost/files/boost/${BOOST_VERSION}/boost_${BST_VERSION}.tar.bz2/download | tar xvj
cd boost_${BST_VERSION}
./bootstrap.sh --prefix=${BOOST_DIR}
./b2 --with-date_time --with-system --with-python --with-chrono --with-random --prefix=${BOOST_DIR} link=static variant=release threading=multi target-os=linux optimization=space install

# libtorrent
LT_VERSION=`echo ${LIBTORRENT_VERSION} | sed 's/\\./_/g'`
cd ${BUILD_DIR}
curl -L https://github.com/arvidn/libtorrent/archive/refs/tags/libtorrent_${LT_VERSION}.tar.gz | tar xvz
cd ./libtorrent-libtorrent_${LT_VERSION}
./bootstrap.sh --enable-python-binding --enable-static --disable-shared --disable-pool-allocators --enable-encryption --with-openssl=/usr --with-boost=${BOOST_DIR} --with-boost-libdir=${BOOST_DIR}/lib
make
  ```
</details>

⚠️ Note: on slow devices (like Raspberry PI) you may need to increase the swap space otherwise you may get a `fatal error` while building without additional information. To create a swap file, follow [this](https://askubuntu.com/a/796997).

<details>
  <summary>MacOS</summary>
  
  ```shell
#!/usr/bin/bash

# TODO: change this path
ROOT_DIR=""
mkdir -p ${ROOT_DIR}
cd ${ROOT_DIR}

# Boost
BOOST_DIR="${ROOT_DIR}/boost-build"
mkdir -p ${BOOST_DIR}
git clone https://github.com/boostorg/boost.git
cd boost
git checkout boost-1.64.0
git submodule update --init --recursive
./bootstrap.sh --prefix=${BOOST_DIR}
./b2 --with-date_time --with-system --with-python --with-chrono --with-random --prefix=${BOOST_DIR} link=static variant=release threading=multi target-os=darwin optimization=space install

# Libtorrent
cd ${ROOT_DIR}
git clone https://github.com/arvidn/libtorrent.git
cd libtorrent
git checkout libtorrent-1_1_1
git submodule update --init --recursive
# The path to OpenSSL in the bootstrap command must be updated for your machine
./bootstrap.sh --enable-python-binding --enable-static --disable-shared --disable-pool-allocators --enable-encryption --with-openssl=/usr/local/opt/openssl@1.1/ --with-boost=${BOOST_DIR} --with-boost-libdir=${BOOST_DIR}/lib/
make -j9
  ```
</details>

⚠️ If you compile a different version of libtorrent there may be additional boost libraries that are required so you may have to add more switches in the `b2` command (`--with-xxxx`)

# Debugging and post-processing

The compiled library is usually quite big so you may use the `strip` command to remove the symbols and decrease (drastically) its size.

Moreover you may get more information about an already compiled library with the following commands:
* `ldd` ➡️ Linux command which lists the dependencies of an object (very useful to know if a library was built with OpenSSL for intance)
* `objdump` ➡️ Linux command which prints many information about an object
* `otool` ➡️ MacOS equivalent to `ldd`