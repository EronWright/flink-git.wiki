Welcome to the **flink-git** wiki!

Have a look at the [Examples](Examples) page to see some output.

## Design Discussion
*Designs are based on using the Git low-level object database, not the high-level "porcelain" commands. Please read [Explore Git Internals with the JGit API](http://www.codeaffine.com/2014/10/20/git-internals/) for a good overview of Git's low-level workings.   Refer to the [jgit-cookbook](https://github.com/centic9/jgit-cookbook/blob/master/README.md) for useful snippets.*

### Commit-on-Checkpoint
The initial design as implemented in GitSink is:

1. at startup, create an empty, bare Git repository for each sink instance.
2. write each record to the repository as a blob object, and append the resultant ObjectId to an in-memory tree.
3. at checkpoint time, write a commit object referring to the new tree. 
  1. the tree imposes an ordering on the blobs, by giving each blob a name from 000-NNN.
  2. each commit reuses the same names from 000-NNN, incidentally giving the appearance that the new files replace the old files.
  3. for subsequent checkpoints, record the prior commit as the parent of the new commit.
  4. store the commit id as the checkpoint state.
  5. update the HEAD ref to refer to the latest commit.
4. at recovery time, the checkpoint state (a commit id) is restored.
  1. the Git Sink abandons any objects not yet committed.
  2. the restored commit id becomes the parent for the next (normal) checkpoint.

The GitSource is not yet implemented.  Assumedly it would track the HEAD, reading commits as they become available.  The main problem with this approach is latency (approx. the checkpoint time (500ms by default)).

### Branching
Another idea would be to commit objects immediately to a branch, then merge the branch to 'master' at some point.  A few interesting aspects of this approach:

1. Numerous producers could write to separate branches, resolving conflicts eventually with a merge commit.
2. A merge commit could reorder elements with event-time semantics (see [KIP-32](https://cwiki.apache.org/confluence/display/KAFKA/KIP-32+-+Add+timestamps+to+Kafka+message)).
2. Consumers could *speculatively* process the contents of the branch.   Most of the time, the subsequent merge will be successful and this could trigger downstream effects including watermarks.

