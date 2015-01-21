## Overview

New rancher API would be needed for rancher to manage volume and snapshot created by end-user.

## API

### /volume

#### Fields:
* state
* created_time
* instance_id
* size

### /mount
* instance_id
* volume_id
* mount_point

#### CreateVolume
* (optional)Snapshot_ID: If specified, would be restored from the snapshot.
* (optional)Size: If unspecified, the default volume size(100G) or snapshot size(if specified) would be used. 

### /snapshot

#### Fields:
* Volume_ID
* Description
* State
* Progress
* Start_time("created")

####Action:
##### CreateSnapshot: Take a snapshot for a certain VM's volume.
* Volume_ID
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