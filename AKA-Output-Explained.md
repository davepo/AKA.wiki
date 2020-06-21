# AKA Output Description

## The AKA Results Folder
AKA will create a folder in the designated output path or the case exports folder when using EnCase. 

> AKA_Exports-{YYMMDDHHMM} <br />

That folder will contain a set of folders and two text files.

> 01-Script_logs - Contains the logs from all of AKA's scripts. <br />
> 02-AV_scans_results - Contains the results of the AV scans against the mounted source. <br />
> 03-Filter_results - Contains the results of AKA's artifact filters. <br />
> 04-Autoruns_results - Contains the results of Autoruns against the mounted source. <br />
> evidencePaths.txt - Contains a list of all of the evidence sources targeted. <br />
> exportsPaths.txt - Contains a list of all exported artifacts and there location in the folder. <br />

*Note: the exportsPaths.txt file will contain "AKA_Export" in the paths, as the timestamp gets appended to the folder last.*

In addition there will be a folder named for each individual evidence source.  In the case of a volume source, this will just be a folder named "mounted_volumes".  Each of those folders will contain subfolders breaking out and containing each type of artifact extracted and processed.

*Note: There may be folders listed in the exportsPaths.txt file that don't exist.  This occurs if the target artifact either did not exist, or could not be extracted.  The empty folders are removed, but remain in the log.*

## List of artifact types targeted
_Coming soon..._

