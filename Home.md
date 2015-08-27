Welcome to the processgovernance wiki!

Best Practices
* Blaster files for calling must include TIME_ZONE and ID

Blaster File QC Checklist:
* Has phone numbers
* Has variable fields in the call guide

Troubleshooting a call guide:

If targets are loaded, but not available for calling:
* Is TIME_ZONE in the blaster file?
* Do these targets have a TIME_ZONE in the MDB?
* Are you currently within the calling hours?
* Are the calling hours in military time?
* Has the target been attempted recently? i.e. is the retry interval preventing the call from queueing?