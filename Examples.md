
## Commit-on-Checkpoint
### GitSinkITCase - testCheckpointing1 Test
The `GitSinkITCase` suite exercises the `GitSink`.   The `testCheckpointing1` test ([source code](https://github.com/EronWright/flink-git/blob/63f3c32212d833491631ee03ee1e3edae4ce5719/src/test/java/org/apache/flink/streaming/connectors/git/GitSinkITCase.java#L32)) writes
a few hundred records into git, spanning exactly two checkpoints.   We use the `git` tool to 
examine the state of the repository as it evolves.

#### Opening the Sink
When the sink opens, it creates an empty Git repository into the configured location (i.e. a temp directory).
```
$ git --git-dir junit8797605531992308007/out/git-0/ log
fatal: your current branch 'master' does not have any commits yet
```

#### Writing Records
Each record is written to the Git database as a blob, using a serializer.   Blobs are identified by the SHA1 hash of their content.   Initially, no commit refers to the blob, so `git` reports it as a dangling (orphaned) blob.
```
$ git --git-dir junit8797605531992308007/out/git-0/ fsck
notice: HEAD points to an unborn branch (master)
Checking object directories: 100% (256/256), done.
notice: No default references
...
dangling blob 0afe9cc4a861072a4d130130c183b7f064485767
dangling blob 0f44ba6e41a571a546f176fe3b82a46e5a8865b2
dangling blob 0f2c7ca775fd15d2443ebbc92c386a5add7b9b9c
...
```

Looking at the content of one of the blobs, we see a sequence number ("message #") that the test source is emitting.
```
$ git --git-dir junit8797605531992308007/out/git-0/ cat-file -p 0afe9cc4a861072a4d130130c183b7f064485767
message #58
```

#### Checkpointing
Eventually a checkpoint occurs, causing the `GitSink` to write a commit object referencing the emitted blobs.
```
$ git --git-dir junit8797605531992308007/out/git-0/ log
commit a95908addd8fea897d929e1fbfc1e5ec6522cc2c
Author: Sink: Unnamed (1/1) <>
Date:   Mon Apr 18 22:41:48 2016 -0700

    checkpointId: 1
```

Looking at the commit and its associated tree object, we see the blobs referenced by the commit.  The tree object provides a name for each blob, and this establishes the ordering of the blobs within the commit.
```
$ git --git-dir junit8797605531992308007/out/git-0/ cat-file -p a95908addd8fea897d929e1fbfc1e5ec6522cc2c
tree 33317572dcd6dfe904d9ad2f14538588eba72d34
author Sink: Unnamed (1/1) <> 1461044508 -0700
committer Sink: Unnamed (1/1) <> 1461044508 -0700

$ git --git-dir junit8797605531992308007/out/git-0/ cat-file -p 33317572dcd6dfe904d9ad2f14538588eba72d34
100644 blob 47e8e09fcf46a35c2c6500c0e9b4a4c0c2ad7036	0000000000000000000
100644 blob 7e4bfdcadb73d98a698fd8d4396fc6d935f01aae	0000000000000000001
100644 blob 7727bfad8b3c8c90704b7f3566aa333dfbb50c6e	0000000000000000002
...
100644 blob adafdefb0f21bc1e21b22bae84eb5df649bc92b7	0000000000000000057
100644 blob 0afe9cc4a861072a4d130130c183b7f064485767	0000000000000000058
100644 blob 8fcd4b4967710cd5385cf3f6bb753e6803fc911a	0000000000000000059
...

$ git --git-dir junit8797605531992308007/out/git-0/ fsck
Checking object directories: 100% (256/256), done.
```

Upon a subsequent commit, we observe that the first commit is the parent of the second.
```
$ git --git-dir junit8797605531992308007/out/git-0/ log --graph
* commit 8ddd7459e180715e9a943532b4d50213cd797cdf
| Author: Sink: Unnamed (1/1) <>
| Date:   Mon Apr 18 22:43:31 2016 -0700
| 
|     checkpointId: 2
|  
* commit a95908addd8fea897d929e1fbfc1e5ec6522cc2c
  Author: Sink: Unnamed (1/1) <>
  Date:   Mon Apr 18 22:41:48 2016 -0700
  
      checkpointId: 1
    
$ git --git-dir junit8797605531992308007/out/git-0/ cat-file -p 8ddd7459e180715e9a943532b4d50213cd797cdf
tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
parent a95908addd8fea897d929e1fbfc1e5ec6522cc2c
author Sink: Unnamed (1/1) <> 1461044611 -0700
committer Sink: Unnamed (1/1) <> 1461044611 -0700
```

#### Closing the Sink
When the sink is closed, it emits a final commit for any uncommitted blobs. 