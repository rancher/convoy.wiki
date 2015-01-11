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

So the way we choose is to organize data in segments, say e.g. 2MB. Each segment would have a reference count. Whenever one snapshot was deleted, all we would do is decrease the reference count of the segments it referred to, then we would check ref_count of all the segments this snapshot was referring, and remove the segments with ref_count=0.

Before "backup" and "restore" involved, every volume and snapshot taken would be stored in a internal directory(hide from user). The only way for user to get access of the snapshot data is "backup" it to somewhere else. The "backup" process wouldn't clean up internal snapshots automatically. We may provide some mechanism to do it in the future(as a parameter of "volume snapshot-delete"), just in case user branched out and only want to keep the most recent copy.

The "restore" action can either restore from internal snapshot or remote backed up ones. If it's the remote one, the snapshot would be copied to internal repo and restore from there. This may result in snapshot fork, and mgr won't solve it automatically. "volume snapshot-delete" would be needed to deal with it.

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

Parameter:
>Volume ID - UUID of volume

Return:
>If success, then return:
Snapshot ID - UUID of the newly created snapshot

### volume snapshot-delete

This command would remove a snapshot for the volume. This would only apply to local snapshots.

Parameter:
>Volume ID - UUID of volume  
>Snapshot ID - UUID of the newly created snapshot

Return:
>Success or not.

### volume backup

This command would backup the snapshots for certain volume.

Parameter:
>Volume ID - UUID of volume  
>Location type - directory or S3.  
>Directory - only necessary when location is directory. Would refer to a local directory(can be NFS mounted).  
>S3: Bucket name, authorization key, expiration - Only necessary when location is S3.

Return:
>Success or not.

### volume restore 

This command would restore the snapshots for certain volume. It's also possible to generate a new volume based of the snapshot(instead of overwrite old volume).

The restore process would copy snapshot to be restore to the "internal" directory before restore it, which would apply to both local and remote snapshot location.

Parameter:
>Volume ID - UUID of volume snapshot based  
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
$ docker volume backup --snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 --volume FD00F374-5B7F-4843-993C-35D238D9CC60 -l /mnt/backup/vol1/
Successfully backup the snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 for volume FD00F374-5B7F-4843-993C-35D238D9CC60 to /mnt/backup/vol1/
```

#### Use case 4 - restore a backup of volume
```
$ docker volume restore --snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 --volume FD00F374-5B7F-4843-993C-35D238D9CC60 -l /mnt/backup/vol1
Sorry, the volume FD00F374-5B7F-4843-993C-35D238D9CC60 is in use. Please umount/stop container and try again.
$ docker stop <container>
...
$ docker volume umount --volume FD00F374-5B7F-4843-993C-35D238D9CC60
Successfully umount volume FD00F374-5B7F-4843-993C-35D238D9CC60
$ docker volume restore --snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 --volume FD00F374-5B7F-4843-993C-35D238D9CC60 -l /mnt/backup/vol1 --new
Successfully restore snapshot 5AE476EA-A521-4CFF-84B7-B077144E43B2 of volume FD00F374-5B7F-4843-993C-35D238D9CC60, generated new volume 1C914962-BEBF-474D-B07D-BE05B7300919 as result
$ docker run -v 1C914962-BEBF-474D-B07D-BE05B7300919:/opt ubuntu /bin/bash
...
```
    