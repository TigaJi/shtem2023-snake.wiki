* Version control systems track changes to code and maintain a history of changes in a series of snapshots.
* Git is a version control model that maintains history and enables collaboration. 
* In Git terminology, a directory is a “tree” and a file is a “blob.”
* Snapshots are commits.
* Git models the history of files and folders as snapshots.
* Linear history is a simple model of snapshots in which snapshots are in a straight line in chronological order.
* Git uses a directed acyclic graph which means each snapshot has a set of “parents” instead of just one “parent” that occurs from merging.
* Git commits are immutable, meaning that changes to past commits result in new commits.
* Blobs, trees, and commits are all objects and can be referenced by their hash, a long sequence of characters basically uniquely identifying them.
* Snapshots are identified by SHA-1 hashes, which are long meaningless (to the human brain) characters. 
* Git has references to SHA-1 hashes (pointers to commits) making it easier for humans to understand/read.
* Git repositories are roughly the data objects and references. 
* The staging area in Git allows one to decide which modifications to commit in the next snapshot.
* Branching is when one snapshot deviates from the parent snapshot.
* Merging is when two snapshots join at one snapshot.
