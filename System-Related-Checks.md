### Date trigger

Specify a date in format `mm/dd/yyyy` on which the payload should execute. The payload checks the current date on the system, and if the date does not match the provided date, it will sleep for 24 hours and check again.

**Example:** Execute the payload on August 24th, 2017.

```
.\date_trigger.ps1 08/24/2017
```
### Disk size

Specify a minimize disk size requirement in gibibytes for the payload to run. The default value is 50 GB.

**Example:** Check that the disk is at least 100 GB in size.

```
.\disk_size.ps1 100
```