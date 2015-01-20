## Overview

New rancher-agent API would be needed for rancher to manage the snapshots created by end-user.

Here we describe the API for rancher-agent to communicate with cattle server.

## API

###/snapshot

####Fields:
* Volume_ID
* Description
* State
* Progress
* Start_time("created")

####Action:
##### CreateSnapshot: Take a snapshot for a certain VM's volume.
* Volume_Id
* (option) Description

Return: Snapshot object if success

##### RemoveSnapshot: Remove a snapshot.
It would delete the snapshot in secondary storage.
* Snapshot_ID    
Return: Success or not

##### RestoreSnapshot: Restore a snapshot.  
It would restore a snapshot(in secondary storage) back to instance.
* Snapshot ID
* Instance ID: Not required if restore to original instance.
* Mount point: Not required if snapshot is original taken from this instance, in which case it would restore it to old mount point.

##### ListSnapshots: List snapshots for a volume
* Volume_ID  
Return: A list of snapshot object sorted by initial imestamp.

### Lifecycle of snapshot

![](https://cloud.githubusercontent.com/assets/3344618/5745487/6ab45906-9be6-11e4-8beb-cdb561d68ebb.png)