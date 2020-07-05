
#### Prerequisites:
```bash
apt-get update;
apt-get install -y libtcmalloc-minimal4 libre2-5 libsnappy1v5 libthrift-0.13.0;

```
##### For swcdb_cluster
```bash
apt-get install -y python3-pip;
python3 -m pip install fabric;

```

_**swcdb_cluster** requires password-less ssh authentication_
```bash
ssh-keygen -t rsa;
cat /root/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys;
ssh-keyscan -t rsa localhost,ip6-localhost,localhost.localdomain,::1,::,127.0.0.1 >> ~/.ssh/known_hosts;
```


***

#### Getting the SWC-DB package:
_installation path defaults to **"/opt/swcdb"**_
```bash
wget https://github.com/kashirin-alex/swc-db/releases/download/untagged-455abed9cb6729803428/swcdb_0.0.1-0.3.0.debug_amd64.deb
dpkg -i swcdb_0.0.1-0.3.0.debug_amd64.deb;

```

```bash
python3 -m pip install thrift /opt/swcdb/lib/py/swcdb-0.3.0.tar.gz;

```
***

#### Running:

 * [Running a standalone cluster](https://github.com/kashirin-alex/swc-db/wiki/Running-a-standalone-cluster)
 * [Running a distributed cluster](https://github.com/kashirin-alex/swc-db/wiki/Running-a-distributed-cluster)

***

