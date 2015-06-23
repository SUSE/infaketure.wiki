## What it is?
Fakereg is a _load generator_ software for SUSE Manager, which is designed to re-play a load from a data of a real customer and virtually model the infrastructure for the SUSE Manager.

It is:

  - A load analyzer, that figures out how real customer is loaded and compares the results.

  - A load model generator, that models a reasonably similar load as supposed to be in the real environment.

  - A load model executor, that actually generates the load on the SUMA. _Currently only on one machine, future is distributed_

It is not:

  - A real-time monitoring tool, although it is using one (Performance Co-Pilot). There are other tools for this, regardless their design.

  - A virtualization infrastructure setup

## Process
Fakereg should be able to yield to the following process:

  1. Extract an _average_ load from the SUMA logs.

  2. Generate a load scenario for a client.

  3. Create a desired amount of clients.

  4. Apply the load scenario and "play" it on SUMA server.

  5. During the load scenario performance, all load is recorded.

The Fakereg is simulating the system administrator's work with the SUMA by scheduling tasks for the known clients, like package installation/update/remove etc. All these activities are causing load on the SUMA server, which is recorded by the Fakereg at the end. It is then possible to perform a CR (change request) on the SUMA server and run the whole load again.

Fakereg is designed to be able to run on a live production systems as well, without touching any other registered clients there.

## Real client vs. fake
A real client that even runs in container, still acts like a real client.
The advantages against fake client as follows:

  - Acts just like a client OS, which it is. The fake client is not an OS, but just a protocol end-point that fakes the reply, according to the SUMA request. Fakereg needs to actually explicitly and carefully fake each request, basically re-implementing it in a mock way.

  - Unlike a fake client, real client has its own real packages installed and data saved on the disk.

The disadvantages against fake client:

  - Unlike Fakereg, a real client does major modifications on a particular machine, like installing a VM or Docker container. The Docker or VM software is required to be installed separately.

  - Fakereg does not use huge disk I/O, because it does not really installs or saves on the disk anything, except metadata of the fake client in a SQLite db.

## Caveats and limitations
There **is** possible and easy way how to determine what kind of XML-RPC methods has been called by what node per what period of time. However, this is not very useful in terms of _replaying_ this. Because while it is understandable `handler.method(params)` has been called, it is unknown why this is happening and what affects this.

The real conversion/extraction from the XML-RPC logs must reverse an actual operation from SUMA. That said, Fakereg is not reproducing N calls of X method with Y,Z parameters, but scheduling a real task in the SUMA so that will _cause_ N calls of X method happened.

## Usage
The Fakereg should be a continuously running daemon, which takes a load scenario and executing it per each client machine it responsible for. The load scenario consists of two parts:

  1. Client part (checkins, package update verification etc)

  2. Server part (all scheduled tasks)

Because of the nature of the hardware and networking, the usage of the Fakereg should be distributed. While each Fakereg should be able to run multiple fake clients, their communication data is "piped" through the same physical network card. Regardless how clients are implemented (VMs, Docker containers or a protocol interchange with a fake client that actually does not exist), all this is happening only on the same machine with the same I/O limitations.

Common usage should be similar as follows. First extract load per one node:

    rpcmap --average-node /var/log/rhn/rhn_server_xmlrpc.log > scenario.txt

At this point, `scenario.txt` file should contain an average load for one node per one day. This therefore should be loaded for all fake nodes. In this example it should create 10 nodes and execute the above scenario on each:

    wget http://test-suma.suse.de/pub/RHN-ORG-TRUSTED-SSL-CERT
    fakereg -m test-suma.suse.de -k 1-testkey -c ./RHN-ORG-TRUSTED-SSL-CERT -a 10
    fakereg -p scenario.txt

First command gets the trusted certificate, second creates 10 random nodes and registers them in the SUMA and third command starts load the `scenario.txt` on each fake client machine.

Another way to use the Fakereg should be possible by setting up a set of actions from the SUMA side against each known fake hosts and constantly calling fake `rhn_check` on them.

