setRepository(dir)
-------------------------

Tells shaback which repository to use.

    setRepository('/mnt/backup-medium')

setOneFileSystem(bool)
-------------------------

Defines whether shaback should stick to one file system.

    setOneFileSystem(true)

addDir(dir)
-------------------------

Adds a directory to the list of source directories to be backed up.

    addDir('/home')
    addDir('/Users')

clearDirs()
-------------------------

Clears the list of directories to be backed up.

addExcludePattern(pattern)
-------------------------

Adds an exclude pattern. `*` and `?` can be used as globbing wildcards. (See `man fnmatch` for details.)

    addExcludePattern('*/*~')

addSplitPattern(pattern)
-------------------------

Files matching one of the specified split patterns whoes size exceeds 25MB will be split into blocks of 5MB when stored.
This option is most usefull for large binary files that are usually barely modified. 

    addSplitPattern('*.vmdk')

setCryptoPassword(pw)
-------------------------

Sets the password used to encrypt and decrypt backup data.

    setCryptoPassword('xyz')

setBackupName(name)
-------------------------

Sets the name of this backup set. The name is reflected in the suffix of the index file name created in your `<REPO_DIR>/index/` directory.

    setBackupName('myBackupName')

setShowTotals(bool)
-------------------------

Defines whether totals are to be printed at the end of backup, restore and garbage collection.

    setShowTotals(true)

setKeepOldBackupsBoundaries(int all, int daily, int weekly)
-------------------------

Sets the policies for keeping old backups' index files.
`all` Number of days to keep all backups (default 1).
`daily` Number of days to keep daily backups (default 14).
`weekly` Number of days to keep weekly backups (default 30).
For older backups monthly backups are kept.

    setKeepOldBackupsBoundaries(1, 14, 30)

setVerbose(bool)
-------------------------

Defines whether to be more verbose. Defaults to false.

    setVerbose(true)