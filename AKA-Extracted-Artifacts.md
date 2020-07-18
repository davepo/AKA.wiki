# AKA Extracted Artifacts

##### The following is a list of artifacts extracted from the input evidence by AKA.  The list is presented in no particular order.

## System Files

### Master File Table
_From the filesystem root_
* $MFT

### Journal File
_From the filesystem root_
* $UsnJrnl

### Registry Files
_From system32/config_
* SAM
* SOFTWARE
* SYSTEM
* SECURITY
_From Windows/appcompat_
* Amcache.hve

### Event Logs
_From winevt/logs_
* All .evtx files

### USB logs
_From windows/inf_
* SetupApi files

### WBEM
_From System32/wbem_
* The entire Repository folder

### Prefetch
_From windows/prefetch_
* All .pf files

### Antivirus
_From ProgramData_
* McAfee logs
* Symantec logs
* Windows Defender logs



## User files
_From each /Users/* folder_
* All Thumbcache files
* All Lnk files
* NTUSER.DAT
* UserClass.DAT
* Jumplit files (automaticdestination-ms/customdestination-ms)