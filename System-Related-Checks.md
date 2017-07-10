### Date Trigger

Specify a date in format `mm/dd/yyyy` on which the payload should execute. The payload checks the current date on the system, and if the date does not match the provided date, it will sleep for 24 hours and check again.

**Example:** Execute the payload on August 24th, 2017.

```
.\date_trigger.ps1 08/24/2017
```
### Disk Size

Specify a minimize disk size requirement in gibibytes for the payload to run. The default value is 50 GB.

**Example:** Check that the disk is at least 100 GB in size.

```
.\disk_size.ps1 100
```

### DLL Names

Checks all loaded DLLs in every accessible running process on the system against a set of known sandbox, malware-analysis, and debug-related DLLs. If any of the loaded DLLs match one of these known DLLs, the payload will not execute. This check accepts no arguments.

**Example:** 

```
.\check_all_DLL_names.ps1
```

### Domain

Ensures that the domain name of the system matches a user-specified string. 

**Example:** Check that the computer belongs to the corp.mycompany.com domain.

```
.\domain.ps1 corp.mycompany.com
```

### Filepath Existence

Checks certain filepaths for known files associated with sandboxes. If any of these files are found on the system, the payload will not execute. This check accepts no arguments.

**Example:** 

```
.\filepath_existence.ps1
```

### Hostname

Ensures the hostname of the system matches a user-specified string.

**Example:** Check that the hostname of the system is Chris-PC070239

```
.\hostname.ps1 Chris-PC070239
```

### MAC Address

Certain MAC addresses are indicative of a sandbox or virtual-machine environment. This check ensures that the MAC Address on the target system does not match any of those known addresses. This check accepts no arguments.

**Example:**

```
.\mac_address.ps1
```

### Minimum Running Processes

Virtual machines, sandboxes, and seldom-used systems often have fewer running processes than active hosts. This check ensures that at least a user-specified number of processes are running on the system. The default value is 50 processes.

**Example:** Ensure more than 65 processes are running on the target system.

```
.\minimum_num_running_processes.ps1 65
```