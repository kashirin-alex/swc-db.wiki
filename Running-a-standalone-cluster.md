
#### STARTING-UP
Edit the necessary configuration in /opt/swcdb/etc/swcdb/*.cfg

###### STANDALONE
```bash
cd /opt/swcdb;
mkdir -p var/log/swcdb; # re-config "swc.logging.path" for other path
```
> start as a local cluster
```bash
cd sbin;
./swcdb_cluster start;
```
or 
> start independently 
```bash
cd bin;
# START SWCDB-FS-BROKER 
./swcdbFsBroker --daemon;
# START SWCDB-MANAGER
./swcdbManager --debug --host=localhost --daemon;
# START SWCDB-RANGER
./swcdbRanger --daemon;
# START SWCDB-THRIFT-BROKER
./swcdbThriftBroker --host=localhost --daemon;
```

###### DISTRIBUTED CLUSTER
configure /opt/swcdb/etc/swcdb/swc.cluster.cfg
```bash
cd /opt/swcdb/sbin/;
./swcdb_cluster --help; # for available tasks:
./swcdb_cluster deploy 
./swcdb_cluster start
```

or on each server:
```bash
cd /opt/swcdb;
mkdir -p var/log/swcdb; # re-config "swc.logging.path" for other path
cd bin;
# START SWCDB-FS-BROKER 
./swcdbFsBroker --daemon;
# START SWCDB-MANAGER
./swcdbManager --debug --daemon; # (on the corresponing hosts of "swc.mngr.host" in cfg)
# START SWCDB-RANGER
./swcdbRanger --daemon;
# START SWCDB-THRIFT-BROKER
./swcdbThriftBroker --host=localhost --daemon;
```


#### SHUTTING-DOWN
> by sending a SIGINT
```bash
ps aux | grep swcdbRanger
kill pid; # -9 for instant/ungracefull shutdown
the same for swcdbManager, swcdbFsBroker and swcdbThriftBroker
```
> by stop command with swcdb_cluster on a local/distributed cluster
```bash
/opt/swcdb/sbin/swcdb_cluster stop
```