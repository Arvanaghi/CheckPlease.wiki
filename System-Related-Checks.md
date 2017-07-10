### Date trigger

Specify a date in format `mm/dd/yyyy` on which the payload should execute. The payload checks the current date on the system, and if the date does not match the provided date, it will sleep for 24 hours and check again.

**Example:** execute the payload on August 24th, 2017.

```
.\date_trigger.ps1 08/24/2017
```