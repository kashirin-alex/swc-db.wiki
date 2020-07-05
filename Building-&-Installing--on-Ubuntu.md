
#### Get the SWC-DB source:
```bash
apt-get update;
apt-get install -y git;

git clone https://github.com/kashirin-alex/swc-db.git;
mkdir swcdb; cd swcdb;
```

***

#### Prerequisites:
```bash
apt-get install -y cmake build-essential \
 libasio-dev libre2-dev \
 libz-dev libsnappy-dev libzstd-dev \
 libssl-dev \
 libreadline-dev;
```

##### if libasio-dev under version asio-1.16
_use latest version from https://sourceforge.net/projects/asio/_
```bash
mkdir ../asio; cd ../asio;
wget https://sourceforge.net/projects/asio/files/asio/1.16.1%20%28Stable%29/asio-1.16.1.tar.gz/download \
 -O asio-1.16.1.tar.gz;
tar -xf asio-1.16.1.tar.gz;

ASIO_INCLUDE_PATH="$(pwd)/asio-1.16.1/include"
cd ../swcdb;
```

#### Prerequisites Optional

##### Memory Allocator
   * _default (Compiler's)_
   * _TCMALLOC_
     ```bash
     apt-get install -y libgoogle-perftools-dev; 
     ```

##### Thrift
```bash
apt-get install -y libboost-math-dev libevent-dev libthrift-c-glib-dev libthrift-dev; 
```
   * ###### _Thrift-Compiler: [download & install](https://thrift.apache.org/download) to generate new Thrift Files_

   * ###### _Thrift-glib_c_: (without set -DWITHOUT_THRIFT_C=ON)
     ```bash
     apt-get install -y libperl-dev libffi-dev libglib2.0-dev; 
     GLIB_INCLUDE_PATH="$(pkg-config --cflags glib-2.0 | tr ' ' ';' | sed 's/-I//g' )"
     ```
     * ###### _PAM_: (without set -DWITHOUT_PAM=ON)
       ```bash
       apt-get install -y libpam-dev;
       ```


##### Hadoop native-JVM
```bash
apt-get install -y ; # soonest
```

##### Hadoop native-CPP
```bash
apt-get install -y ; # soonest
```

##### Python (Thrift Client & swcdb_cluster)
```bash
apt-get install -y python3-pip;
python3 -m pip install fabric;
```

***

#### Building:

```cmake
cmake ../swc-db \
 -DO_LEVEL=6 -DSWC_IMPL_SOURCE=ON \
 -DSWC_BUILTIN_FS="" -DSWC_LANGUAGES=ALL \
 -DCMAKE_SKIP_RPATH=OFF -DCMAKE_INSTALL_PREFIX=/opt/swcdb \
 -DSWC_DOCUMENTATION=OFF \
 -DUSE_GNU_READLINE=ON \
 -DASIO_INCLUDE_PATH=${ASIO_INCLUDE_PATH} \
 -DWITHOUT_THRIFT_C=OFF -DGLIB_INCLUDE_PATH=${GLIB_INCLUDE_PATH} \
 -DWITHOUT_PAM=OFF \
 -DCMAKE_BUILD_TYPE=Release
```


***

#### Installing & Testing: 
```bash
make -j8 install
```

```bash
mkdir -p /opt/swcdb/var/log/swcdb; # re-config "swc.logging.path" for other path

make test;
```
