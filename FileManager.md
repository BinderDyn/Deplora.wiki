The FileManager provides an API for creating backups, zipping & copying files as well as extracting them back.

***

## API

### **Backup**
* **DirectoryInfo** directoryInfo - the directory to backup (the result will also include this directory)
* **string** outputPath - the path where to output the files & directories to (will create if not available)
* **string** customBackupName (optional) - a custom name for the backup. Will be formatted this way: `20200625_CUSTOMNAME.zip` else `20200625_BACKUP.zip`
* **string[]** exclude

### **CopyToDestination**
Parameters:
* **string** destinationPath - where to copy the files to, will be created if not exists
* **FileSystemNode** tree - the file system map of the directory to be copied
* **bool** copyRoot- if false, will copy only containing folders and files in the given directory

### **ZipContents**
* **DirectoryInfo** directoryInfo - the directory to zip to
* **string** outputPath - the path where to output the files & directories to (will create if not available)
* **string** customBackupName (optional) - a custom name for the backup. Will be formatted this way: `20200625_CUSTOMNAME.zip` else `20200625_BACKUP.zip`
_Note: Will not overwrite existing backups, rename!_

### **ExtractToDestination**
* **string** sourcePath - the location of the zip file
* **string** destinationPath - where to extract the contents of the zip
