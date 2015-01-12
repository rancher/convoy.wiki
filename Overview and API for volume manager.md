# Overview

Nowadays docker has been widely used, but there is still a part missing from docker - there is no way to take volume snapshot. There are plenty of workaround/hack floating around, but there is no reliable and consistent way to do it. And mostly of these workaround are deal with the problem using scripts, and there is no automatic way to backup the snapshot and restore also. Here we want to provide a general solution to the problem, by introducing volume manager for docker.

There are several functions we want to have with volume manager:  
1. Create volume. docker automatic created volume should be under management.  
2. Ability to mount volume to a certain location, in order to be inspected by user or used by docker with -v.  
3. Take volume snapshot. Snapshot would be incremental.  
4. Restore volume snapshot to volume.  
5. Backup volume snapshot to an secondary storage. The backup would be incremental snapshot rather than whole volume.

The way we choose to approach for these features should be:  
1. Efficient. Thin-provision would be used. Take snapshot should be extremely quick. Also the storage should incur minimal overhead.  
2. Reliable. Ensure crash-consistent data is available.  

So the way we choose is to organize data in segments, say e.g. 2MB. We would store the reference of each segment in the metadata file of snapshot. Whenever one snapshot was deleted, we would execute GC, recheck all the reference of segments, and clean up any segment which is not used anymore. Different snapshots can reuse the same segment as long as it's not changed between snapshots.

Before "backup" and "restore" involved, every volume and snapshot taken would be stored in a internal directory(hide from user). The only way for user to get access of the snapshot data is "backup" it to somewhere else. The "backup" process wouldn't clean up internal snapshots automatically. We may provide some mechanism to do it in the future(as a parameter of "volume snapshot-delete"), just in case user branched out and only want to keep the most recent copy.

The "restore" action can either restore from internal snapshot or remote backed up ones. If it's the remote one, the snapshot would be copied to internal repo and restore from there. This may result in snapshot fork, and mgr won't solve it automatically. "volume snapshot-delete" would be needed to deal with it.

# Metadata file

The volume metadata file should contain following elements:  
1. Volume UUID  
2. The list of snapshots with time stamp taken for this volume.  
    When a new snapshot is taken, this information would be used to determine which one is the last recently snapshot, which would be used as the base for the new snapshot.  
3. The list of segments owned by this volume  
    It's possible this information is already contained in directory structure.

The snapshot metadata file should contain:  
1. Snapshot UUID  
2. The volume UUID snapshot was taken from.  
3. The list of segments used by this snapshot.

Segments would be aggregated based on volume.

# API

### volume create

This command would create a new volume under management. It would be the same backend function called implicitly when docker asked for a new volume created.

When command is called, docker would create a volume, under a internal directory. The volume would be created/copied from a original template, then resize to the desired size, formatted to ext4, and provide UUID for "docker run" to attach to container.

Parameter:
>size - long: Optional. Volume size, can be postfix by "G"/"M"/"K"

Return:
>Volume ID - Would be represent in a UUID.

### volume destroy

This command would permanently destroy a volume. Volume must not be mounted, or used by any running container at the time.

Parameter:
>Volume ID - string: UUID for volume to be destroyed.

Return:
>Success or not. Would return failure for mounted or in-used volume.

### volume resize

This command would resize volume to a bigger value. Notice only bigger than original value is accepted. You cannot shrink down volume. 

In fact this command would only increase the size upper limit of the volume.

Parameter:
>Volume ID - UUID of volume  
>Size - long: volume size, can be postfix by "G"/"M"/"K"

Return:
>Success or not.

### volume mount

This command would mount the specified volume to the specified filesystem location.

Parameter:
>Volume ID - UUID of volume  
>Mount point - Filesystem location to be mounted.

Return:
>Success or not.

### volume umount

This command would umount the volume from filesystem.

Parameter:
>Volume ID - UUID of volume

Return:
>Success or not.

### volume snapshot-take

This command would take a snapshot for the specified volume.

This snapshot would be a delta data compared to most recently taken snapshot of the same volume.

All the snapshots taken for this volume(and segments they used) would be tracked as metadata file in the internal directory.

Parameter:
>Volume ID - UUID of volume

Return:
>If success, then return:  
>Snapshot ID - UUID of the newly created snapshot

### volume snapshot-delete

This command would remove a snapshot. This can only apply to local snapshots.

Parameter: 
>Snapshot ID - UUID of the newly created snapshot

Return:
>Success or not.

### volume snapshot-backup

This command would backup a certain snapshot to remote location.

Parameter:
>Snapshot ID - UUID of snapshot  
>Location type - directory or S3.  
>Directory - only necessary when location is directory. Would refer to a local directory(can be NFS mounted).  
>S3: Bucket name, authorization key, expiration - Only necessary when location is S3. Default expiration would be as long as possible.

Return:
>Success or not.

### volume snapshot-restore 

This command would restore a certain snapshot to a volume. 

Parameter: 
>Snapshot ID - UUID of snapshot you want to restore from  
>Location - The location(local directory or S3) of snapshot.  
>New volume or not - Boolean. If set, would generate a new volume instead of overwriting the old one.

Return:
>Success or not.

### Use case examples
Notice the exact parameter here may be different from final version

#### Use case 1 - create volume, attach using UUID
```
$ docker volume create -s 100G
Successful created volume: FD00F374-5B7F-4843-993C-35D238D9CC60
$ docker run -v FD00F374-5B7F-4843-993C-35D238D9CC60:/opt ubuntu /bin/bash
```

#### Use case 2 - create volume, attach using directory
```
$ docker volume create -s 100G
Successfully created volume: FD00F374-5B7F-4843-993C-35D238D9CC60
$ docker volume mount --uuid FD00F374-5B7F-4843-993C-35D238D9CC60 -m /var/run/product/vol1/
Successfully mounted volume FD00F374-5B7F-4843-993C-35D238D9CC60 to /var/run/product/vol1
$ docker run -v /var/run/product/vol1:/opt ubuntu /bin/bash
```

#### Use case 3 - take snapshot of volume, then back it up
```
$ docker volume snapshot-take --volume FD00F374-5B7F-4843-993C-35D238D9CC60
Successfully take snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 for volume FD00F374-5B7F-4843-993C-35D238D9CC60
$ docker volume backup --snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 -l /mnt/backup/vol1/
Successfully backup the snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 to /mnt/backup/vol1/
```

#### Use case 4 - restore a backup of volume
```
$ docker volume umount --volume FD00F374-5B7F-4843-993C-35D238D9CC60
Successfully umount volume FD00F374-5B7F-4843-993C-35D238D9CC60
$ docker volume restore --snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 -l /mnt/backup/vol1 --new
Successfully restore snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2, generated new volume 1C914962-BEBF-474D-B07D-BE05B7300919 as result
$ docker run -v 1C914962-BEBF-474D-B07D-BE05B7300919:/opt ubuntu /bin/bash
...
```
    