## List backup versions

The following command dumps an ordered list of all backup versions available for the current repo / backup set:

    shaback history --list

To list backup versions of backup set `NAME`:

    shaback history --list --name=<NAME>

## Keep only a limited number of backup versions

To delete all but the latest 10 backup versions from the current repo / backup set:

    shaback history --keep=10
