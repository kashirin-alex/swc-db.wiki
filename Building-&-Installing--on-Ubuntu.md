#### Prerequisites:
```bash
apt- get update;
apt-get install -y git;
apt-get install -y cmake build-essential \
 libasio-dev libre2-dev \
 libz-dev libsnappy-dev libzstd-dev \
 libssl-dev \
 libeditline-dev \
 libevent-dev; 

```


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
make test
```
