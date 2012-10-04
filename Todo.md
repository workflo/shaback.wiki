Restore
-----------------------
- "show dir" command that uses read cache
- Optimization: Restore xattr as well
- Have a web GUI
- Search for different versions of a given file (by name)

Backup
-----------------------
- Lazyly create second level directories in repository dir. Saves disk space for small repos.
- Automatically exclude cache file and repository from backup
- Pinuts:
  - ACL (see dev branch)
  - Write report file after backup

Garbage collection
-----------------------
- FSCK

Config
-----------------------
- Allow different encryption algorithms (Twofish, AES)
- Allow different hashing algorithms (SHA-1, SHA-256)
- Lua:
  - Determine hostname
  - postBackup hook: write report, rsync repository, send email etc.
  - backupError hook
  - send email

Meta
-----------------------
- Have Debian packages

Funny optimizations
-----------------------
- Backup: Sort dir entries by inode
- Backup: Store smaller files within tree file
- Restore files in the order of their storage directories (i.e. SHA-1 digests)
