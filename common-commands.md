### Access Database with Command Prompt

`robot ssh <db_container>` then `mysql`.

### Why aren't my changes syncing? ###

Something bad has happened with your sync. 

`robot sync status` indicates the status of the syncing container.

Running `robot sync start` should result in this: 

![](https://www.dropbox.com/s/kxpqmbg5acs3aa0/Screenshot%202017-05-02%2009.45.52.png)