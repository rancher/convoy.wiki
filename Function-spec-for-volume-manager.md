# Overview

Nowadays docker has been widely used, but there is still a missing part of docker - volume manager. Docker cannot do volume snapshot and backup by itself. There are plenty of workaround/hack floating around, but there is no reliable and consistent way to do it. And mostly of these workaround are deal with the problem using scripts, and there is no automatic way to backup the snapshot and restore etc. Here we want to provide a general solution to the problem, by introducing volume manager for docker.

There are several functions we want to have with volume manager:
1. Create volume. docker automatic created volume should be under management.
2. Ability to mount volume to a certain location, in order to be inspect by user or used by docker with -v.
3. Take volume snapshot. Snapshot would be incremental.
4. Restore volume snapshot to volume.
5. Backup volume snapshot to an secondary storage. The backup would be incremental snapshot rather than whole volume.

The way we choose to approach for these features should be:
1. Efficient. Thin-provision would be used. Take snapshot should be extremely quick. Also the storage should incur minimal overhead.
2. Reliable. Ensure crash-consistent data is available.

In the case there are snapshots removed by user, the GC process should able to pick up the unused segment and recycle them.

# API

### volume create

This command would create a new volume under management. It would be the same the function called implicitly when docker asked for a new volume created.

Parameter:
size - long: volume size, can be postfix by "G"/"M"/"K"

Return:
Volume ID. Would be represent in a UUID.

### volume destroy

This command would permanently destroy a unattached volume. Volume must be umount, or container must be stopped before executing this.

Parameter:
Volume ID - string: UUID for volume to be destroyed.

Return:
Success or not.
Would return failure for mounted or in-used volume.

### volume resize

This command would resize volume to a bigger value. Notice only bigger than original value is accepted. You cannot shrink down volume. And in fact this command would only increase the size upper limit of the volume.

Parameter:
Volume ID - UUID of volume
size - long: volume size, can be postfix by "G"/"M"/"K"

Return:
Success or not.

### volume mount

This command would mount the specified volume to the specified filesystem location.

Parameter:
Volume ID - UUID of volume
Mount point - Filesystem location to be mounted.

Return:
Success or not.

### volume umount

This command would umount the volume from filesystem.

Parameter:
Volume ID - UUID of volume

Return:
Success or not.

### volume snapshot-take

This command would take a snapshot for the specified volume.

Parameter:
Volume ID - UUID of volume

Return:
If success, then return:
Snapshot ID - UUID of the newly created snapshot

### volume snapshot-delete

This command would remove a snapshot for the volume.

Parameter:
Volume ID - UUID of volume
Snapshot ID - UUID of the newly created snapshot

Return:
Success or not.

### volume backup

This command would backup the snapshots for certain volume.

Parameter:
Volume ID - UUID of volume
Location - specific parameters to describe the location to be backup to

Return:
Success or not.

### volume restore 

This command would restore the snapshots for certain volume.

You can choose restore from a remote copy(as you "backup" to), or a local snapshot copy.
(I am thinking about finding the remote snapshot copy automatically)

Parameter:
Volume ID - UUID of volume
Snapshot ID - UUID of snapshot you want to restore from

Return:
Success or not.

Notice once you restore to a early version of snapshot, all the snapshot taken later would be based on that version, and previous snapshot may be leftover.