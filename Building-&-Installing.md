### BUILD & INSTALL

#### Prerequisites: 
  * [GCC c++2a+](https://gcc.gnu.org/)
  * [ASIO 1.16+](https://github.com/chriskohlhoff/asio)
  * [libtcmalloc](https://github.com/gperftools/gperftools) - optional
  * [libre2](https://github.com/google/re2)
  * [libsnappy](https://github.com/google/snappy)
  * [libzlib](https://www.zlib.net/)
  * [libzstd](https://github.com/facebook/zstd)
  * [libopenssl TLS-1.3](https://www.openssl.org/)
  * [libeditline](https://github.com/troglobit/editline) 
  * Hadoop-JVM FsBroker requires - optional:
    * [Apache-Hadoop + libhdfs](https://github.com/apache/hadoop/tree/trunk/hadoop-hdfs-project/hadoop-hdfs-native-client/src/main/native/libhdfs)
    * [Java(openjdk 12.0.1) - libjvm, libjava, libverify](https://jdk.java.net/java-se-ri/12)
  * Hadoop FsBroker requires - optional:
    * [Apache-Hadoop + libhdfspp](https://github.com/apache/hadoop/tree/trunk/hadoop-hdfs-project/hadoop-hdfs-native-client/src/main/native/libhdfspp)
    * [libprotobuf](https://github.com/protocolbuffers/protobuf)
  * Thrift Broker requires - optional:
    * [Apache Thrift 0.13.0+](https://github.com/apache/thrift)
    * [libevent 2.1.11+](http://github.com/libevent/libevent)
  * Thrift c_glib client & PAM module, require - optional:
    * [libglib-2.0](https://developer.gnome.org/glib/2.64/)
    * [libgobject-2.0](https://developer.gnome.org/gobject/2.64/)
    * [libffi](http://github.com/libffi/libffi/)
    * [libpcre 1](https://pcre.org/)
  * [fabric-pylib](https://github.com/fabric/fabric) - optional (sbin/swcdb_cluster)
  * [doxygen](https://github.com/doxygen/doxygen) - optional
  * *-DO_LEVEL > 4 require static libraries*


#### Building: 
```bash
git clone https://github.com/kashirin-alex/swc-db.git
mkdir swcdb; cd swcdb;
```

```cmake
cmake ../swc-db \
 -DO_LEVEL=6 -DSWC_IMPL_SOURCE=ON \
 -DSWC_BUILTIN_FS=local,broker -DSWC_LANGUAGES=ALL \
 -DCMAKE_SKIP_RPATH=OFF -DCMAKE_INSTALL_PREFIX=/opt/swcdb \
 -DSWC_DOCUMENTATION=OFF \
 -DCMAKE_BUILD_TYPE=Release
```

#### Installing & Testing: 
```bash
make -j8 install
```

```bash
cd /opt/swcdb; # re-config "swc.logging.path" for other path
mkdir -p var/log/swcdb;

make test
```