### Finding an average load
For this part, a tool, called X-Tractor should be able to extract the load per machine per specific date/time. Thus then find out different scenarios, like an average set of calls per a node, as an example. Based on this data, it should be able to generate a load scenario, which will be "played" by the Fakereg per node.

The problem here, however, that there could be one single call, which is heavy, and thousand that aren't.

### Making load scenario
In order to generate a load scenario for one client, there should be already prepared data for an average load on the SUMA per a client. Then one load scenario must be multiplied per known amount of nodes, connecting to the real SUMA.

A typical scenario should express the following things:

  - Specify how many loops of the same procedure should be performed (or forever)

  - Specify other loop detais, such as pause after each etc.

  - Specify what kind of Performance Co-Pilot probes must be activated during the scenario performance.

  - Specify what kind of actions should be executed across knowing client machines on the SUMA side.

An example of a working scenario:
```
# Loop is a number. 0 is forever, or N times.
# Example:
#    loop.cycle = 0
#    loop.cycle = 2
loop.cycle = 2

# Sleep of the loop (seconds)
# Example:
#    loop.sleep = 0
#    loop.sleep = 15
loop.sleep = 1

# PCP-related config starts from "pcp." prefix.
pcp.snapshot = /tmp/fakereg

pcp.metric.kernel.all.load = 1 minute
pcp.metric.swap.used =
pcp.metric.mem.util.free =
pcp.metric.mem.util.bufmem =
pcp.metric.mem.util.cached =
pcp.metric.swap.pagesin =
pcp.metric.swap.pagesout =
pcp.metric.disk.all.blkread =
pcp.metric.disk.all.blkwrite =
pcp.metric.kernel.all.intr =
pcp.metric.kernel.all.pswitch =
pcp.metric.kernel.all.cpu.nice =
pcp.metric.kernel.all.cpu.user =
pcp.metric.kernel.all.cpu.intr =
pcp.metric.kernel.all.cpu.sys =
pcp.metric.kernel.all.cpu.idle =
pcp.metric.kernel.all.cpu.wait.total =
pcp.metric.kernel.all.cpu.steal =


#
# An actual calls
#
install pkg:10 download:false io:true
```

The scenario above will do this:

  1. Register system load, swap, memory, disk IO and CPU load

  2. Install 10 random packages on each client machine

  3. Run it two times

  4. Pause 2 second after each iteration

  5. Finish

The registration at this moment is not monitored by a PCP (no metrics for this) as well as it is linear (does not run in parallel). This is also temporary behavior.

In order to register five machines, one would run something like (assuming the activation key is called "1-test"):
```
python fakeregks.py -c ../RHN-ORG-TRUSTED-SSL-CERT -m sumabench1 -k 1-test -a 5
```
After this, it is possible to run a scenario across these 5 machines:
```
python fakeregks.py -c ../RHN-ORG-TRUSTED-SSL-CERT -m sumabench1 -l example/scenario.scn -u admin -p password
```
These random machines can be also removed at the end:
```
python fakeregks.py -c ../RHN-ORG-TRUSTED-SSL-CERT -m sumabench1 -f -u admin -p password
```

A complete usage help:
```
Usage: fakeregks.py [options]

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit
  -m FQDN, --manager-hostname=FQDN
                        Specify an activation key.
  -k KEY, --activation-key=KEY
                        Specify an activation key.
  -c CACERT, --sslCACert=CACERT
                        Specify a file to use as the ssl CA cert.
  -a AMOUNT, --hosts-amount=AMOUNT
                        Specify an amount of fake hosts to be registered.
                        Default 5.
  -b BASE, --base-name=BASE
                        Specify a base name for a fake hosts, so it will go
                        incrementally, like FAKE0, FAKE1 ... . By default
                        random host names if cracklib is installed or 'test'
                        as base name.
  -d DBFILE, --database-file=DBFILE
                        Specify a path to SQLite3 database. Default is
                        '/root/work/store.db'.
  -t PCP_PATH, --pcp-metrics=PCP_PATH
                        Specify a path to PCP metrics dump. Default is
                        '/root/work/.pcp-metrics'.
  -l SCENARIO, --simulate-scenario=SCENARIO
                        Path to a scenario that simulates particular load.
  -r, --refresh         Run rhn_check on registered systems.
  -v, --verbose         Talk to me!
  -f, --flush           Flush all the systems on the SUSE Manager.
  -u USER, --user=USER  User ID for the administrator.
  -p PASSWORD, --password=PASSWORD
                        Password for the administrator.
```

