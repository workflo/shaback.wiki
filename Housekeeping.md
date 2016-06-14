## List backup versions

The following command dumps an ordered list of all backup versions available for the current repo / backup set:

    shaback history --list

To list backup versions of backup set `NAME`:

    shaback history --list --name=<NAME>

## Keep only a limited number of backup versions

To delete all but the latest 10 backup versions from the current repo / backup set:

    shaback history --keep=10

## Define how long to keep daily / weekly backups

This can be configured in your local `~/.shaback.lua` file as described under [Configuration](Configuration):

>    setKeepOldBackupsBoundaries(int all, int daily, int weekly)
> 
> Sets the policies for keeping old backups' index files.
> `all` Number of days to keep all backups (default 1).
> `daily` Number of days to keep daily backups (default 14).
> `weekly` Number of days to keep weekly backups (default 30).
> For older backups monthly backups are kept.
>
>     setKeepOldBackupsBoundaries(1, 14, 30)