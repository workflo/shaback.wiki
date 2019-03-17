Desaster recovery from a remote repository can be extremely time consuming because of the many network roundtrips necessary to restore those thousands of small files.

Shaback cpio export
-------------------------------

To work around this issue shaback can recover to a [cpio](http://en.wikipedia.org/wiki/Cpio) stream instead of directly recovering to your local filesystem. As a prerequisit you need to have shaback installed on your remote repository server, NAS or whatever.

Call shaback remotely by ssh and pipe the cpio output into your local cpio command to perform a desaster recovery:

        ssh ${REMOTE_REPO} shaback restore --cpio ${ID} | cpio -divm

However, there is one major drawback here: cpio cannot handle files larger than 8 GB -1. You will receive an error for each individual file when trying to do so. These files will be skipped and thus should be restored later on using the regular recovery mode.

Partial download from remote backup location (rsync)
----------------------------------------------
Fetch all the needed meta files from your remote backup repo:

        REMOTE_REPO=user@remote.backup.location:/home/mybackups/repo
        LOCAL_REPO=/tmp/local-repo
        mkdir -p $LOCAL_REPO; cd $LOCAL_REPO
        rsync -av -e ssh $REMOTE/repo.properties $REMOTE/password $REMOTE_REPO/index .
        shaback list-files index/the-backup-set.shabackup > recovery-filelist.txt
        rsync -av -e ssh --files-from=recovery-filelist.txt $REMOTE_REPO/ .

Shaback streaming export format
----------------------------------

If the above mentioned 8 GB limitation is of concern, shaback provides an alternate export format that can be read by this perl script: [shaback-recover](https://github.com/workflo/shaback/blob/master/perl-recover/shaback-recover)

        wget https://raw.githubusercontent.com/workflo/shaback/master/perl-recover/shaback-recover -q
        ssh ${REMOTE_REPO} shaback restore --shaback ${ID} | perl shaback-recover