### Monitoring and viewing the results
For recording the metrics, there is used [PCP](http://pcp.io). The PCP tooling should be installed on the examined SUMA machine.

In general, results are written as a plain data files for further scripting or electronic tables processing etc. This part is decided by the final purposes, which is not covered by Fakereg. However, Fakereg contains a small utility, called Fakeregplot, that merges these data files into a scripts, used by [GNU Plot](http://www.gnuplot.info). In order to put together the data and see it as a chart(s), one would need:

  1. A Fakeregplot's configuration file, which serves to put together what metrics should be combined together

  2. A metrics from the Fakereg itself (default is `./pcp-metrics/<SUMA-host>/<DATE>-<TIME>/`).

The format is as simple as this:
```
[name-of-the-script]
meta <general>: <value>
probe <PCP probe>: [options]
```

Based on the above, the configuration of the Fakeregplot for the Fakereg scenario, shown above could be the following:
```
[disk]
meta title: Disk I/O
meta filename: disk.sh
probe disk.all.blkread: column = 1:2, title = Read
probe disk.all.blkwrite: column = 1:2, title = Write

[memory]
meta title: Memory Usage
meta filename: memory.sh
probe mem.util.bufmem: column = 1:2, title = Buff
probe mem.util.cached: column = 1:2, title = Cached
probe mem.util.free: column = 1:2, title = Free

[swap]
meta title: Swap Status
meta filename: swap.sh
probe swap.pagesin: column = 1:2, title = In
probe swap.pagesout: column = 1:2, title = Out
probe swap.used: column = 1:2, title = Used

[cpu]
meta title: CPU Usage
meta filename: cpu.sh
probe kernel.all.cpu.idle: column = 1:2, title = Idle
probe kernel.all.cpu.nice: column = 1:2, title = Nice
probe kernel.all.cpu.steal: column = 1:2, title = Steal
probe kernel.all.cpu.sys: column = 1:2, title = System
probe kernel.all.cpu.user: column = 1:2, title = User

[load]
meta title: System Load
meta filename: load.sh
probe kernel.all.load: column = 1:2, title = 1 Minute
```

In order to generate GNU Plot scripts, one needs to run the Fakeregplot utility as follows:
```
Usage: fakeregplot [options]

Generate GNU Plot views from the Fakereg PCP data.

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit
  -p PATH, --path=PATH  Path to the PCP snapshot
  -c CONFIG, --config=CONFIG
                        Path to the configuration
```

Example:
```
$ python fakeregplot.py --config example/fakeregplot.conf --path .pcp-metrics/sumabench1/20150515-145802
Writing .pcp-metrics/sumabench1/20150515-145802/load.sh ...	done
Writing .pcp-metrics/sumabench1/20150515-145802/disk.sh ...	done
Writing .pcp-metrics/sumabench1/20150515-145802/cpu.sh ...	done
Writing .pcp-metrics/sumabench1/20150515-145802/swap.sh ...	done
Writing .pcp-metrics/sumabench1/20150515-145802/memory.sh ...	done
```

Then, if GNU Plot is already installed, simply run one of the written scripts, e.g. CPU monitoring:
```
$ .pcp-metrics/sumabench1/20150515-145802/cpu.sh
```

At this point GNU Plot will display a plotting, that represents the required data.
