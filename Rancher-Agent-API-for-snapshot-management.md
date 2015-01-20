## Overview

New rancher-agent API would be needed for rancher to manage the snapshots created by end-user.

Here we describe the API for rancher-agent to communicate with cattle server.

## API

###/snapshot

####Fields:
* Instance ID
* Mount point
* Timestamp: Timestamp of the snapshot taken

####Action:
##### CreateSnapshot: Take a snapshot for a certain VM's volume.
* Instance ID
* Mount point   
Return: Snapshot UUID if success

##### RemoveSnapshot: Remove a snapshot.
It would delete the snapshot in secondary storage.
* Snapshot UUID    
Return: Success or not

##### RestoreSnapshot: Restore a snapshot.  
It would restore a snapshot(in secondary storage) back to instance.
* Snapshot UUID
* Instance ID: Not required if restore to original instance.
* Mount point: Not required if snapshot is original taken from this instance, in which case it would restore it to old mount point.

##### ListSnapshots: List snapshots for a certain instance and mount point.
* Instance ID
* Mount point  
Return: A list of snapshot sorted by timestamp.

### Lifecycle of snapshot

![](https://cloud.githubusercontent.com/assets/3344618/5745487/6ab45906-9be6-11e4-8beb-cdb561d68ebb.png)