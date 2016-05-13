Illustrating some of the concepts explored in this project.

### Conventions
In the following, `A` refers to a commit, `a1` refers to a blob referenced by a commit, and `A-B-C` refers to a chain of commits.
```
A(a1)-B(b1)-C(c1)
```

Please refer to http://www.codeaffine.com/2014/10/20/git-internals/ for an overview of git low-level concepts.

### Batching
A streaming protocol might allow for batching of input elements as an optimization.   Semantics:
- increased latency for better performance
- atomicity at the batch level

Batching may be realized in git terms as a commit referencing numerous blobs.
```
A(a1,a2,...)-B(b1,b2,...)-...
```

### Partitioning
A streaming protocol may explicitly model partitions.   Semantics:
- a stream consists of numerous partitions.
- ordering of elements occurs at the partition level; the overall stream has no order.

Partitioning may be realized in git terms as a set of independent branches.   The commits within a given branch needn't share a common ancestor with those of any other branch.
```
        A-C-E
       /
(empty)
       \
        B-D-F
```

### Checkpointing (Producer)
Producers such as Flink may employ a checkpointing mechanism for reliability.  Semantics:
- The producer is stateful; the state evolves as elements are produced.
- At save time, the state is persisted to external storage.
- At restore time, the state is restored from external storage.
- To achieve exactly-once processing semantics, the evolution of the stream should match that of the processor.

In git terms:
- a chain of commits represents a ordered history of produced elements.
- the producer's state should consist primarily of a commit id, representing the last checkpointed commit.
- the producer may employ one of numerous strategies:
  - use batching such that a single commit is produced per checkpoint, or
  - use a merge commit to merge recent commits with the prior checkpoint

```
    checkpoint 1
    ↓             checkpoint 2 (merge commit)
    ↓             ↓
A-B-C           (C+H)-I-J 
     \         /
      D-E-F-G-H
```

In case of state recovery:
```
    checkpoint 1
    ↓                 checkpoint 2 (merge commit)
    ↓                 ↓
A-B-C     crash       (C+H')-I-J 
    |\    ↓          /
    | D-E-F         /
     \             /
      D'-E'-F'-G'-H'
```

### Repartitioning
A streaming protocol may allow for repartitioning, e.g. for load balancing.

```
        merge
        ↓       split
A-C-E   ↓       ↓ J-L-N
     \  ↓       ↓/
      (E+F)-G-H-I
     /           \
B-D-F             K-M-O
```

### Tracking
Coordinating the producer(s) and consumers(s) may be facilitated by the streaming system.
- mutual exclusion
- correctness

The reflog is the git mechanism for easily tracking changes such branching and merging.  

```
734713b... PARTITION-1@{0}: commit: batch of 10 elements
1c002dd... PARTITION-1@{1}: commit: batch of 42 elements
d921970... PARTITION-1@{2}: merge: checkpointId: 455822353482
...
```


### Multi Producer
```
    checkpoint 1
    ↓             checkpoint 2 (merge commit)
    ↓             ↓
A-B-C           (C+H)-I-J                  <-----    producer 1
     \         /
      D-E-F-G-H


    checkpoint 1
    ↓             checkpoint 2 (merge commit)
    ↓             ↓
M-N-O           (O+T)-U-V                  <------   producer 2
     \         /
      P-Q-R-S-T
```
