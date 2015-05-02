Desaster recovery from a remote repository can be extremely time consuming because of the many network roundtrips necessary to restore those thausends of small files.

To work around this issue shaback can recover to a [cpio](http://en.wikipedia.org/wiki/Cpio) stream instead of directly recovering to your local filesystem. As a prerequisit you need to have shaback installed on your remote repository server, NAS or whatever.

Call shaback remotely by ssh and pipe the cpio output into your local cpio command to perform a desaster recovery:

        ssh ${REMOTE_REPO} shaback restore --cpio ${ID} | cpio -divm

However, there is one major drawback here: cpio cannot handle files larger than 8 GB -1. You will receive an error for each individual file when trying to do so. These files will be skipped and thus should be restored later on using the regular recovery mode.