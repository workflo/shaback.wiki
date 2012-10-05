Restore
-----------------------
- "show dir" command that uses read cache
- Optimization: Restore xattr as well
- Have a web GUI
- Search for different versions of a given file (by name)
- Show how much is to be transferred during recovery, show progress bar and ETA

Backup
-----------------------
- Include Total Time (and throughput statistics) in -vt output ("how long did my cron backup run?")
- Lazyly create second level directories (or any?) in repository dir. Saves disk space for small repos.
- Automatically exclude cache file and repository from backup
- Pinuts:
  - ACL (see dev branch)
  - Write report file after backup
- ctrl-c should remove lock file
- use less fs meta data: use only one xattr for mtime/checksum and perhaps a shorter key name

Small Footprint
-----------------------
- Allow [[Compact format]] of repository with much lower number of directories:
- for "SOHO" use: Not that many files are expected
- small NAS devices do not have much RAM for FS-structure cache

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
- Larger Chunk size when transferring
- Use "native" read/write (can we tell the OS to not cache the output?) instead of fread/fwrite
- Backup: Sort dir entries by inode
- Backup: Store smaller files within tree file
- Restore files in the order of their storage directories (i.e. SHA-1 digests)
- Multi-Threading: Scanning / Compressing / Writing can be de-coupled

Efficient, Net-Based recovery over TCP
-----------------------
- On Server containing repository:

<pre>
     # shaback restore-server --pass 1234 xyz.sroot
     shaback: Serving xyz.sroot on host:5678: 65 GB in 100544 files ...
</pre>

- On machine to be recovered:
<pre>
     # shaback restore-from host:5678
     Enter Password: ****
     shaback: OK to restore 65 GB in 100544 files? [Y/n]
     shaback: Restoring ... 10% GB, 25% files, ETA 23 min
</pre>

- Server and Client use efficient zero-overhead TCP communication
- Server can "look ahead" and load files to be transferred to the client
- Client just writes files quickly ...