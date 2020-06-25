The FileManager provides an API for creating backups, zipping & copying files as well as extracting them back.

***

## API

### **Backup**
_Creates a backup for everything in the given directory except the excluded directory/file names_
* **DirectoryInfo** directoryInfo - the directory to backup (the result will also include this directory)
* **string** outputPath - the path where to output the files & directories to (will create if not available)
* **string** customBackupName (optional) - a custom name for the backup. Will be formatted this way: `20200625_CUSTOMNAME.zip` else `20200625_BACKUP.zip`
* **string[]** exclude

### **CopyToDestination**
_Copies files and directories recursively to the destination path_
Parameters:
* **string** destinationPath - where to copy the files to, will be created if not exists
* **FileSystemNode** tree - the file system map of the directory to be copied
* **bool** copyRoot- if false, will copy only containing folders and files in the given directory

### **ZipContents**
_Zips contents of a directory info to a designated output path_
* **DirectoryInfo** directoryInfo - the directory to zip to
* **string** outputPath - the path where to output the files & directories to (will create if not available)
* **string** customBackupName (optional) - a custom name for the backup. Will be formatted this way: `20200625_CUSTOMNAME.zip` else `20200625_BACKUP.zip`
_Note: Will not overwrite existing backups, rename!_

### **ExtractToDestination**
_Extracts the contents of the zip inside the destinationPath - WARNING: Will overwrite files and folders!_
* **string** sourcePath - the location of the zip file
* **string** destinationPath - where to extract the contents of the zip
