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

