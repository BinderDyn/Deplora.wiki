The FileSystemNode provides an abstraction tree for mapping folder & file structures. It does so by recursively getting all the nodes in a specific path downwards.

***

## API

### **GetNodesRecursively**
_Returns all containing directory information and their files recursively_
* **DirectoryInfo** - the root directory of the node
* **int** depth (optional) - information for the recursion
* **FileSystemNode** parent (optional) - information for the recursion
* **string[]** excludedPaths - paths which should not be ignored for all nodes

### **GetNodesAtDepth**
_Returns nodes at this or at depth above or below_
* **int** depth - the depth where to look for - returns empty collection if nothing is below or above the caller node

### **GetMaxDepth**
_Gets the maximum depth from here (downwards)_
* **int** depth (optional) - information for the recursion