Restore
-----------------------
- "show dir" command that uses read cache
- Search for different versions of a given file (by name)

Backup
-----------------------
- Include Total Time (and throughput statistics) in -vt output ("how long did my cron backup run?")
- Lazyly create second level directories (or any?) in repository dir. Saves disk space for small repos.
- Automatically exclude cache file and repository from backup
- Pinuts:
  - ACL (see dev branch)
  - Write report file after backup
- use less fs meta data: use only one xattr for mtime/checksum and perhaps a shorter key name

Garbage collection
-----------------------
- FSCK
- Show "deduplication rate": How much of actual recoverable data is there? How much of a disk image is different?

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
- Split repo into meta data / content to speed up meta data traversion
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

Idea: Use libtar (http://www.feep.net/libtar/) / libtar-ng (http://git.fedorahosted.org/cgit/libtar-ng.git) to create a regular tar stream for extracted files. Transport that over TCP (plainly or by HTTP), use tar to extract in the target...

Unfortunately, those tar libraries are very easy to use for (un)packing regular files. Providing the data streams yourself requires some trickery (there are read/write callbacks). In any case; The tar file structure and special file-type handling is worth a read.

**tar** has a rigidly limited file name length of about 250 bytes, so it's of no use here :(

**cpio** might actually be a good candidate as it has no limit on the filename as tar has: http://people.freebsd.org/~kientzle/libarchive/man/cpio.5.txt

Unfortunately cpio has a [file size limit of 8 GB](http://en.wikipedia.org/wiki/Cpio#POSIX_standardization) ("odc" format) which renders it (almost) useless for us :(

See also: http://search.cpan.org/~pixel/Archive-Cpio/

**pax** pax was supposed to become the new tar: [tar limitations](http://en.wikipedia.org/wiki/Tar_%28computing%29#Limitations),
but unfortunately the commonly installed tool `pax` does not support the new _pax_ format: [pax format support](http://en.wikipedia.org/wiki/Pax_%28Unix%29#Format_support)

See also: https://www.gnu.org/software/tar/manual/html_section/tar_72.html#SEC152, https://www.gnu.org/software/tar/manual/html_section/tar_68.html

See [[Remote Desaster Recovery]].

**Actually I have already started working on a similar approach: https://github.com/workflo/shaback/tree/remote**
I started by refactoring all code actually accessing the repo out of the Repository class and into either LocalRepository or RemoteSshRepository. For remote repos all "commands" are passed via TCP to the remote end using a very simple line based command/response protocol. 
Maybe we can even get rid of those cache files this way :)