Desaster recovery from a remote repository can be extremely time consuming because of the many network roundtrips necessary to restore those thousands of small files.

Shaback cpio export
-------------------------------

To work around this issue shaback can recover to a [cpio](http://en.wikipedia.org/wiki/Cpio) stream instead of directly recovering to your local filesystem. As a prerequisit you need to have shaback installed on your remote repository server, NAS or whatever.

Call shaback remotely by ssh and pipe the cpio output into your local cpio command to perform a desaster recovery:

        ssh ${REMOTE_REPO} shaback restore --cpio ${ID} | cpio -divm

However, there is one major drawback here: cpio cannot handle files larger than 8 GB -1. You will receive an error for each individual file when trying to do so. These files will be skipped and thus should be restored later on using the regular recovery mode.

Shaback streaming export format
----------------------------------

If the above mentioned 8 GB limitation is of concern, shaback provides an alternate export format that can be read by this perl script: [shaback-recover](https://github.com/workflo/shaback/blob/master/perl-recover/shaback-recover)

        wget https://raw.githubusercontent.com/workflo/shaback/master/perl-recover/shaback-recover -q
        ssh ${REMOTE_REPO} shaback restore --shaback ${ID} | perl shaback-recover


Partial download from remote backup location (rsync)
----------------------------------------------
(WARNING: This approach does not work with _split files_!)
Prepare a temporary local repo (be sure to use the exact shaback init options you used to create
the initial repo: compression, encryption, crypto password and directory format):

        REMOTE_REPO=user@remote.backup.location:/home/mybackups/repo
        LOCAL_REPO=/tmp/local-repo
        shaback init -r $LOCAL_REPO && cd $LOCAL_REPO

Choose the backup set you want to recover and fetch the shabackup file:

        INDEX_FILE=index-file-to-be-recovered.shabackup
        rsync -ave ssh $REMOTE_REPO/index/$INDEX_FILE index/

Export the list of files needed to be downloaded:

        shaback -r $LOCAL_REPO list-files $INDEX_FILE > recovery-filelist.txt

Download the files:

        rsync -av -e ssh --files-from=recovery-filelist.txt $REMOTE_REPO/ .

Recovery as usual from the temporary repo:

        cd /where-to-recover-to
        shaback -r $LOCAL_REPO restore $INDEX_FILE -vt
