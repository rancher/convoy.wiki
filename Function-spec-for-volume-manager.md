# Overview

Nowadays docker has been widely used, but there is still a missing part of docker - volume manager. Docker cannot do volume snapshot and backup by itself. There are plenty of workaround/hack floating around, but there is no reliable and consistent way to do it. And mostly of these workaround are deal with the problem using scripts, and there is no automatic way to backup the snapshot and restore etc. Here we want to provide a general solution to the problem, by introducing volume manager for docker.

