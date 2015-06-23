## Summary and Dependencies

The Fakereg is a program that creates meta-clients for the SUSE Manager server and uses them in order to generate a particular load on the SUMA server and measure it. The term "meta-client" is referring to the client, that is not even running on a virtual machine, because it actually does not exist, only a description of it (packages, OS, products, subscribed channels).

While the Fakereg does not require any third-party additional modules (except the RHN itself), it requires an infrastructure behind and some additional tools, such as PCP (Performance Co-Pilot) installed. The Performance Co-Pilot are used for placing necessary metrics all around the examined places and record the status, while the load is done. Controlling the PCP is done in two places: placing the metrics of PCP itself and listing them in the examined scenario (i.e. actually using them).

Note, that PCP does not need to be fully installed, only its metrics and a daemon that transfers the data elsewhere. Tools, like `pmchart` or `pmvalue` are not required. However, in this case there should be a full-blown PCP server (data collector) to which this PCP daemon can connect and transmit collected metrics data.

## Infrastructure Considerations

There are two ways of building the infrastructure for _metric collection_, conventionally called:

  - _Client-Server_. This is when SUSE Manager Client machine is running Fakereg, while complete set of PCP tools are installed on the SUMA Server directly. In this case SUMA Server is also a PCP server. This can (in a theory) a little bit tamper the final results, although in practice the impact is very minimal that it is basically invisible on the collected data. This layout is suitable for quick local measurements that does not supposed to be often repeated and their resulting data do not need to retain for long.

  - _Client-Client-Server_. In this layout SUSE Manager Client machine is running Fakereg, the SUMA server runs only a PCP client part, which transmits the data to the PCP server (data collector). This layout is best preferred for repeatable measuring and archiving the data.

Since this is a some sort of benchmarking, in both ways infrastructure setup, the results can be a bit different one from another.

## Preparing Scenario

Scenario is ran against a set of registered meta-clients, that are known to the Fakereg. And itself is a set of instructions, that answers the following question: "How much times to do what with these N machines?".

The file of the scenario is just an ASCII text, and is written as a configuration file in an INI format. Example:
```INI
[section]
  key = value

[another section]
  key = value
```

The `value` is not necessary and can be omitted:
```INI
[section]
  key = 
```

The scenario for the Fakereg must have four sections:

  - The `loop` section. This section defines how a loop cycle _behaves_. The _loop cycle_ is a set of instructions, listed in the "actions" section. And this section tells to the Fakereg how many loops needs to be done and other loop-specific details.

  - The `pcp` section. This section is configuring generic information for PCP operation or defaults, if they are not specified in the command line.

  - The `pcp metrics` section. This section lists all used PCP metrics in the scenario (if they are available!).

  - The `actions` sections. This section defines what a loop cycle _does_ to the N registered systems per an iteration. The format is `method = [arguments]` where "arguments" are written in `key:value` format. For example: `install = pkg:100 download:false io:true`.

Below are listed supported options (as of 2015.05.26, list is always growing).

### The `loop` section

The "iteration" in Fakereg terminology is one full scenario run. The iteration runs at least "cycle", which is the scenario itself. Once cycle is a sequence of actions that doing something on the client machines.

Available options:

  - `cycle`: This is a number of cycles to be performed per an iteration.
  - `sleep`: Pause (seconds) at the end of each cycle. The pause is also happening at the end of the last cycle.

Planned options:

  - `batch.size`: Amount accessed systems per once from the pool of all known registered systems. Default is 0, which means all known registered systems are accessed at once.
  - `batch.gap`: Pause (seconds) when the next batch starts.

### The `pcp` section

Available options:

  - `snapshot`: Defines a root path where to store PCP metrics. Default is current path where Fakereg is executed from.

Planned options:

  - `collector`: Define a host name with a valid password-less SSH keypair installed, where PCP monitor and logger are installed. This option can be also specified in the command line.


### The `pcp metrics` section

Available options are all available metrics from the Performance Co-Pilot. This may differ from the configuration to configuration.

### The `actions` section

Available options:

  - `install`: This causes to request installing a number of packages on the set of meta-clients. Packages may be specified by the package ID (numeric) or just an amount of random available packages. Valid arguments are:
    - `pkg`: Defines either an array of packages or a number of random packages (preferred).
    - `download`: Actually downloads the package.
    - `io`: Emulates IO (basically, is waiting the response).

Planned options:
  - `patch`: Patch the system with the available errata.
  - `reboot`: Reboot the system.
  - `refresh`: Refresh packages.

From the side of the SUSE Manager, these options are actually working, if scheduled to the registered systems. However, they are not doing anything, just reported "Done".


### An Example

A working example of scenario as follows:

```INI
[loop]
  # Loop is a number. 0 is forever, or N times.
  # Example:
  #    cycle = 0
  #    cycle = 2
  cycle = 3

  # Sleep of the loop (seconds)
  # Example:
  #    sleep = 0
  #    sleep = 15
  sleep = 60

[pcp]
  # PCP-related config starts from "pcp." prefix.
  snapshot = /tmp/fakereg

[pcp metrics]
  kernel.all.load = 1 minute
  swap.used =
  mem.util.free =
  mem.util.bufmem =
  mem.util.cached =
  swap.pagesin =
  swap.pagesout =
  disk.all.blkread =
  disk.all.blkwrite =
  kernel.all.intr =
  kernel.all.pswitch =
  kernel.all.cpu.nice =
  kernel.all.cpu.user =
  kernel.all.cpu.intr =
  kernel.all.cpu.sys =
  kernel.all.cpu.idle =
  kernel.all.cpu.wait.total =
  kernel.all.cpu.steal =

[actions]
  # An actual calls
  install = pkg:100 download:false io:true
```

