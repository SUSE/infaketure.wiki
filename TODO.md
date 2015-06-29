## TODO:
As of 26/6/2015:
* Get detailed hardware information: 
 * memory(free, used)
 * hard drive- type, size, ssd, raid?, hdparm?, 
 * cpu(s) - speed, count, 
 * network
 * virtual machine or real hardware, which hyperv
* Get software information, by specifying packages

The hardware and software information must be sufficiently detailed to make a test run reproducible with the same results. Test runs are not comparable without it.


* Store results/server details maybe in yaml file
* Results compare
 * Show difference between hardware / software changes
 * Show difference between operations ran
 * Show performance difference between runs
   * Primary performance indicator is wall-clock time
* Store results in git
