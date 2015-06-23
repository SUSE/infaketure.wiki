## Q: When I use an external PCP monitor host, I see no PCP metrics transferred.

A: Then you've likely saw something like this:

```
Installing 100 packages on 1000010048
Package installation finished 1000010048
Refreshing tympanectomy-tribromide.suse.de (1000010048)
Installing 100 packages on 1000010048
Call: 'packages.update', return: (0, '97 Fake packages has been updated', {})
Sending back response for action ID 891
ERROR: PCP logger quit unexpectedly (1): ''.
Log:
--------------------------------------------------------------------------------
Log for pmlogger on sumamon started Wed May 27 12:43:35 2015

pmlogger: Cannot connect to PMCD on host "s390vsl143": Connection timed out

Log finished Wed May 27 12:43:40 2015
--------------------------------------------------------------------------------
```

Check that PCP infrastructure works properly: 

 - Your firewalls on the external monitor and examined machines allows PCP daemon communication
 - Your PCP daemon is actually running on the examined machine
