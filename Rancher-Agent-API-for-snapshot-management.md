## Overview

New rancher-agent API would be needed for rancher to manage the snapshots created by end-user.

Here we describe the API for rancher-agent to communicate with cattle server.

## API

###/snapshot

Fields:
* instance ID
* mount point
* timestamp: Timestamp of the snapshot taken

Action:
##### TakeSnapshot: Take a snapshot for a certain VM's volume.
* Instance ID
* Mount point   
Return: Snapshot UUID if success

##### DeleteSnapshot: Delete a snapshot.
It would delete the snapshot in secondary storage.
* Snapshot UUID
Return: Success or not

##### RestoreSnapshot: Restore a snapshot.  
It would restore a snapshot(in secondary storage) back to instance.
* Snapshot UUID
* Instance ID: Not required if restore to original instance.
* Mount point: Not required if snapshot is original taken from this instance, in which case it would restore it to old mount point.