## Registering the Clients

Clients are registered against a SUSE Manager and this data is stored inside a SQLite database file. It can be used as many databases, as needed per a time. However, each time Fakereg will work only with one database and thus working only with the set of meta-clients (hostnames) known to that database without touching the others.

Fakereg is using all the same protocols as `up2date` client and `rhn_check` utility. That said, a valid SSL certificate must be installed on the client machine, or a valid certificate must be pointed out to the Fakereg. For this, it is a common use to download the certificate somewhere, e.g.:

    wget http://<suma-host-fqdn>/pub/RHN-ORG-TRUSTED-SSL-CERT

Then refer to this SSL certificate with the `-c` key. To register a specific amount of clients, it needs to be issued the command below. It registers 15 machines. If cracklib dictionary is installed, then the names of the machines are taken from there, otherwise names of the machines will be generated sequentially (assuming that the SUSE Manager server is `suma.suse.de` and the SSL certificate is in the root of the home directory):

    python fakeregks.py --manager-hostname suma.suse.de \
                        --activation-key 1-1 \
                        --sslCACert ~/RHN-ORG-TRUSTED-SSL-CERT \
                        --hosts-amount 15 \
                        --verbose

After this command finishes, the Fakereg stores the data to the default database, which is by default is in the `./store.db` file.

### Dynamic Tables

Please note that the data in the SQLite database is stored "flat", without any normalization. This allows performance speed and development simplicity, but sacrifices the amount of data. Each host has a dynamic table assigned to it with the packages on that "meta-machine" installed. In case there, if there is a need to select particular data from particular host(s), first the list of available tables can be obtained from the following query:

    select name from sqlite_master

All tables, that are containing a system ID number, like e.g. `SYS1000010290PKG` are dynamically created.

## Running Scenario

In order to run a scenario across these 15 machines (above), it is required to know the user ID and a password in order to login to the SUSE Manager. Assuming that the user ID is `john` and a password `t1g3r` and the scenario file is in the root of the home directory, then the following command is required:

    python fakeregks.py --manager-hostname suma.suse.de \
                        --user john \
                        --password t1g3r \
                        --simulate-scenario ~/scenario.scn \
                        --sslCACert ~/RHN-ORG-TRUSTED-SSL-CERT

After this command finishes (depends on the scenario), in the current directory will be `.pcp-metrics` directory with the captured data from the Performance Co-Pilot agent.

## Collecting Results

The data is collected from the Performance Co-Pilot agent in the following directory structure: `$ROOT/.pcp-metrucs/$SUMA_FQDN/$YYYY_DD_MM-$T`. In order to archive the data might contain also a database and a scenario there for further references. This directory contains also shell scripts for the GNU Plot (see "Plotting the Results with GNU Plot) paragraph.

## Cleaning Up

To remove all the testing data and unregister all the hosts from the SUSE Manager, needs to be issued the following command:

    python fakeregks.py --manager-hostname suma.suse.de \
                        --user john \
                        --password t1g3r \
                        --flush \
                        --verbose \
                        --sslCACert ~/RHN-ORG-TRUSTED-SSL-CERT

This will unregister all known hosts to the selected database.

## Plotting the Results With GNU Plot

### Overview

While the results of the PCP data are pretty much generic and therefore is valid for any further manipulation, there is also an additional tool with the Fakereg, which allows transforming such data to the GNU Plot charts. The tool is called "Fakeregplot".

### Configuring the Fakeregplot

The Fakeregplot tool has a configuration in the standard INI format as follows:
```INI
[section]
key: value
```

There are two types of keys:

  - Meta keys. The meta key is a configuration of the output script file, like its name, title etc.

  - Probe keys. The probe key defines what metric to include into the GNU Plot script file, what column to use, how to mark it etc. The arguments are aligned with the GNU Plot specifications.

For example, to see read and write on the same chart, the following section should be added to the configuration file:

```
[disk]
meta title: Disk I/O
meta filename: disk.sh
probe disk.all.blkread: column = 1:2, title = Read
probe disk.all.blkwrite: column = 1:2, title = Write
```

The above will look for the files `disk.all.blkread.data` and `disk.all.blkwrite.data` and then generate a GNU Plot script in order to display it.

### Running the Fakeregplot

To do so, after PCP collecting finished (scenario run), the following command needs to be issued (assuming that the `fakeregplot.conf` configuration file is in the root of the home of the user and the PCP metrics are in the current directory as `.pcp-metrics/sumabench1/20150526-145813/`):

    python fakeregplot.py --path .pcp-metrics/sumabench1/20150526-145813/ \
                          --config ~/fakeregplot.conf

After this command finishes, the same directory (`.pcp-metrics/sumabench1/20150526-145813/`) will contain inside also `.sh` files that can be executed and thus GNU Plot chart will be displayed.

The GNU Plot must be installed. :smiley: 
